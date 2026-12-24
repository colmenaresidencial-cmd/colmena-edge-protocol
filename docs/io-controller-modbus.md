# I/O controller v1: the `modbus-tcp` bridge variant

Status: **normative contract**, not implemented yet. Applies to
`colmena-edge` (main), `colmena-backend` (staging), `colmena-admin`
(staging), `colmena-edge-image` (staging), this repo (main) and, read-only,
`colmena-platform` (staging). Builds on the closed product design
`docs/design/puente-universal-modbus.md` in the Colmena app repo (all of its
§12 decisions are closed; this document turns them into a wire and code
contract). Reuses [request signing v1](bridge-request-signing.md) for every
new bridge → cloud call.

The key words MUST, MUST NOT, SHOULD and MAY are used as in RFC 2119.

## 1. Scope and findings

A bridge today runs `edged` on a CM4 (or a legacy RevPi) and drives up to 8
relays and 8 inputs through one of two hardware variants. This contract adds
a third variant, `modbus-tcp`, that drives an external Modbus TCP I/O module
from **any** Linux host (Debian 12+ / Ubuntu 22.04+, amd64/arm64) or from the
CM4, and lets an admin configure that module from the cloud. Windows, Modbus
RTU, more than 8 relays and a communication watchdog are out of scope.

References are to the remote base branches at the time of writing:
`colmena-edge` `origin/main` (1fcc5f8), `colmena-backend` `origin/staging`
(779207aa), `colmena-admin` `origin/staging` (556e9ae), `colmena-platform`
`origin/staging` (b6c8f6c), `colmena-edge-image` `origin/staging` (7a3c0fe),
this repo `origin/main` (f51807f).

### 1.1 What exists today

| Concern | Where | How it works |
|---|---|---|
| Variant selection | `colmena-edge` `internal/hardware/variant.go`, `cmd/edged/hardware.go` | `ResolveVariant`: `--hardware-variant` > `COLMENA_BRIDGE_VARIANT` (from `/etc/colmena-edge/hardware.env`) > autodetect `/dev/piControl0` → `revpi-connect4` > default `cm4-gpio`. An unknown explicit value is fatal. `buildHardware` is the one place a variant becomes adapters (`RelayDriver`, `core.InputReader`, optional `rest`). |
| `hardware.env` | `colmena-edge-image` `customize/customize.sh` §5b, `customize/files/colmena-edge.service` | Written at image build, `root:root 0644`, loaded by systemd `EnvironmentFile=-`, and made **read-only inside edged's namespace** by `BindReadOnlyPaths=-/etc/colmena-edge/hardware.env` (a compromised edged must not re-pin or invert relays). edged therefore **cannot** persist anything into `hardware.env`. |
| AP config to the bridge | backend `EdgeApConfig`, `EdgeConfigUpdateEnvelope`, `EdgeSnapshotController`; edge `internal/cloudclient/codec.go` | Push `CONFIG_UPDATE` (one AP, payload = `EdgeApConfig`) on SSE + pull `GET /v1/edge/snapshot` → `{ "accessPoints": [...] }` on every (re)connect, full-replace reconcile. Snapshot is signed (request signing v1). |
| Hints | wire-protocol §3.6 `GUEST_PASSES_SYNC` | Data-less SSE command; the bridge then pulls over a signed GET. Unknown command types are logged and dropped by the bridge. |
| Heartbeat | edge `snapshotHealth` → `DEVICE_HEALTH` event on `POST /v1/edge/events` (every `--health-tick`, 60 s); backend `EdgeEventsController.DeviceHealthPayloadWire` → `IngestEdgeEventService.applyHealth` → `EdgeBridge.observeHealth` | Compact payload (`status`, `protocolVersion`, `uptimeSeconds`, `pendingBufferedEvents`, optional `localIp`, guest-pass fields). Unknown payload members are ignored by Jackson. `eventType` is a closed Kotlin enum: **a new event type would be rejected and loop in the bridge's buffer**, so this contract adds no event type. `POST /v1/edge/heartbeat` is only a token-liveness probe. |
| Test open | backend `EdgeAdminController.open` → `DispatchOpenApService` | `POST /v1/edge/bridges/{bridgeId}/open {accessPointId, requestedByName, ttlMs?, reason?}`; needs an existing AP; 409 `ACCESS_POINT_NOT_WIRED` without slot; audit `BRIDGE_OPEN_DISPATCHED`; gate-operation tier (GUARD included). |
| Relay policy | edge `plugins/dry-contact-relay` | `RelayDriver.Set(ctx, symbol, energized)`; plugin does `Set(active)` → sleep `pulseMs` → `Set(resting)`; NO/NC from the AP; `MaxPhysicalSlot = 8`; `defaultPulseMs = 500`. |
| Authorization | backend `EdgeBridgeAuthorizationPolicy` | Three tiers: open (+GUARD), configure (`isAuthorizedFor`: `COMPANY_ADMIN` of the empresa, `SECTOR_ADMIN` of a sector of the fraccionamiento, which `FRACCIONAMIENTO_ADMIN` gets by fan-out), revoke (`COMPANY_ADMIN` only). Admin SPA mirror: `src/shared/auth/permissions.ts` (`bridges.view`, `bridges.manage`, `bridges.revoke`, module `GATE_AUTOMATION`). |
| Presets | backend `WellKnownDeviceType` (EdgeAccessPoint.kt); admin `WELL_KNOWN_DEVICE_TYPES` (EdgeAccessPoint.ts) | Backend: `MAG_LOCK` 3000 ms **NC**, `ELECTRIC_STRIKE` 800 ms NO. Admin: `MAG_LOCK` 3000 ms NO, `ELECTRIC_STRIKE` 800 ms NO. Backend `pulseMs` range 50–10000. |
| CM4 setup wizard | `colmena-edge-image` `wizard/` (`colmena-setup-wizard`, root, pre-pairing) | Network + pairing; `hwcontrol` can **test-fire relays without login** on `cm4-gpio`/`revpi-connect4` (rate-limited by `fireGate`). Its `ParseVariant` rejects any other variant. |
| Generic-Linux wizard | `colmena-edge` `cmd/edged/wizard.go` | edged's own read-only dashboard + claim-v1 pairing on :8080. |

## 2. Variant `modbus-tcp` and its bootstrap (`hardware.env`)

### 2.1 Variant id

The variant id is the exact string `modbus-tcp`. It is a new value of
`hardware.Variant` (edge) and of `hwcontrol.Variant` (image wizard).

- Autodetect MUST NOT select it. It is selected only explicitly: by
  `COLMENA_BRIDGE_VARIANT=modbus-tcp` (bootstrap, §2.2), by the cloud I/O
  config (§4), or by `--hardware-variant` (development only).
- `revpi-connect4` and `cm4-gpio` resolution is unchanged byte for byte when
  neither the env var nor a cloud config selects `modbus-tcp`.

### 2.2 `hardware.env` keys (bootstrap)

Read only when the effective variant is `modbus-tcp`. Every key is optional
except `COLMENA_MODBUS_ADDR`.

