# Plugin SDK Contract

A **plugin** is a separate process supervised by the Colmena Edge daemon. It
adapts a piece of hardware (or a hardware family — Suprema, ZKTeco, Shelly,
Wiegand-generic, etc.) to the Edge's vocabulary. Plugins are written in any
language; they speak gRPC over stdio with the daemon and are loaded as
sandboxed subprocesses.

This contract is what makes "supports any hardware" a real promise instead
of marketing: a vendor with a new reader can ship a plugin without any
change to the daemon, the cloud, or this protocol.

## 1. Process model

```
   Colmena Edge daemon  ──spawns──►  plugin subprocess (one per plugin)
        │                                  │
        │                                  ├── reads stdin  (commands from daemon)
        │ gRPC over stdio                  ├── writes stdout (events to daemon)
        │                                  └── writes stderr (logs, daemon scrapes for observability)
        │
        └── supervises lifecycle: starts on demand, restarts on crash,
            kills on shutdown, applies cgroups for resource limits
```

The daemon never links a plugin into its own address space. A plugin crash
takes down only that plugin — not other plugins, not the daemon, not the
cloud connection. Plugins ship as a single binary (Go, Rust, native) or a
self-contained interpreter bundle (Python venv, Node pkg). The daemon's
plugin manifest declares the entry point.

## 2. gRPC service surface

The contract is defined in [`/schemas/proto/plugin.proto`](../schemas/proto/plugin.proto).
At a glance, every plugin implements:

```protobuf
service ColmenaPlugin {
  // Lifecycle
  rpc Start(StartRequest) returns (StartResponse);
  rpc Stop(StopRequest) returns (StopResponse);
  rpc Healthcheck(google.protobuf.Empty) returns (HealthcheckResponse);

  // Operations
  rpc HandleCommand(Command) returns (CommandResult);

  // Streaming
  rpc StreamEvents(google.protobuf.Empty) returns (stream Event);
}
```

The daemon calls `Start` once after spawn, then opens a long-lived
`StreamEvents` to receive whatever the plugin observes from its hardware.
Commands flow the other way via `HandleCommand`. `Healthcheck` is polled
every 30s.

### 2.1 Code readers (guest passes)

