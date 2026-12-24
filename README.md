# Colmena Edge Protocol

**Hardware-agnostic wire protocol + plugin SDK** between Colmena Cloud and the
on-site Edge bridge that drives gates, barriers, locks, readers, intercoms,
and cameras.

The repository you're looking at is **the contract**. Anyone can implement an
adapter for a piece of hardware as long as they speak this contract — the
cloud doesn't care whether the gate motor is a Came G2080, a Faac 615, or a
sliding door at the back of a warehouse, and the plugin doesn't care whether
the cloud-side database is in Postgres, in DynamoDB, or anywhere else.

> **Status:** v0.1.1-alpha. The protocol is **not yet stable**. Breaking
> changes will happen until v1.0.0. Until then we will tag every
> backwards-incompatible release as a new minor `0.x.0`.

## Why this exists

Access control hardware is notoriously heterogeneous: Suprema readers speak
OSDP, ZKTeco speaks its own PullSDK, Hikvision LPR cameras speak HTTP
webhooks, Shelly relays speak MQTT, and the dry-contact terminal of every
barrier motor since 1985 speaks "close this circuit for one second please".

Trying to teach the Colmena Cloud about each of those is a losing proposition.
Instead, we split the problem in two:

```
              ┌────────────────┐
              │  Colmena Cloud │  ← speaks ONLY this protocol
              └────────┬───────┘
                       │  (stable, versioned, JSON over HTTPS + SSE)
              ┌────────┴───────┐
              │   Edge Bridge  │  ← reference implementation in
              │ (Raspberry Pi) │      github.com/colmenaresidencial-cmd/colmena-edge
              └────────┬───────┘
                       │  (plugin SDK over gRPC, stdio, or in-process)
        ┌──────────────┼──────────────┬──────────────┐
        ↓              ↓              ↓              ↓
   Suprema API    Wiegand listener   Shelly MQTT    Custom plugin
        ↓              ↓              ↓              ↓
    [reader]       [reader]         [relay]        [whatever]
```

The cloud never talks to hardware directly. The plugin never talks to the
cloud directly. The Edge bridge in the middle translates both ways, and the
contract you're reading defines what that translation looks like.

## Repository layout

```
docs/
  wire-protocol.md       The full specification of the cloud↔edge messages.
                         If you're writing a new Edge bridge from scratch
                         (e.g. for a different runtime), start here.

  plugin-sdk.md          How to write a plugin. The gRPC contract that the
                         reference Edge bridge speaks to its subprocesses.

  pairing.md             Commissioning flow: how a fresh Edge bridge connects
                         to a fraccionamiento's tenant in the cloud.

  pairing-claim-v1.md    Normative contract of claim-v1: the bridge pulls its
                         identity over TLS by signing with its Ed25519 key.

  bridge-self-revoke.md  Normative contract of self-revoke v1: every wipe
                         revokes the bridge token in the cloud
                         (POST /v1/edge/self/revoke) and regenerates the key.

  bridge-request-signing.md
                         Normative contract of request signing v1: every
                         bearer-authenticated bridge request is also
                         Ed25519-signed, so a leaked token alone is useless.

  io-controller-modbus.md
                         Normative contract of I/O controller v1: the
                         `modbus-tcp` bridge variant (generic Linux or CM4
                         driving a Modbus TCP relay module), its cloud I/O
                         config, heartbeat additions and RELAY_TEST.

  wired-readers.md       Normative contract of wired readers v1: RFID tags at
                         the vehicle lanes and QR readers over RS-485 or USB,
                         configured by the cloud and decided on the bridge.
  software-update.md     Normative contract of remote software update v1: the
                         signed release, the keys and their rotation, the
                         order in the snapshot and the report in the heartbeat.

  offline-semantics.md   What the Edge bridge guarantees when the cloud is
                         unreachable. Critical for access control —
                         operations must NOT fail closed.

  glossary.md            Common vocabulary (AccessPoint, Credential,
                         EdgeBridge, Plugin, AuthMethod, RelayBinding...).

schemas/
  events/                JSON Schema for every message edge → cloud.
  commands/              JSON Schema for every message cloud → edge.
  http/                  JSON Schema for bodies of the bridge pull
                         endpoints (e.g. GET /v1/edge/guest-passes, the
                         snapshot's ioController member).
  release/               JSON Schema for the signed documents of a software
                         update (envelope, release manifest, list of keys).
  pairing/               JSON Schema for the pairing claim
                         (POST /v1/edge/claim request and responses).
  edge/                  JSON Schema for bridge-authenticated lifecycle calls
                         (POST /v1/edge/self/revoke request and responses).
  proto/plugin.proto     gRPC contract for the plugin SDK.

examples/
  payloads/              Sample messages in both directions.

conformance/
  test-vectors/          A test suite any implementation MUST pass to
                         claim "Colmena Edge Protocol compatible". Inputs
                         + expected outputs, language-agnostic.
```