| Key | Default | Validation (edged MUST refuse to start on any violation, like a bad GPIO map) |
|---|---|---|
| `COLMENA_MODBUS_ADDR` | — (required) | `<ipv4>` or `<ipv4>:<port>`. IPv4 **literal** only (no host names, no DNS). Address in RFC 1918 or `169.254.0.0/16`, or `127.0.0.0/8` only together with `COLMENA_MODBUS_IFACE=` (empty, simulator). Last octet 1–254: the prefix of the module link is not known to edged or the cloud, so "not a network or broadcast address" is defined as `.0` and `.255` refused (the reference network is a /29, §6.1). Port 1–65535, default `502`. |
| `COLMENA_MODBUS_UNIT_ID` | `1` | Integer 1–247 (0 is broadcast: rejected). |
| `COLMENA_MODBUS_PROFILE` | `waveshare-eth-relay` | A profile id known to this edged build (§3). |
| `COLMENA_MODBUS_RELAYS` | `8` | Integer 1–`min(MaxPhysicalSlot, profile.relays)` = 1–8. |
| `COLMENA_MODBUS_INPUTS` | `8` | Integer 0–`profile.inputs` = 0–8. `0` disables the input loop. |
| `COLMENA_MODBUS_TIMEOUT_MS` | `300` | Integer 100–2000. Per Modbus request (connect + write + read). |
| `COLMENA_MODBUS_POLL_MS` | `100` | Integer 50–1000. Input poll interval for this variant (the existing variants keep their fixed interval). |
| `COLMENA_MODBUS_IFACE` | `colmena-io` | Network interface the Modbus socket is bound to (`SO_BINDTODEVICE`, §6). Name per Linux rules (1–15 chars, no `/`, no whitespace). Empty string = no binding, **allowed only with a loopback address** (simulator/tests). **Local only: the cloud never carries or changes it** (so a cloud account cannot point the module socket at another network). |

Example written by the generic-Linux installer (§9.2):

```sh
COLMENA_BRIDGE_VARIANT=modbus-tcp
COLMENA_MODBUS_ADDR=192.168.50.2:502
COLMENA_MODBUS_UNIT_ID=1
COLMENA_MODBUS_PROFILE=waveshare-eth-relay
COLMENA_MODBUS_RELAYS=8
COLMENA_MODBUS_INPUTS=8
COLMENA_MODBUS_TIMEOUT_MS=300
COLMENA_MODBUS_POLL_MS=100
COLMENA_MODBUS_IFACE=colmena-io
```

Integers are base-10 without sign or leading `+`; surrounding whitespace is
trimmed; any other syntax is a startup error naming the key.

### 2.3 Supported variants of a host

edged computes `supportedVariants` once at startup from the **bootstrap**
variant (`hardware.env` / autodetect / default, never from the cloud file):

| Bootstrap variant | `supportedVariants` |
|---|---|
| `revpi-connect4` | `["revpi-connect4"]` (legacy, never switched by the cloud) |
| `cm4-gpio` | `["cm4-gpio", "modbus-tcp"]` |
| `modbus-tcp` | `["modbus-tcp"]` |

It is reported in the heartbeat (§5) so the admin offers only what the host
can run. A virtual bridge (inline flags) reports its resolved variant only.

## 3. Register profile `waveshare-eth-relay`

Source (verified 2026-12-09):
<https://www.waveshare.com/wiki/Modbus_POE_ETH_Relay_(C)> and
<https://www.waveshare.com/wiki/Modbus_POE_ETH_Relay_(B)> (same register
table on both; (C) adds PoE). Addresses below are PDU addresses (0-based,
what goes on the wire); channel *n* (1–8) = address offset *n*−1.

| Function | FC | Address(es) | Data | Notes |
|---|---|---|---|---|
| Relay write (one) | `0x05` Write Single Coil | `0x0000`–`0x0007` | `0xFF00` on, `0x0000` off | `0x5500` = toggle: edged MUST NOT send it. |
| Relay write (all) | `0x05` | `0x00FF` | `0xFF00` all on, `0x0000` all off | edged uses only `0x0000` (rest). |
| Relay read-back | `0x01` Read Coils | start `0x0000`, qty 8 | bit 0 = relay 1 | |
| **Flash on (local pulse)** | `0x05` | `0x0200`–`0x0207` | pulse length in **100 ms units**, `0x0001`–`0x7FFF` | Wiki example: `01 05 02 00 00 07` = relay 1 on for 700 ms. Max `0x7FFF` = 3276.7 s. |
| Flash off | `0x05` | `0x0400`–`0x0407` | 100 ms units | Not used by edged. |
| Input bulk read | `0x02` Read Discrete Inputs | start `0x0000`, qty 8 | bit 0 = input 1 | Always read 8, use the first `inputs`. |
| Control mode | `0x03` read, `0x06`/`0x10` write | `0x1000`–`0x1007` | `0` Normal, `1` Linkage, `2` Toggle, `3` Edge trigger | In Linkage the relay follows its input and **ignores commands**. |
| Device address | `0x03` | `0x4000` | Modbus address | Factory 1. |
| Firmware version | `0x03` | `0x8000`, qty 1 | `value/100` → `V<major>.<minor:02>` | e.g. `0x00C8` → `V2.00`. |

Profile constants: `relays = 8`, `inputs = 8`, `pulseUnit = 100 ms`,
`pulseMaxUnits = 0x7FFF`, `defaultUnitId = 1`, `watchdog = none`.

Behaviour edged derives from the profile:

1. **Pulse length.** `units = ceil(pulseMs / 100)`, at least `1` (never
   shorter than requested). Backend `pulseMs` is 50–10000, so units are
   1–100. edged MUST refuse (not clamp) any pulse above **10000 ms**: the
   open is not actuated and fails with `PULSE_OUT_OF_RANGE` (§6.4). The
   module would otherwise hold the relay on for up to `0x7FFF` units
   (54 min) on its own, beyond the reach of the periodic rest check (which
   never cuts a pulse in flight, §6.2) — a gate held open by a corrupt AP
   cache or a cloud bug. A pulse of `0` or less takes the plugin's existing
   default (500 ms). The admin SHOULD hint that `modbus-tcp` pulses round up
   to 100 ms.
2. **Control mode.** On every (re)connect edged reads `0x1000`–`0x1007`; if
   any used relay (1..`relays`) is not Normal (`0`), it writes Normal with
   one `0x10` for those registers (write-if-different, to spare the module's
   memory), re-reads, and if still not Normal reports `CONTROL_MODE_NOT_NORMAL`
   and treats the module as **not ready** (opens fail, §6.4).
3. **Firmware.** Read `0x8000` once per connection; report it (§5). A failed
   read is not an error (field omitted).
4. **Exception responses.** Any Modbus exception (function code | `0x80`) is
   an error: `MODBUS_EXCEPTION_<code>` (e.g. `MODBUS_EXCEPTION_02`). edged
   MUST NOT retry a flash-on after a timeout or exception (§6.3).

Module set-up facts from the wiki that the installer guide MUST cover:

- The module ships in "Transfer Protocol: None" (Modbus RTU framed over
  TCP). It MUST be switched to **"Modbus TCP protocol"** (port becomes 502);
  in RTU-over-TCP mode edged only sees timeouts (`MODULE_TIMEOUT`).
- Factory IP is `192.168.1.254` (restored by shorting the `DEF` pad > 5 s).
  It MUST be changed to the dedicated link address (default `192.168.50.2`,
  §6.1). Keeping `.1.254` is forbidden: it is the default LAN gateway of
  common Mexican ISP modems, and a link on that range would shadow it.
- Gateway type MUST be "non-storage / multi-host" (wiki warning: the
  storage type can drop responses).
- The only password is the **web/Vircom configuration** login (factory empty
  or `123456`). No Modbus register sets it (§4.6).