A plugin for a QR / barcode reader (USB HID keyboard wedge, serial, …)
reports each read to the daemon as an `AccessRequestEvent` with
`method = "GUEST_QR"`, `access_point_id` of the access point the reader is
bound to in the bridge's
local configuration, and `qr_payload` = the decoded text as UTF-8 bytes,
without the reader's terminator (Enter / CR / LF). The plugin does not
normalize, validate or log the text: the daemon computes the `codeHash` and
decides ([wire-protocol.md §7.5](wire-protocol.md#75-local-decision)). The
plugin-level event stays on the bridge: the daemon never forwards a guest-pass
read to the cloud as an `ACCESS_REQUEST`. A plugin MUST NOT expose a read
through any other channel.

A code held in front of a scanner is re-read several times a second. That is
one presentation: the plugin SHOULD drop a read identical to the previous one
that arrives within a few seconds of it. An exit reader relies on this, since
its decision opens again for the same code at once
([wire-protocol.md §7.5.1](wire-protocol.md#751-decision-at-an-exit-reader)).

Whether the reader is at an entrance or at an exit is local bridge
configuration too, next to the access point; the daemon attributes the
direction to the reader, never to what the code says. A site with one totem
per direction runs one reader instance per direction, each with its own
device and access point.

## 3. The five principles

Plugins MUST honor these properties. Conformance tests
(`/conformance/test-vectors/plugins/`) verify them.

### 3.1 Single Responsibility

A plugin adapts ONE family of hardware. "Shelly relays via MQTT" is a valid
scope. "Anything Wi-Fi-controllable" is not. Split overlapping concerns
into distinct plugins.

### 3.2 Idempotent commands

`HandleCommand` MUST be safe to call with the same `commandId` twice. The
daemon retries on transient failure; the plugin must not double-fire the
relay or double-add a credential. The plugin stores the last N processed
`commandId`s (typically 1000) and returns the cached result on repeats.

### 3.3 Streaming events with monotonic ids

`StreamEvents` emissions carry an `eventId` the plugin generates. The
plugin's local sequence must be monotonic — the daemon uses this to detect
gaps if the gRPC stream reconnects mid-flight.

### 3.4 Bounded resources

Plugins MUST work within the resource budget declared in their manifest:

```yaml
# plugin manifest (plugin.yaml in the binary's bundle root)
id: shelly-mqtt
version: 0.1.0
runtime: native        # native | python | node | jvm
entrypoint: ./bin/shelly-mqtt
resources:
  memory_mb: 64        # daemon kills the plugin if RSS exceeds 1.5×
  cpu_milli: 100       # cgroup cap; plugin throttled, not killed
  open_files: 32       # ulimit cap
capabilities:
  - network
  - serial:/dev/ttyAMA0
  - gpio:17,18
```

The daemon enforces these via Linux cgroups + namespaces. Plugins that
exceed memory get OOM-killed; those that exceed file descriptors get the
next `open()` denied.

### 3.5 No direct cloud access

A plugin MUST NOT speak to the Colmena Cloud directly. Its only IPC is
with the daemon. The daemon is the only process holding the bridge
credentials. This isolates plugin compromise from cloud compromise —
a malicious plugin can mess with its own hardware but cannot impersonate
the bridge to the cloud.

## 4. Plugin authoring quickstart

A minimal Go plugin that drives a Shelly Plus 1 via MQTT:

```go
package main

import (
    "context"
    "log"

    plugin "github.com/colmenaresidencial-cmd/colmena-edge-protocol/schemas/proto"
    "google.golang.org/grpc"
)

type shellyPlugin struct {
    plugin.UnimplementedColmenaPluginServer
    // mqtt client, config, etc.
}

func (s *shellyPlugin) HandleCommand(ctx context.Context, c *plugin.Command) (*plugin.CommandResult, error) {
    switch c.Type {
    case plugin.CommandType_OPEN_AP:
        return s.openRelay(ctx, c)
    default:
        return &plugin.CommandResult{Status: plugin.Status_UNSUPPORTED}, nil
    }
}

func (s *shellyPlugin) StreamEvents(_ *empty.Empty, stream plugin.ColmenaPlugin_StreamEventsServer) error {
    // Subscribe to Shelly's MQTT topic, translate state changes to Events.
    return nil
}

func main() {
    srv := grpc.NewServer()
    plugin.RegisterColmenaPluginServer(srv, &shellyPlugin{})
    plugin.ServeOverStdio(srv) // helper from the SDK
}
```

Build:

```sh
GOOS=linux GOARCH=arm64 go build -o bin/shelly-mqtt .
```

Bundle (binary + plugin.yaml) and drop into the Edge daemon's
`/var/lib/colmena-edge/plugins/`. The daemon auto-discovers on next
restart.

## 5. Multi-language support

The gRPC contract is language-agnostic. Reference SDK bindings will be
published as the ecosystem grows:

| Language | Use case | Status |
|----------|----------|--------|
| Go       | First-party plugins, performance-critical | Available (this repo's reference) |
| Python   | Plugins that wrap vendor SDKs only available as Python libs | Available |
| Node     | Plugins that wrap JS-only vendor SDKs (rare but real) | Available |
| Rust     | Plugins for embedded/cross-compile targets | Available |
| Kotlin/JVM | Plugins that wrap vendor SDKs shipped as `.jar` (Suprema, some ZKTeco) | Available |

A vendor whose SDK is Windows-only DLL (ZKTeco PullSDK) writes the plugin
in Node or Python with a thin native binding, and runs it on a Windows VM
or Wine on the same edge appliance. The gRPC over stdio layer is OS-agnostic.

## 6. Manifest reference

Full schema for `plugin.yaml` lives in
[`/schemas/plugin-manifest.schema.json`](../schemas/plugin-manifest.schema.json).
The fields are:

| Field           | Required | Description                                     |
|-----------------|----------|-------------------------------------------------|
| `id`            | ✅       | Reverse-DNS-style id (`com.suprema.biostar`)    |
| `version`       | ✅       | SemVer of the plugin itself                     |
| `protocolVersion` | ✅     | Highest protocol version the plugin supports    |
| `runtime`       | ✅       | `native`, `python`, `node`, `jvm`               |
| `entrypoint`    | ✅       | Path relative to bundle root                    |
| `resources`     | ⚠️       | Defaults to (64 MB, 100 milli-CPU)              |
| `capabilities`  | ⚠️       | Empty by default; daemon denies anything not listed |
| `configSchema`  | ✅       | JSON Schema for the plugin's own config         |

## 7. Distribution and updates

For v0.1, plugins are shipped manually (`scp` to the edge, drop in folder,
restart the daemon). v0.2 will add a plugin registry:

- Plugins published to `plugins.colmena-app.com` (signed bundles)
- Edge daemon pulls updates on a schedule, verifies signatures
- Admin SPA shows plugin versions across the fleet and lets admins pin
  versions per fraccionamiento

The signature verification key is baked into the daemon binary, rotated
annually.

## 8. Security boundary

A plugin is treated as untrusted code from the daemon's point of view.
Defense in depth:

- Subprocess + cgroups: a memory exploit in one plugin cannot read another's
  memory.
- Capability declaration: a plugin that doesn't declare `network` cannot
  open sockets; the daemon enforces via Linux namespaces.
- No bridge credentials: the plugin never sees the cloud bearer token.
- Audit log: every command and every event is journaled by the daemon
  before reaching the plugin or the cloud — so even if a plugin is
  compromised, the manipulation is detectable retrospectively. Bearer
  evidence (`qr_payload`, `signature`) is journaled as a SHA-256 hash, never
  in clear.

This boundary is what makes opening the plugin SDK to third parties
acceptable. The trust the customer places in Colmena does not have to
extend to every plugin vendor.