## Design principles

These are non-negotiable. Every change to the protocol must hold against them.

### 1. Local-first

The Edge bridge MUST be able to validate credentials and fire relays without
reaching the cloud. The cloud is the source of truth for **configuration**;
the edge is the source of truth for **operations during outages**. See
[`docs/offline-semantics.md`](docs/offline-semantics.md) for the formal
contract.

### 2. Stateless cloud-side commands

Every cloud → edge command must carry enough context to be processed without
the edge needing to query back. `OPEN_AP` includes the access point id and
the reason; the edge never has to ask "wait, which AP did you mean?".

### 3. Replayable event stream

Edge → cloud events are append-only. The cloud MUST accept duplicate event
ids (idempotent ingestion) so the edge can retry without de-duping locally.
This is what makes the SQLite buffer + replay-on-reconnect pattern safe.

### 4. Plugins are opaque

The Edge bridge does not understand what a plugin does — it understands
only the SDK contract (gRPC calls in, events out). This is the OCP boundary:
a new fabricant of reader does not require any change to the Edge bridge,
the cloud, or this protocol — only a new plugin binary.

### 5. Public, versioned, with deprecation cycles

This protocol is public so vendors can ship plugins without a commercial
agreement with Colmena. Breaking changes follow SemVer 2.0 + at least one
minor version of deprecation warnings before removal. v1.0.0 will be
declared stable; until then, expect movement.

## Quick start by audience

**You're a hardware vendor and want your reader/relay/camera to work with
Colmena Residencial customers:**
read [`docs/plugin-sdk.md`](docs/plugin-sdk.md), implement the gRPC
interface, drop the binary into the Edge bridge's plugins folder.

**You're a system integrator deploying Colmena on-site:**
read [`docs/pairing.md`](docs/pairing.md). The actual installer flow lives
in the admin SPA — this doc is for understanding what's happening
underneath.

**You're a Colmena engineer working on the cloud or edge:**
[`docs/wire-protocol.md`](docs/wire-protocol.md) is the source of truth.
Cloud-side endpoint signatures and edge-side reactions must conform.
For the `modbus-tcp` variant and the cloud-configured I/O controller, see
[`docs/io-controller-modbus.md`](docs/io-controller-modbus.md). For RFID and QR
readers wired to a bridge, see [`docs/wired-readers.md`](docs/wired-readers.md).

**You're auditing this protocol for compliance / pentest:**
read [`docs/wire-protocol.md`](docs/wire-protocol.md) for the data
contract, [`docs/offline-semantics.md`](docs/offline-semantics.md) for the
failure modes. The reference implementation
(github.com/colmenaresidencial-cmd/colmena-edge) is private but its
behavior is fully described here.

## Versioning

Following [SemVer 2.0](https://semver.org/) with one clarification: this
protocol versions itself, not the reference implementation. The Edge daemon
and the cloud may iterate on internal versions independently as long as both
remain compatible with the protocol versions they advertise.

The current version is recorded in [`VERSION`](VERSION) and is also embedded
in every handshake message under the `protocolVersion` field.

## License

[Apache License 2.0](LICENSE). Vendors can use this protocol in commercial
products without permission. The Colmena trademark is excluded — "Colmena
Edge Protocol compatible" is a factual statement; "Powered by Colmena" is
not (that requires a partnership agreement).

## Contributing

Issues and PRs welcome. For breaking-change proposals, open an issue first
with the `rfc:` prefix and a short rationale; the maintainers will respond
within a week.