**To confirm on bench** (design §10), with the safe behaviour edged applies
until confirmed:

| Unknown | Safe behaviour |
|---|---|
| Relay state at power-on / reboot (test 1) | edged reasserts rest on every (re)connect and every 60 s (§6.2). A module that restores "relay on" fails test 1 and is not approved (design §12.3). |
| Flash-on while the relay is already on / re-trigger during a pulse | edged serializes per relay and never issues a second flash-on while one is in flight (§6.3). |
| Flash-on completes if the TCP link drops mid-pulse (test 3) | Required for approval. edged does nothing extra. |
| Whether Control-mode writes persist across power cycles | write-if-different on every connect. |
| Whether the module accepts two TCP clients (edged + CLI) | the CLI never clicks while edged holds the I/O lock (§8). |
| Second Ethernet port (cascade switch) | left unconnected. |
| HTTP/MQTT/cloud services can be disabled | installer guide checklist; edged does not depend on it. |
| Unit id answered in Modbus TCP mode | default 1; configurable 1–247. |

## 4. Cloud I/O config

### 4.1 JSON shape (`ioController`, schema version 1)

```json
{
  "schemaVersion": 1,
  "revision": 7,
  "variant": "modbus-tcp",
  "modbus": {
    "address": "192.168.50.2",
    "port": 502,
    "unitId": 1,
    "profile": "waveshare-eth-relay",
    "relays": 8,
    "inputs": 8,
    "timeoutMs": 300,
    "pollMs": 100
  }
}
```

| Member | Rule |
|---|---|
| `schemaVersion` | Integer, `1`. A bridge that sees a higher value MUST NOT apply it (rejection `UNSUPPORTED_SCHEMA`, keeps its current config). |
| `revision` | Integer ≥ 1, assigned by the backend, +1 on every save of this bridge's config. Never reused for a bridge row. |
| `variant` | `"cm4-gpio"` or `"modbus-tcp"`. (`revpi-connect4` is never set from the cloud.) |
| `modbus` | Required object when `variant == "modbus-tcp"`; MUST be absent or `null` otherwise. Members and ranges exactly as the `hardware.env` keys of §2.2: `address` (IPv4 literal, RFC 1918 or `169.254/16`; loopback **not** allowed from the cloud), `port` 1–65535 (default 502), `unitId` 1–247, `profile` known id, `relays` 1–8, `inputs` 0–8, `timeoutMs` 100–2000, `pollMs` 50–1000. No `iface`: the binding interface is local (§2.2). |

There is **no secret** in this object, ever (§4.6). `cm4-gpio` carries no
pin map: on a CM4 the pin map and polarity stay exclusively in the
read-only `hardware.env`.

### 4.2 Transport: snapshot field + data-less hint

1. **Pull (source of truth).** `GET /v1/edge/snapshot` gains a top-level
   member `ioController`: the object of §4.1, or `null` when this bridge has
   no cloud I/O config. The request is already signed (request signing v1),
   so the config only ever travels over a signed, bridge-scoped call.
2. **Push (hint).** New SSE command `IO_CONFIG_SYNC`, data-less like
   `GUEST_PASSES_SYNC`:

   ```json
   {
     "protocolVersion": "0.1.1-alpha",
     "commandId": "ios:<bridgeId>:<revision>",
     "commandType": "IO_CONFIG_SYNC",
     "issuedAt": "ISO-8601",
     "expiresAt": "ISO-8601 (optional, ~2 min)",
     "payload": {}
   }
   ```

   On receipt the bridge re-runs its snapshot reconcile (the same
   `reconcileSnapshot` that runs on every (re)connect). `payload` is `{}`;
   receivers MUST ignore its members. Not acknowledged.

Why not a `CONFIG_UPDATE`-style data push: the snapshot already carries the
bridge's whole config, is signed, is idempotent, and is what a bridge that
was offline during the save reads on reconnect anyway. A hint keeps one
source of truth and puts no hardware config in the command outbox. Old
bridges drop the unknown command type and ignore the unknown snapshot
member (`snapshotWire` is a struct with unknown members ignored).

Schemas: [`schemas/http/snapshot-io-controller.schema.json`](../schemas/http/snapshot-io-controller.schema.json)
(the member value, object or `null`),
[`schemas/commands/io-config-sync.schema.json`](../schemas/commands/io-config-sync.schema.json).

Snapshot member semantics on the bridge:

| `ioController` in the snapshot | Bridge action |
|---|---|
| member absent (old cloud) | keep whatever it runs now; no change. |
| `null` | no cloud config: delete the persisted cloud file if any (§4.4) and run the bootstrap plan. When the running plan came from that file (`configSource = CLOUD`), this is a plan change: restart exactly as in §4.3 step 4; otherwise nothing changes (a GPIO/piTest bridge with no file is untouched). The backend MUST NOT emit `null` for a bridge that has a saved config (there is no delete endpoint in v1). |
| object | validate and apply (§4.3). |

A bridge that fails to fetch the snapshot keeps its current config.

### 4.3 How edged applies it

1. **Validate** the object entirely (§4.1) plus host rules:
   `variant ∈ supportedVariants` (else `VARIANT_NOT_SUPPORTED`). A rejected
   config is **not persisted**; edged keeps running its current plan, logs
   once per revision, and reports `rejectedRevision` + `rejectedCode` in the
   heartbeat (§5). Codes: `UNSUPPORTED_SCHEMA`, `VARIANT_NOT_SUPPORTED`,
   `INVALID_ADDRESS`, `INVALID_PORT`, `INVALID_UNIT_ID`, `UNKNOWN_PROFILE`,
   `RELAYS_OUT_OF_RANGE`, `INPUTS_OUT_OF_RANGE`, `TIMEOUT_OUT_OF_RANGE`,
   `POLL_OUT_OF_RANGE`, `IFACE_UNBOUND`, `MALFORMED`. `IFACE_UNBOUND`: a
   `modbus-tcp` config while the local `COLMENA_MODBUS_IFACE` is the empty
   string (no binding, simulator only): the cloud never gets an unbound
   module socket, which could reach any host on the bridge's LAN (§6.1).
   `schemaVersion` is read first (higher
   than 1 → `UNSUPPORTED_SCHEMA` whatever else the object holds); any JSON
   shape or type error (not an object, a required member missing, a wrong
   JSON type, a non-integer number, `revision` < 1, `variant` outside
   `cm4-gpio`/`modbus-tcp`, `modbus` present or absent against the variant)
   is `MALFORMED`; a value out of range is the member's code. An `address`
   with leading zeros in an octet, a port suffix, a host name or IPv6 is
   `INVALID_ADDRESS`. Locked in by
   `conformance/test-vectors/edge-side/io-controller-config/cases.json`.
2. **Compare** the canonical form (all members except `revision`, with the
   §2.2 defaults applied to omitted `modbus` members) with the
   persisted one. Equal → only record `appliedRevision = revision`; no
   restart.
3. **Persist** atomically to `/var/lib/colmena-edge/io-controller.json`
   (owner `colmena-edge`, mode `0600`; write `*.tmp`, `fsync`, `rename`,
   `fsync` the directory). Content: the received object verbatim plus
   `appliedAt`. Not `hardware.env`: it is root-owned and read-only in
   edged's namespace by design, and stays the installer's bootstrap.
4. **Restart the hardware adapter atomically**: stop accepting new
   hardware commands, wait for in-flight dispatches (`dispatchWG`, bounded
   by the longest pulse + 2 s), close the adapters (§6.2 rest first), then
   return `ErrRestartRequested` (the existing TOKEN_ROTATE path) so systemd
   restarts edged, which builds the new plan from the persisted file. No
   in-process hot swap in v1: the composition root stays the only place a
   variant becomes adapters.
5. **At startup** the plan is resolved as:
   `--hardware-variant` (dev) > **persisted cloud file** > `hardware.env` >
   autodetect > default. The cloud file is honoured only when its variant is
   in `supportedVariants` (computed from the bootstrap, §2.3); otherwise it
   is ignored and reported (`rejectedCode = VARIANT_NOT_SUPPORTED`). A cloud
   file that does not parse or validate at startup is **ignored** (bootstrap
   plan runs, `rejectedCode = CORRUPT_LOCAL_CONFIG`), never fatal: a crash
   loop would cut the bridge off from the cloud that can fix it. On
   `modbus-tcp` from the cloud file, `COLMENA_MODBUS_IFACE` still comes
   from `hardware.env` (default `colmena-io`); a cloud file on `modbus-tcp`
   with that key set to the empty string is ignored the same way
   (`rejectedCode = IFACE_UNBOUND`).
   **GPIO relays of a CM4 stay held at rest.** When the bootstrap variant is
   `cm4-gpio` and the effective variant is `modbus-tcp` (cloud file), edged
   MUST still build the bootstrap GPIO relay `OutputBank` from
   `hardware.env` and call its `Rest` at startup, before any command is
   handled, exactly as on `cm4-gpio`, and keep the lines requested at the
   de-energized level for its lifetime; it never calls `Set(true)` on them
   and they are not reachable by any command. Reason: the D-261 relay board
   stays wired to those pins, the kernel keeps a released output at its
   last level (a relay energized when a previous edged died mid-pulse stays
   energized), and on active-low boards an undriven pin means **energized**
   from power-on. If the GPIO chip is unavailable this is logged and does
   not block the Modbus plan. The GPIO input bank is not read on
   `modbus-tcp`.
6. **Wipe/decommission** (WIPE, self-revoke, factory reset, re-pair purge)
   deletes `io-controller.json` together with the policy cache, so a unit
   re-paired to another tenant starts from its bootstrap.
7. **NC slots.** On `modbus-tcp` an `OPEN_AP` (or DI-button open) whose AP
   has `noNc == "NC"` MUST NOT actuate: the plugin returns
   `CommandStatusError` with `relayError = NC_NOT_SUPPORTED` and emits
   `ACCESS_RESULT` with `relayFired: false` (§6.4). Likewise a `slotNumber`
   above `relays` → `SLOT_OUT_OF_RANGE`, and a `diInputNumber` above
   `inputs` is never fired. In the bootstrap `hardware.env` there are no APs
   to check; the cloud (§7.3) is the primary gate and edged the backstop.

### 4.4 Precedence summary

- `hardware.env` (written by the installer or the image) is the
  **bootstrap**: it makes a fresh bridge work before any admin touches it.
- Once a cloud config is present and valid, **the cloud wins**, for the
  members it carries. The local `COLMENA_MODBUS_IFACE` and the CM4 GPIO pin
  map/polarity are never overridden.
- `revpi-connect4` hosts ignore cloud I/O config.

### 4.5 Versioning

- The `ioController` object is versioned by `schemaVersion` (structure)
  and `revision` (content). Additive members in schema 1 MUST be ignored by
  readers that do not know them.
- All wire changes in this document are additive to `0.1.1-alpha`; they are
  listed under `[Unreleased]` in `CHANGELOG.md` and ship with the next
  release of this repo. No `protocolVersion` bump is required to read them.

### 4.6 Module password

Not feasible over Modbus for `waveshare-eth-relay`: the wiki documents no
register for it; the password only gates the module's web page / Vircom
configuration tool. Therefore:

- The cloud stores **no module password**, in clear or otherwise. No API
  accepts one.
- The installer guide and the edged CLI (`edged io probe`, §8) show the
  instructions: change the web/Vircom password, set Modbus TCP mode, set the
  IP, disable unused services.
- The admin "Controlador de E/S" form has a checklist item «Cambié la
  contraseña del módulo» stored as a non-secret attestation
  (`modulePasswordChangedAt`, set by the backend to the save time when
  ticked, `null` when unticked) and audited. It is informational only.
- A future profile whose module exposes a password over Modbus needs its own
  contract revision; it would still never send the password through the
  cloud in clear.

## 5. Heartbeat additions (`DEVICE_HEALTH`)

New optional payload members, sent by every edged that implements this
contract, on every variant:

```json
"payload": {
  "variant": "modbus-tcp",
  "supportedVariants": ["cm4-gpio", "modbus-tcp"],
  "ioController": {
    "configSource": "CLOUD",
    "appliedRevision": 7,
    "rejectedRevision": null,
    "rejectedCode": null,
    "profile": "waveshare-eth-relay",
    "relays": 8,
    "inputs": 8,
    "connected": true,
    "lastGoodReadAt": "2026-12-09T18:04:05.123Z",
    "firmware": "V2.00",
    "lastErrorCode": null,
    "lastRelayTest": {
      "commandId": "uuid",
      "slot": 3,
      "fired": true,
      "errorCode": null,
      "at": "ISO-8601"
    }
  }
}
```

| Member | Meaning |
|---|---|
| `variant` | Effective variant edged is running. |
| `supportedVariants` | §2.3. |
| `ioController.configSource` | `CLOUD` (running from `io-controller.json`) or `LOCAL` (bootstrap). |
| `appliedRevision` | Revision of the cloud config running now; `null` when `LOCAL`. |
| `rejectedRevision` / `rejectedCode` | Last cloud config refused (§4.3), `null` when none since start. Both go back to `null` when a later revision is accepted (applied or recorded as equal, §4.3 step 2), so a non-null pair always describes the newest revision the bridge has seen. |
| `relays`, `inputs` | `modbus-tcp` only, SHOULD be sent: the effective used relay and input counts of the running plan (cloud file or `hardware.env`). They let the cloud enforce the slot/input range (§7.3, §7.4) for a bridge that runs its bootstrap with no cloud config. |
| `profile`, `connected`, `lastGoodReadAt`, `firmware`, `lastErrorCode` | Only meaningful on `modbus-tcp`; omitted on other variants. `connected` = TCP up **and** module ready (control mode Normal). `lastGoodReadAt` = last successful Modbus response of any kind, `null` if none since start. `firmware` omitted if unknown. `lastErrorCode` = last module error code (§6.4) since the last good read, `null` when healthy. |
| `lastRelayTest` | Outcome of the last `RELAY_TEST` (§7.4); omitted when none since start. |

Rules:

- A bridge MUST send an extra `DEVICE_HEALTH` immediately (not waiting for
  the tick) when `connected` changes, when a cloud config is applied or
  rejected, and after a `RELAY_TEST` completes. Rate limit: at most one
  extra heartbeat per 5 s.
- The bridge `status` stays `ONLINE` (unchanged semantics); module health
  does not change the bridge status in v1.
- Old backends ignore these members (unknown properties). The backend
  stores them by presence, like the guest-pass fields.
- `schemas/events/device-health.schema.json` gains these members (module
  members, `relays` and `inputs` included, forbidden unless `variant` is
  `modbus-tcp`; `ioController` only together with `variant`; `profile`,
  `connected`, `lastGoodReadAt` and `lastErrorCode` required when it is).

## 6. edged runtime behaviour on `modbus-tcp`

### 6.1 Network isolation and socket binding

- The modules sit on a dedicated interface, network `192.168.50.0/29`, with
  **no default route** and no gateway:

  | Address | Host |
  |---|---|
  | `192.168.50.1/29` | bridge, on `colmena-io` |
  | `192.168.50.2` | Modbus relay module (this contract) |
  | `192.168.50.3` | RS-485 reader module (reserved; not read by edged yet) |
  | `192.168.50.4`–`.6` | reserved |

  One module is cabled directly. Two share an unmanaged switch used **only**
  for them: the relay module has no authentication, so the site LAN, the
  modem and the cameras MUST NOT be on it. The first version of this link was
  a `/30`; a relay module still set to that mask works with a `/29` bridge
  (`.1` and `.2` are in the same `/30`).
- The plate-reader mini PC (paid add-on, `colmena-lpr`) has its own interface
  and network, `colmena-lpr` and `10.77.2.0/30`: bridge `.2`, mini PC `.1`.
  Nothing is forwarded between it and `colmena-io`. The cameras stay behind
  the mini PC and never reach the bridge.
- edged dials with a `net.Dialer` whose `Control` sets `SO_BINDTODEVICE` to
  `COLMENA_MODBUS_IFACE`. Since Linux 5.7 an unprivileged process may set
  `SO_BINDTODEVICE` on a socket not yet bound to a device, so **edged needs
  no `CAP_NET_RAW`** on the supported kernels (Debian 12: 6.1, Ubuntu 22.04:
  5.15, Raspberry Pi OS bookworm: 6.x). The units MUST NOT grant it. If a
  bench host answers `EPERM` (to confirm on bench), the fix is a drop-in
  `AmbientCapabilities=CAP_NET_RAW` + `CapabilityBoundingSet=CAP_NET_RAW`
  shipped by the image/package, never a wider capability.
- Interface missing → `IFACE_MISSING`; bind failure → `BIND_FAILED`. Both
  are runtime (module disconnected), not startup errors. edged MUST NOT fall
  back to an unbound socket on either: the dial fails and is retried with
  the normal backoff. The only unbound dial is the empty-`IFACE` simulator
  case, which is loopback-only (§2.2) and never applies to a cloud config
  (`IFACE_UNBOUND`, §4.3).
- edged SHOULD check at each connect that `COLMENA_MODBUS_IFACE` carries no
  default route and log a warning (`ISOLATION_DEFAULT_ROUTE`) when it does;
  it does not refuse to run (the installer enforces isolation, §9).
- The Linux-only binding lives in a `_linux.go` file; other OSes build a
  stub that refuses `modbus-tcp` at startup (Windows is out of scope).

### 6.2 Connection, reconnection, rest state

- One persistent TCP connection; reconnect with exponential backoff
  250 ms → 10 s, jittered. One `WARN` when it drops, one `INFO` when it
  recovers (no per-attempt spam).
- **Rest assertion** (all used relays off):
  - on every connect/reconnect, before the module is marked ready:
    `FC05 0x00FF = 0x0000` (all off), then control-mode check (§3);
  - every 60 s: `FC01` read-back; for each used relay that reads ON and has
    **no pulse in flight** (§6.3), `FC05 <addr> = 0x0000`. It MUST NOT cut a
    pulse in flight, so it never uses the all-off coil while any pulse is
    running. The in-flight test and the off write for a relay MUST be made
    while holding that relay's driver-level lock, the same lock `PulseFor`
    takes and keeps for the pulse duration, so a pulse that starts between
    the read-back and the write is never cut and a pulse never starts
    between the test and the write. In-flight tracking lives in the driver,
    not only in the plugin, so a `RELAY_TEST` or `edged io` pulse counts
    too.
  - an all-off on (re)connect does cut a pulse that was in flight when the
    link dropped; that is the fail-closed direction and is accepted (the
    flash-on is never re-issued, §6.3).
  - on adapter close (shutdown, config restart): all off, best effort.
- `GPIO`/`piTest` variants keep their current behaviour (no periodic rest).

### 6.3 Opens: mandatory local pulse (`TimedPulser`)

- The Modbus relay driver implements `RelayDriver` **and** the optional
  capability (design §4.2):

  ```go
  type TimedPulser interface {
      PulseFor(ctx context.Context, symbol string, d time.Duration) error
  }
  ```

  `PulseFor` sends one `FC05` to `0x0200 + (n-1)` with
  `ceil(d/100ms)` units and returns when the module echoes it.
- The `dry-contact-relay` plugin, for an NO-mode actuation, uses
  `PulseFor` when the driver implements it; it then holds the per-relay
  lock for `d` (so a second open of the same relay waits and the 60 s rest
  check sees the pulse as in flight).
- **No fallback.** On `modbus-tcp` the relay driver's `Set(ctx, sym, true)`
  MUST return an error (`SET_ON_FORBIDDEN`): only `Set(false)` (rest) is
  allowed. So if `PulseFor` fails (timeout, exception, disconnected) the open
  fails and is reported; `Set(true)` + sleep + `Set(false)` can never run
  from the host. A timed-out flash-on is **not retried** (it may have been
  applied). `PulseFor` with `d` above 10000 ms fails with
  `PULSE_OUT_OF_RANGE` without any Modbus request (§3).
- An open that arrives while the module is not connected/ready fails at
  once (`MODULE_DISCONNECTED`); it is never queued.
- GPIO and piTest drivers do not implement `TimedPulser`: unchanged.

### 6.4 Failure reporting

`ACCESS_RESULT` gains an optional member `relayError` (string code) on an
actuation that did not fire (`relayFired: false`). Old backends ignore it.
Codes: `MODULE_DISCONNECTED`, `MODULE_TIMEOUT`, `MODBUS_EXCEPTION_<hh>`,
`IFACE_MISSING`, `BIND_FAILED`, `CONTROL_MODE_NOT_NORMAL`,
`NC_NOT_SUPPORTED`, `SLOT_OUT_OF_RANGE`, `PULSE_OUT_OF_RANGE`,
`SET_ON_FORBIDDEN`. The same codes
are used in `ioController.lastErrorCode` and `lastRelayTest.errorCode`.
`schemas/events/access-result.schema.json` gains `relayError`.

### 6.5 Inputs

- One `FC02 0x0000 qty 8` per tick (`pollMs`), cached for the tick; every
  `ReadInput(n)` of that tick is served from the cache. A failed read makes
  `ReadInput` return an error (the loop already logs and skips the tick);
  inputs above `inputs` return an error without a Modbus request.
- The poll interval becomes a parameter of the input loop, set per variant
  (`modbus-tcp` → `pollMs`; others keep their current value).

## 7. Admin / backend API

All admin endpoints below are on the admin security chain, under
`/v1/edge/bridges/{bridgeId}`, answer RFC 7807 problems with `code`, and use
the **configure tier** (`EdgeBridgeAuthorizationPolicy.isAuthorizedFor`):
an unknown bridge or one the caller cannot configure (a GUARD included) is a
masked 404, like rename. Archived tenants: 403 `TENANT_ARCHIVED`. Module
`GATE_AUTOMATION` required (`CommunityModulesPort`), like OPEN_AP.

### 7.1 Read: `GET /v1/edge/bridges/{bridgeId}/io-controller`

`200`:

```json
{
  "bridgeId": "uuid",
  "config": {
    "schemaVersion": 1,
    "revision": 7,
    "variant": "modbus-tcp",
    "modbus": { "address": "192.168.50.2", "port": 502, "unitId": 1,
                "profile": "waveshare-eth-relay", "relays": 8, "inputs": 8,
                "timeoutMs": 300, "pollMs": 100 },
    "modulePasswordChangedAt": "ISO-8601 or null",
    "updatedAt": "ISO-8601",
    "updatedBy": "display name or null"
  },
  "reported": {
    "variant": "cm4-gpio",
    "supportedVariants": ["cm4-gpio", "modbus-tcp"],
    "ioController": { "...": "§5 object as last reported, plus reportedAt" }
  },
  "profiles": [ { "id": "waveshare-eth-relay", "label": "Waveshare Modbus POE ETH Relay (B/C)",
                  "relays": 8, "inputs": 8, "pulseUnitMs": 100 } ]
}
```

`config` is `null` when the bridge has no cloud config (it runs its
bootstrap). `reported` members are `null` until a heartbeat carries them
(old firmware). `profiles` is the backend's catalogue (same ids as edged).

### 7.2 Save: `PUT /v1/edge/bridges/{bridgeId}/io-controller`

Request:

```json
{
  "expectedRevision": 6,
  "variant": "modbus-tcp",
  "modbus": { "address": "192.168.50.2", "port": 502, "unitId": 1,
              "profile": "waveshare-eth-relay", "relays": 8, "inputs": 8,
              "timeoutMs": 300, "pollMs": 100 },
  "modulePasswordChanged": true
}
```

- `expectedRevision`: the revision the form was loaded with (`0` when
  `config` was `null`). Mismatch → `409 IO_CONFIG_REVISION_CONFLICT`.
- `modbus` members may be omitted to take the defaults of §2.2.
- Validation `422` with field errors (`variant`: `INVALID`; `modbus.address`:
  `INVALID_ADDRESS`; `modbus.port`: `OUT_OF_RANGE`; `modbus.unitId`,
  `modbus.relays`, `modbus.inputs`, `modbus.timeoutMs`, `modbus.pollMs`:
  `OUT_OF_RANGE`; `modbus.profile`: `UNKNOWN_PROFILE`; `modbus`: `REQUIRED`
  for `modbus-tcp`, `NOT_ALLOWED` otherwise).
- `422 VARIANT_NOT_SUPPORTED` when the bridge reported `supportedVariants`
  and `variant` is not in it. When it never reported them (old firmware),
  `409 BRIDGE_FIRMWARE_TOO_OLD` (the bridge would ignore the config).
- Switching to `modbus-tcp` while an access point of the bridge has
  `noNc = "NC"` → `409 IO_CONFIG_NC_ACCESS_POINTS` (problem member
  `accessPointIds`). While an AP uses a `slotNumber` > `relays` or a
  `diInputNumber` > `inputs` → `409 IO_CONFIG_SLOT_IN_USE` (`accessPointIds`).
- Concurrency: the save MUST lock the `edge_bridge` row (`SELECT … FOR
  UPDATE`) before checking the bridge's access points, and the access-point
  `POST/PATCH` of §7.3 MUST take the same row lock before reading the
  bridge's configured variant, so a concurrent AP edit cannot slip an NC
  or out-of-range AP past a config save (or the reverse). edged's refusal
  (§4.3 step 7) remains the backstop.
- Effects, in one transaction: persist with `revision = previous + 1`,
  `updatedAt/By`, `modulePasswordChangedAt`; write the audit row
  `BRIDGE_IO_CONFIG_UPDATED` (INFO, about the fraccionamiento, target
  `EdgeBridge`, metadata: revision before/after, variant before/after,
  modbus before/after — nothing secret exists to redact); enqueue the
  `IO_CONFIG_SYNC` hint (commandId `ios:<bridgeId>:<revision>`) for
  after-commit delivery. `200` with the §7.1 body. Saving an identical config
  is a no-op (`200`, same revision, no audit row, no hint). "Identical"
  compares `variant` and `modbus` with the §2.2 defaults applied (the
  canonical form of §4.3 step 2). A save that only changes
  `modulePasswordChanged` updates `modulePasswordChangedAt`, `updatedAt/By`
  and writes the audit row, but keeps the revision and sends no hint (the
  bridge never sees the attestation).

### 7.3 NC and slot range on access points

`POST/PATCH` of access points (existing `AccessPointServices`) on a bridge
whose **configured** `variant` is `modbus-tcp`, or whose **reported**
`variant` is `modbus-tcp`:

- `noNc = "NC"` → `422`, field `noNc`, code `NC_NOT_SUPPORTED_ON_MODBUS`.
- `slotNumber` > `relays` → `422`, field `slotNumber`, `OUT_OF_RANGE`;
  `diInputNumber` > `inputs` → `422`, field `diInputNumber`,
  `OUT_OF_RANGE`.

The limits `relays` / `inputs` are, in order: the saved cloud config's
(when its `variant` is `modbus-tcp`); else the last reported
`ioController.relays` / `ioController.inputs` (§5); else the profile's
maximum (8 / 8). edged stays the backstop (`SLOT_OUT_OF_RANGE`, §4.3
step 7).

Other bridges keep today's rules (NC allowed with the admin warning).

### 7.4 Per-relay test click: `POST /v1/edge/bridges/{bridgeId}/io-controller/test-relay`

The existing test-open needs an access point; the installer must click
relays **before** any AP exists, so this is a new command.

Request `{ "slot": 3 }` (1–`relays`, with `relays` resolved as in §7.3,
else `422 OUT_OF_RANGE`). Preconditions:
the bridge reported `variant = "modbus-tcp"` (else `409
RELAY_TEST_UNSUPPORTED`; GPIO/piTest bridges keep the AP-based "Probar
relé"). Cooldown: one test per bridge+slot every 2 s (`429` with
`Retry-After`). Effects: enqueue the command below, audit
`BRIDGE_RELAY_TEST_DISPATCHED` (metadata `commandId`, `slot`), `200 {
"commandId", "dispatched" }` (`202` when the bridge is offline, as `open`).

Command:

```json
{
  "protocolVersion": "0.1.1-alpha",
  "commandId": "uuid",
  "commandType": "RELAY_TEST",
  "issuedAt": "ISO-8601",
  "expiresAt": "issuedAt + 10 s",
  "payload": { "slot": 3, "pulseMs": 500 }
}
```

Bridge: enforces `expiresAt` (+ the OPEN_AP skew grace) and deduplicates
by `commandId` in the same idempotency cache as `OPEN_AP` (an SSE redelivery
or reconnect replay MUST NOT click twice), then the plugin pulses
`Relay_<slot>` with `PulseFor(payload.pulseMs)` (NO mode, no AP lookup),
serialized with any other pulse on that relay. A `slot` above the configured
`relays` is not fired (`SLOT_OUT_OF_RANGE`), and a `pulseMs` outside 50–10000
is not fired (`PULSE_OUT_OF_RANGE`). On
any variant other than `modbus-tcp` it does nothing and reports
`errorCode = UNSUPPORTED_ON_VARIANT`. Result: `lastRelayTest` in an
immediate heartbeat (§5). No `ACCESS_RESULT` (no access point). The admin
polls `GET .../io-controller` for up to 10 s and shows «Hizo clic» /
the error. Old bridges drop the unknown command (the admin never offers it
to them).

Schema: [`schemas/commands/relay-test.schema.json`](../schemas/commands/relay-test.schema.json).
`payload.pulseMs` is 50–10000 and the cloud sends 500; the bridge pulses
for the value it receives.

### 7.5 Bridge list DTO

`EdgeBridgeDto` (admin list) and the console's bridge DTO gain, all
nullable: `variant`, `supportedVariants`, `ioConfigVariant` (configured,
from the cloud config), `ioController` (§5 object + `reportedAt`). The
admin bridge page shows variant and module status from them.

### 7.6 RBAC

| Action | Backend predicate | Admin permission | Roles (SPA) |
|---|---|---|---|
| Read / save I/O config, test relay | `isAuthorizedFor` (configure tier) | new `bridges.ioConfig` | `SECTOR_ADMIN`, `FRACCIONAMIENTO_ADMIN`, `COMPANY_ADMIN` |

`PERMISSION_MODULES['bridges.ioConfig'] = 'GATE_AUTOMATION'`. GUARD and
MESA_DIRECTIVA never. There is no installer role in the system; the design's
"instalador / RESIDENCE_ADMIN / soporte" maps to the configure tier
(installers act with a fraccionamiento admin account) plus Colmena support
through the platform console (§10, optional facade). No new backend role.

### 7.7 Audit actions

New `AuditAction` values (identity module, also in `AuditLogSearchCriteria`
edge group): `BRIDGE_IO_CONFIG_UPDATED`, `BRIDGE_RELAY_TEST_DISPATCHED`.

## 8. Local diagnostics CLI

edged gains an `io` subcommand (same pattern as `factory-reset`), run with
root on the host (design §5.4: no local users, admin access to the machine
is the gate):

- `edged io probe`: resolves the effective plan (cloud file or
  `hardware.env`), connects through `COLMENA_MODBUS_IFACE`, prints firmware,
  control modes, relay read-back and inputs, plus the module set-up
  checklist (§3). Read-only; allowed while edged runs.
- `edged io click <n>`: one `PulseFor(500 ms)` on relay *n*. Refuses while
  the daemon holds the I/O lock `/var/lib/colmena-edge/io.lock` (`flock`,
  held by edged for its lifetime on `modbus-tcp`): stop `colmena-edge`
  first. No local web endpoint ever actuates a `modbus-tcp` relay.

(The `colmena-bridge` name in the design is already the macOS provisioning
CLI in `colmena-edge-image/scripts/colmena-bridge`; hence `edged io`.)

## 9. Host requirements and installers

### 9.1 CM4 image (`colmena-edge-image`)

- The image keeps building `cm4-gpio` (default) and `revpi-connect4`; no new
  `HW=` value. A CM4 becomes `modbus-tcp` only from the admin (§4).
- udev rule `62-colmena-io.rules`: names a USB Ethernet adapter of the
  validated lists (drivers `r8152` and `ax88179_178a`) by the **physical USB
  socket** of the carrier: path `1-1.2` → `colmena-io`, any other →
  `colmena-lpr`; sets `power/control=on` (autosuspend off). Never by order of
  appearance: with two adapters the relays could lose their port.
- NetworkManager keyfiles: `colmena-io` `192.168.50.1/29` and `colmena-lpr`
  `10.77.2.2/30`, both `ipv4.method=manual`, no gateway,
  `ipv4.never-default=true`, `ipv6.method=disabled`, `autoconnect=true`.
- nftables, for both interfaces: drop forwarding to/from them; drop inbound
  except established/related.
- `colmena-setup-wizard`: `hwcontrol.ParseVariant` accepts `modbus-tcp`
  (so a hand-edited `hardware.env` does not crash it) with a backend whose
  `Scan` describes «Módulo Modbus: se configura desde el admin» and whose
  test-fire always answers "not available" (409). The wizard never talks
  Modbus.
- `colmena-edge.service`: no capability change (§6.1). Keep
  `BindReadOnlyPaths` on `hardware.env`.

### 9.2 Generic Linux (`.deb`, design §5.2)

- Package installs edged, the existing unit, user `colmena-edge`, dirs
  0700, the same udev rule but **by MAC** of the interface the installer
  picks, the NetworkManager or systemd-networkd config for `colmena-io` of
  §9.1, the nftables rules, and writes `hardware.env` as in §2.2.
- The installer refuses to finish when: fewer than two Ethernet interfaces;
  the chosen interface has a default route; the module does not answer
  `edged io probe` on that interface only.
- No local web endpoint configures the module; pairing is edged's existing
  wizard (claim-v1).

## 10. Presets (all variants)

| `deviceType` | `defaultPulseMs` | `defaultNoNc` | Repos |
|---|---|---|---|
| `MAG_LOCK` | **4000** (was 3000) | **NO** (backend was NC) | backend `WellKnownDeviceType`, admin `WELL_KNOWN_DEVICE_TYPES` (description: «el pulso de 4 s le corta la corriente») |
| `ELECTRIC_STRIKE` | **4000** (was 800) | NO | both |

Presets only pre-fill the form; existing access points keep their stored
values (no data migration).

## 11. Compatibility and rollout

- **Old bridges** (no support): ignore `snapshot.ioController`, drop
  `IO_CONFIG_SYNC` and `RELAY_TEST` (unknown command types), never report
  `supportedVariants`, so the backend refuses to save their config
  (`BRIDGE_FIRMWARE_TOO_OLD`) and the admin hides the form.
- **Old backends**: never send the new member or commands; ignore the new
  heartbeat and `ACCESS_RESULT` members. A new edged on an old backend runs
  its bootstrap plan exactly as today.
- **GPIO / piTest bridges** with no cloud config: behaviour identical to
  today (same resolution, same plugin path, no periodic rest, no
  `TimedPulser`). The only additions they show are the heartbeat members.
- No new event type is introduced (§1.1).

Merge/deploy order:

1. `colmena-edge-protocol`: this document + schemas + changelog.
2. `colmena-backend` (staging): migration, endpoints, snapshot member, hint,
   heartbeat ingest, AP NC/slot rules, presets, audit actions. Deploy to STG.
3. `colmena-edge` phase 1 (main): variant, Modbus package, TimedPulser,
   cloud config apply, heartbeat, `RELAY_TEST`, `edged io`. Works against
   old and new backends.
4. `colmena-admin` (staging): permission, form, test click, NC hiding,
   presets, bridge page. Needs step 2 on the same environment.
5. `colmena-edge-image` (staging): udev/NM/nftables, wizard variant
   tolerance, pin the edged version that has step 3.
6. `colmena-edge` phase 2: `.deb` + signed apt repo (needs a GPG signing key:
   **follow-up, gated on a missing secret**; no key is created by this work).

## 12. Implementation tasks: files to touch

### 12.1 `colmena-edge-protocol` (main)

- `docs/io-controller-modbus.md` (this file).
- `docs/wire-protocol.md`: §2.2 `relayError`, §2.3 new heartbeat members,
  §3 envelope enum + `IO_CONFIG_SYNC` and `RELAY_TEST` subsections, snapshot
  `ioController` member; link here.
- `schemas/events/device-health.schema.json`,
  `schemas/events/access-result.schema.json` (new members);
  new `schemas/commands/io-config-sync.schema.json`,
  `schemas/commands/relay-test.schema.json`,
  `schemas/http/snapshot-io-controller.schema.json`;
  examples in `examples/payloads/`.
- `conformance/test-vectors/edge-side/io-controller-config/cases.json`
  (valid/invalid configs → expected rejection codes; pulse rounding).
- `CHANGELOG.md` `[Unreleased]`.

### 12.2 `colmena-edge` phase 1 (main)

- `internal/hardware/variant.go`: `VariantModbusTCP`, parse; tests.
- New `internal/hardware/modbus/`: `config.go` (env + cloud parsing,
  validation §2.2/§4.1), `client.go` (transport interface), `tcp.go`
  (persistent client, backoff, `SO_BINDTODEVICE` in `bind_linux.go` /
  `bind_other.go`), `profile.go` (§3), `relay_driver.go` (`Set` rest-only,
  `PulseFor`, rest loop, in-flight tracking, control-mode check),
  `input_reader.go` (bulk cached read), fake Modbus server for tests.
- `plugins/dry-contact-relay/relaydriver.go`: `TimedPulser`;
  `plugin.go`: prefer `PulseFor` in NO mode, NC/slot refusal on
  `modbus-tcp`, `RELAY_TEST` handling, `relayError` in results.
- `cmd/edged/hardware.go`: plan from cloud file > env; `supportedVariants`;
  build modbus adapters; I/O lock; on a `cm4-gpio` bootstrap running
  `modbus-tcp`, still build the GPIO relay bank and `Rest` it (§4.3 step 5). `cmd/edged/main.go`: `io` subcommand
  (new `cmd/edged/io_cli.go`), restart on config change.
- `internal/core/types.go` (`CommandTypeIOConfigSync`,
  `CommandTypeRelayTest`, `Snapshot.IOController`, health members),
  `internal/core/daemon.go` (hint → reconcile, apply/persist/restart,
  immediate heartbeats), `internal/core/input_loop.go` (configurable poll),
  `internal/core/decommission.go` (delete `io-controller.json`).
- `internal/cloudclient/codec.go`: snapshot `ioController`, new commands,
  `deviceHealthPayload` + `accessResultPayload` members.
- New `internal/ioconfig/` (or in `internal/storage/`): atomic persistence
  of `io-controller.json`.
- `deployments/systemd/colmena-edge.service`: comment only (no caps).
- `README.md` "Hardware variants".

### 12.3 `colmena-edge` phase 2 (main)

- `.github/workflows/ci.yml`: amd64 + arm64 builds, `.deb` packaging job.
- New `packaging/deb/` (control, postinst/prerm, udev rule template by MAC,
  networkd/NM template, nftables, `hardware.env` template), install script
  `packaging/install.sh` (signature check). Signing key: secret not present
  → job skipped, reported as follow-up.

### 12.4 `colmena-edge-image` (staging)

- `customize/files/62-colmena-io.rules` (new), NM keyfile (new),
  nftables file (new), `customize/customize.sh` (install them).
- `wizard/internal/hwcontrol/variant.go` (+ test): accept `modbus-tcp`;
  `wizard/internal/hwcontrol/backend.go`: a no-op Modbus backend;
  `wizard/internal/httpserver/handlers.go`: test-fire 409 on it.
- `docs/` new `modbus-io.md` (module set-up checklist §3, wiring
  COM+NO / maglock COM+NC, §9.1 network).
- `Makefile` / workflows: pin the edged version with this support.

### 12.5 `colmena-backend` (staging)

- Migration `V<next>__edge_bridge_io_controller.sql` (next free above
  `origin/staging` at merge time; V144 today): columns on `edge_bridge`
  (reuse the row, no new table): `io_config_revision INT NOT NULL DEFAULT 0`,
  `io_variant TEXT NULL`, `io_modbus_address TEXT`, `io_modbus_port INT`,
  `io_modbus_unit_id INT`, `io_modbus_profile TEXT`, `io_modbus_relays INT`,
  `io_modbus_inputs INT`, `io_modbus_timeout_ms INT`, `io_modbus_poll_ms INT`,
  `io_module_password_changed_at TIMESTAMPTZ`, `io_config_updated_at`,
  `io_config_updated_by UUID`; reported health: `reported_variant TEXT`,
  `reported_supported_variants TEXT`, `reported_io_controller JSONB`,
  `reported_io_controller_at TIMESTAMPTZ`. CHECKs on ranges; TEXT for enums.
- `modules/edge/.../domain/model/EdgeBridge.kt` (+ `IoControllerConfig`
  value object with validation §4.1, `IoControllerHealth`),
  `infrastructure/outbound/persistence/EdgeBridgeJpaEntity.kt`,
  `EdgeBridgeMappers.kt`.
- New `application/IoControllerServices.kt` (get/save/test-relay, audit,
  hint enqueue after commit), `domain/port/input/IoControllerUseCases.kt`,
  `application/EdgeIoConfigSyncEnvelope.kt`,
  `application/EdgeRelayTestEnvelope.kt`.
- `infrastructure/inbound/rest/EdgeAdminController.kt` (or a new
  `EdgeIoControllerController.kt`): the three endpoints +
  `@RegisterReflectionForBinding` DTOs; `EdgeBridgeDto` members.
- `infrastructure/inbound/rest/EdgeSnapshotController.kt`:
  `EdgeSnapshotResponse.ioController`.
- `infrastructure/inbound/rest/EdgeEventsController.kt`
  (`DeviceHealthPayloadWire`, `AccessResultPayloadWire.relayError`),
  `domain/port/input/IngestEdgeEventUseCase.kt`,
  `application/IngestEdgeEventService.kt` (`applyHealth` stores by
  presence).
- `application/AccessPointServices.kt`: §7.3 rules.
- `domain/model/EdgeAccessPoint.kt`: `WellKnownDeviceType` presets (§10).
- `modules/identity/.../audit/domain/model/AuditAction.kt`,
  `AuditLogSearchCriteria.kt`: two actions.
- Optional: platform facade `PlatformBridgesController` read-only fields.
- Tests: unit (validation, revision conflict, NC/slot rules), `*PostgresIT`
  for the migration and audited writes, controller tests; run
  `scripts/verify-wire-keys.sh`.

### 12.6 `colmena-admin` (staging)

- `src/shared/auth/permissions.ts` (+ test): `bridges.ioConfig`.
- `src/features/edge-bridges/domain/EdgeBridge.ts`: new DTO members;
  new `domain/IoController.ts` (schema, ranges, defaults, error codes).
- `infrastructure/edgeBridgesApi.ts` (or new `ioControllerApi.ts`): GET/PUT/
  test-relay.
- `application/` new `useIoController.ts`.
- `presentation/EdgeBridgeDetailPage.tsx`: variant + module status;
  new `presentation/components/IoControllerCard.tsx` (form, checklist,
  per-relay test buttons, pending/applied/rejected revision).
- `presentation/components/DeviceConfigFieldset.tsx`,
  `domain/EdgeAccessPoint.ts`: hide NC for `modbus-tcp`, slot/input max from
  config, presets 4000/NO, `NC_NOT_SUPPORTED_ON_MODBUS` copy.

### 12.7 `colmena-platform` (staging, optional)

- `src/data/dto/EdgeFleetDtos.ts` and the bridge detail view: show
  `variant` and module status read-only.

## 13. Open points (not blocking v1)

- Bench results of §3 "to confirm" items may tighten defaults
  (`timeoutMs`, `pollMs`) or reject the module (design §12.3).
- Whether a module disconnect should flip the bridge to `DEGRADED` and
  alert operators (v1: report only).
- A platform-console write path (support editing I/O config for a tenant)
  would need its own facade and step-up rules.
