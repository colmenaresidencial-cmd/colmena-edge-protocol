# Wire Protocol Specification

> **Version:** 0.1.1-alpha · **Status:** draft · **Conformance:**
> implementations MUST advertise the highest version they fully support in
> the handshake.

This document defines every message that travels between the Colmena Cloud
and an Edge bridge. The protocol is JSON over HTTPS for client-initiated
operations and Server-Sent Events (SSE) for the long-lived cloud → edge
command channel.

## 1. Transport

Two endpoint families on the cloud side. Both require a per-bridge bearer
token obtained during [pairing](pairing.md).

| Direction       | Protocol                                          | URL                                       |
|-----------------|---------------------------------------------------|-------------------------------------------|
| edge → cloud    | HTTPS `POST` with idempotent retries              | `/v1/edge/events`                         |
| cloud → edge    | SSE long poll (`text/event-stream`)               | `/v1/edge/commands`                       |
| pairing only    | HTTPS `POST` (anonymous, bridge public key)       | `/v1/edge/codes`                          |
| pairing only    | HTTPS `POST` (admin JWT, from the admin SPA)      | `/v1/edge/pair`                           |
| pairing only    | HTTPS `POST` (anonymous, Ed25519-signed)          | `/v1/edge/claim` ([claim-v1](pairing-claim-v1.md)) |
| health probe    | HTTPS `POST` (auth required)                      | `/v1/edge/heartbeat`                      |
| edge → cloud    | HTTPS `GET`, conditional (`If-None-Match`)        | `/v1/edge/guest-passes` (§7.3)            |
| edge → cloud    | HTTPS `GET`, conditional (`If-None-Match`)        | `/v1/edge/resident-credentials` (§8.2)    |
| decommission    | HTTPS `POST` (bearer + Ed25519-signed)            | `/v1/edge/self/revoke` ([self-revoke](bridge-self-revoke.md), §3.7) |

Every bearer-authenticated bridge → cloud call (`/v1/edge/events`,
`/v1/edge/commands` (its opening request), `/v1/edge/snapshot`,
`/v1/edge/heartbeat`, `/v1/edge/guest-passes`, `/v1/edge/resident-credentials`,
`/v1/edge/self/revoke`, and
any bearer endpoint added later) is also signed with the bridge's Ed25519
key (`X-Colmena-Timestamp`, `X-Colmena-Nonce`, `X-Colmena-Signature`) as
specified in [bridge-request-signing.md](bridge-request-signing.md) §4.1,
so a leaked token alone cannot impersonate a bridge. Signature failures are
`403` problems ([schema](../schemas/edge/request-signing-problem.schema.json)),
never `401`. Not signed with these headers: `/v1/edge/codes` and
`/v1/edge/claim` (anonymous, they sign their own strings), `/v1/edge/probe`,
and the admin `/v1/edge/pair`.

### 1.1 Why SSE and not WebSocket / MQTT / gRPC

SSE is one-way (cloud → edge) which fits the command channel exactly. It
runs over plain HTTPS so every reverse proxy / CDN / corporate firewall
allows it without special config — and that matters because Edge bridges
will live on residential / commercial connections we don't control. The
edge → cloud direction uses regular HTTPS POSTs which are equally
firewall-friendly.

WebSocket adds bidirectional complexity we don't need. MQTT requires a
broker (one more thing to operate). gRPC streaming has poor reverse-proxy
support and would force us to expose HTTP/2 trailers, which some shared
hosting blocks.

### 1.2 Idempotency

Every edge → cloud event carries an `eventId`: an opaque idempotency key of
up to 128 characters, fixed by the edge when the event is created (a UUIDv4,
or a key derived from another stable id, see §2.2). The cloud MUST accept
duplicate `eventId`s as silent no-ops and MUST NOT parse them. This is what
makes "buffer locally, retry on reconnect" safe without de-dup logic on the
edge.

### 1.3 Versioning of message bodies

Every message body includes a top-level `protocolVersion` field set to the
exact version the sender implements (e.g. `"0.1.0-alpha"`). Receivers MUST:

- Accept a message whose `protocolVersion` matches their own major+minor
  exactly.
- Accept a message from one minor version below their own as long as no
  required field is missing.
- Reject any message from a major version other than their own with HTTP
  `426 Upgrade Required` (or close the SSE stream with `event: error`
  carrying the same status).

## 2. Edge → Cloud events

Every event has the envelope:

```json
{
  "protocolVersion": "0.1.0-alpha",
  "eventId": "opaque idempotency key, ≤128 chars (usually a UUIDv4, §1.2)",
  "eventType": "ACCESS_REQUEST | ACCESS_RESULT | DEVICE_HEALTH | PAIR_HANDSHAKE | PLATE_READ",
  "edgeBridgeId": "uuid-v4 assigned at pairing",
  "occurredAt": "ISO-8601 with timezone",
  "payload": { /* per-type, see below */ }
}
```

### 2.1 `ACCESS_REQUEST`

Fired when a credential is presented at a reader and the edge needs the
cloud to decide. Used only when the local policy cache is insufficient — the
common path (cached credential) emits `ACCESS_RESULT` directly without ever
asking.

```json
"payload": {
  "accessPointId": "uuid",
  "method": "HCE_PHONE | RFID_CARD | GUEST_QR | LPR_PLATE | INTERCOM",
  "credentialEvidence": {
    "rfidTag": "hex string, present for RFID_CARD",
    "qrPayload": "base64 of the signed QR bundle, present for GUEST_QR",
    "plateText": "string, present for LPR_PLATE",
    "signature": "hex of Ed25519 signature, present for HCE_PHONE"
  },
  "pluginId": "id of the plugin that captured the read"
}
```

The cloud responds with an `ACCESS_DECISION` command (see §3.2) on the SSE
channel within 5 seconds. If the edge times out it falls back to
fail-closed (deny) and logs the timeout as a `DEVICE_HEALTH` event.

### 2.2 `ACCESS_RESULT`

Fired AFTER the edge has decided locally or after acting on a cloud
decision. This is the audit-of-record event — the cloud uses it to populate
the access history and emit push notifications.

```json
"payload": {
  "accessPointId": "uuid",
  "credentialId": "uuid or null if anonymous",
  "method": "...",
  "granted": true,
  "decisionSource": "EDGE_LOCAL | CLOUD | GUARD_OVERRIDE",
  "reason": "OK | EXPIRED | OUTSIDE_HOURS | REVOKED | UNKNOWN_CREDENTIAL | ...",
  "relayFired": true,
  "openedAt": "ISO-8601 or null if not granted"
}
```

`decisionSource` distinguishes who decided. `EDGE_LOCAL` means the policy
cache resolved it; `CLOUD` means we waited for an `ACCESS_DECISION`;
`GUARD_OVERRIDE` means a human in caseta pressed the manual button.

**Guest-pass fields (0.1.1-alpha, additive).** A decision taken by the
bridge on a guest pass (`method: "GUEST_QR"`, `decisionSource:
"EDGE_LOCAL"`, §7.5) also carries:

```json
"payload": {
  "credentialId": "guestId of the matched pass",
  "codeHash": "lowercase hex SHA-256 of the presented code (§7.2), never the code",
  "direction": "ENTRY | EXIT"
}
```

Both new members are optional for every other kind of `ACCESS_RESULT`;
receivers MUST ignore members they do not know. The `reason` enum gains
`NOT_YET_VALID`, `ANTI_PASSBACK` and `CACHE_STALE` (§7.5), and `NOT_INSIDE`
for a code refused at an exit reader (§7.5.1). The schema is
[`schemas/events/access-result.schema.json`](../schemas/events/access-result.schema.json).

**Resident codes (0.1.1-alpha, additive).** A grant the bridge gave to a
resident door code (§8) has `method: "RESIDENT_QR"` and `decisionSource:
"EDGE_LOCAL"`, and always carries `credentialId` and `direction`. It has no
`codeHash`. Denials send no event.

**I/O controller field (additive).** An actuation that did not fire
(`relayFired: false`) MAY carry `relayError`, a code saying why
(`MODULE_DISCONNECTED`, `MODULE_TIMEOUT`, `MODBUS_EXCEPTION_<hh>`,
`IFACE_MISSING`, `BIND_FAILED`, `CONTROL_MODE_NOT_NORMAL`,
`NC_NOT_SUPPORTED`, `SLOT_OUT_OF_RANGE`, `PULSE_OUT_OF_RANGE`,
`SET_ON_FORBIDDEN`); see
[`io-controller-modbus.md` §6.4](io-controller-modbus.md#64-failure-reporting).
Receivers MUST tolerate codes they do not know.

One more code is not a fault of the equipment: `LANE_JUST_OPENED`, when the
bridge refused an `OPEN_AP` with `notIfOpenedSince` because it could not prove
that the lane had not just been opened (§9.4).

`eventId` is an opaque idempotency key (≤128 chars): a UUIDv4 for events the
bridge decides itself, and `<commandId>-ack` for a relay plugin's
acknowledgement of an `OPEN_AP`, so it is stable across buffer replays. A
local guest-pass grant uses its `useId`, so an event re-emitted from the
pass-use outbox (§7.4) deduplicates against the original.

### 2.3 `DEVICE_HEALTH`

Sent periodically (every 60s while online, immediately on degraded state
change) so the cloud can render edge-bridge health in the admin SPA.

```json
"payload": {
  "uptime_s": 12345,
  "lastCloudReachableAt": "ISO-8601",
  "plugins": [
    { "id": "shelly-mqtt", "version": "0.1.0", "status": "ONLINE | DEGRADED | OFFLINE", "lastError": null }
  ],
  "accessPoints": [
    { "id": "uuid", "lastRelayFireAt": "ISO-8601 or null", "lastReaderEventAt": "ISO-8601 or null" }
  ],
  "policyCache": {
    "lastSyncAt": "ISO-8601",
    "credentialCount": 247,
    "isStale": false
  },
  "buffer": {
    "pendingEvents": 0,
    "oldestPendingAt": null
  }
}
```

`policyCache.isStale` becomes `true` when the cache is older than the
configured TTL (default 24h). Stale-but-functional is a yellow state, not
red — operation continues but the admin SPA shows a warning.

The reference implementation currently sends a compact form of this payload
(`status`, `protocolVersion`, `uptimeSeconds`, `pendingBufferedEvents`). The
cloud also accepts an optional `localIp`. Every member is optional and
receivers MUST ignore members they do not know. See
[`schemas/events/device-health.schema.json`](../schemas/events/device-health.schema.json).

**Guest-pass freshness fields (0.1.1-alpha, additive).** A bridge that
implements guest-pass sync (§7) adds:

```json
"payload": {
  "guestPassesSyncedAt": "ISO-8601 or null — syncedAt of the pass cache; null = never synced",
  "guestPassCount": 3,
  "pendingPassUses": 0,
  "unknownCodeCount": 2
}
```

| Field | Meaning |
|---|---|
| `guestPassesSyncedAt` | The cache's `syncedAt` (§7.4). Absent: the bridge does not implement guest passes. |
| `guestPassCount` | Passes in the local cache. |
| `pendingPassUses` | Local grants, entries and exits, whose `ACCESS_RESULT` the cloud has not acknowledged yet. Includes resident entries (§8). |
| `unknownCodeCount` | Presentations at guest-pass readers that matched no cached pass (unknown, malformed or guard codes; at an exit reader, nothing the bridge knows, §7.5.1), and resident codes denied by rows 2 to 4 of §8.4, counted since the daemon started. The cloud derives a rate from successive reports and resets its baseline when `uptimeSeconds` drops. |

The cloud SHOULD alert operators when an `ONLINE` bridge reports a
`guestPassesSyncedAt` more than 2 minutes old: it is reachable but its pulls
are failing, and it will fail closed once the cache passes `staleAfterSec`.

**I/O controller fields (additive).** A bridge that implements
[`io-controller-modbus.md`](io-controller-modbus.md) adds, on every variant:

```json
"payload": {
  "variant": "revpi-connect4 | cm4-gpio | modbus-tcp",
  "supportedVariants": ["cm4-gpio", "modbus-tcp"],
  "ioController": {
    "configSource": "CLOUD | LOCAL",
    "appliedRevision": 7,
    "rejectedRevision": null,
    "rejectedCode": null,
    "profile": "waveshare-eth-relay",
    "relays": 8,
    "inputs": 8,
    "connected": true,
    "lastGoodReadAt": "ISO-8601 or null",
    "firmware": "V2.00",
    "lastErrorCode": null,
    "lastRelayTest": { "commandId": "…", "slot": 3, "fired": true, "errorCode": null, "at": "ISO-8601" }
  }
}
```

`profile`, `relays`, `inputs`, `connected`, `lastGoodReadAt`, `firmware`
and `lastErrorCode` appear only on `modbus-tcp`; `ioController` comes only
together with `variant` and `supportedVariants`. The bridge sends an extra `DEVICE_HEALTH` at
once (at most one extra per 5 s) when `connected` changes, when a cloud
config is applied or rejected, and after a `RELAY_TEST`. Module health does
not change `status`. Full semantics in
[`io-controller-modbus.md` §5](io-controller-modbus.md#5-heartbeat-additions-device_health).

**Plate reader (additive).** A bridge linked to a plate reader (§9) adds one
object. It is absent when no reader is linked.

```json
"payload": {
  "plateReader": { "connected": true, "lastContactAt": "ISO-8601 or null", "errorCode": null }
}
```

`connected`: the last request to the reader was answered and authenticated.
`lastContactAt`: the last time that happened, `null` if never. `errorCode`:
`null`, or the first of these that applies:

| Code | Means |
|---|---|
| `READER_LINK_INVALID`, `READER_ADDRESS_REFUSED` | The bridge's link file cannot be used |
| `READER_CERT_MISMATCH`, `READER_UNAUTHORIZED` | Pair the reader again |
| `READER_UNREACHABLE`, `READER_PROTOCOL` | Cable, power or version |
| `READER_OFF` | The reader answers, but it is switched off |
| `BRIDGE_CLOCK` | The bridge does not trust its own clock (§9.2) |
| `READER_CLOCK` | The reader says its clock is not good |

It does not change `status` and causes no extra heartbeat. It never says a
count, a lane or a plate.

**Software (additive).** A bridge that implements
[`software-update.md`](software-update.md) adds `software`: which program runs,
whether it can be updated remotely (`updater`) and how the last order goes
(`update`). Full semantics in
[`software-update.md` §8](software-update.md#8-the-report-software-in-device_health).

### 2.4 `PAIR_HANDSHAKE`

One-time event sent right after a successful pairing. Establishes the
bridge's identity and discovers its plugins. See [`pairing.md`](pairing.md).

### 2.5 `PLATE_READ` (additive)

What the site's plate reader read when a car stopped at a lane, as text. The
bridge asks for nothing and waits for nothing: the cloud decides, and it may
send an `OPEN_AP` with `notIfOpenedSince` (§3.1). Sent only while the snapshot
says so (§9.1), under the rules of §9.2.

```json
"payload": {
  "passageId": "uuid of one car passing one lane",
  "revision": 0,
  "laneId": "entrada-1",
  "direction": "ENTRY | EXIT",
  "outcome": "READ | READ_AMBIGUOUS | OCCLUDED | UNREADABLE",
  "plateText": "only with READ",
  "candidates": [ { "text": "up to 16", "p": 0.71 } ],
  "pCorrect": 0.998,
  "gateReady": true,
  "ageMs": 310,
  "validForMs": 9400,
  "live": true,
  "laneGuard": true,
  "flags": { "stopped": true, "queuedBefore": false, "degraded": [] },
  "release": "lpr-1.0.0"
}
```

`eventId` is exactly `<passageId>:<revision>`. `occurredAt` is the time of the
decision **on the bridge's clock**. `plateText`, `pCorrect`, `ageMs` and
`release` are omitted when there is no usable value; the bridge always sends
the other members, and a receiver reads an absent boolean as `false`. The
payload accepts unknown members. No image ever travels, nor a reference to one.

**The payload holds a license plate.** Neither side writes it to a log, an
error, an audit row or a heartbeat; `eventId`, `passageId` and `laneId` may be
logged. Schema:
[`schemas/events/plate-read.schema.json`](../schemas/events/plate-read.schema.json).

## 3. Cloud → Edge commands

Every command has the envelope:

```json
{
  "protocolVersion": "0.1.0-alpha",
  "commandId": "opaque string, ≤128 chars (a UUIDv4 for most commands)",
  "commandType": "OPEN_AP | CREDENTIAL_UPSERT | CREDENTIAL_REVOKE | CONFIG_UPDATE | ACCESS_DECISION | GUEST_PASSES_SYNC | WIPE | IO_CONFIG_SYNC | RELAY_TEST",
  "issuedAt": "ISO-8601",
  "expiresAt": "ISO-8601 — edge SHOULD drop if past this",
  "payload": { /* per-type */ }
}
```

The cloud emits these on the SSE channel as discrete `event:` blocks. The
edge MUST acknowledge processing by emitting a corresponding `ACCESS_RESULT`
(for operational commands) or a `COMMAND_ACK` health-style event (for
config commands). Hints (`GUEST_PASSES_SYNC`, `IO_CONFIG_SYNC`) are not
acknowledged; `RELAY_TEST` reports through `DEVICE_HEALTH` (§3.9); an
`OPEN_AP` with `notIfOpenedSince` that may have fired is not answered (§9.4).

A bridge MUST ignore a `commandType` it does not know (log and drop), and
MUST treat `commandId` as an opaque string: it is not always a UUID.

### 3.1 `OPEN_AP`

Triggered by the caseta tablet via the cloud, or by an automated rule
(e.g. scheduled mass-open). The edge fires the AP's relay binding.

```json
"payload": {
  "accessPointId": "uuid",
  "requestedBy": {
    "kind": "GUARD | RESIDENT | SYSTEM",
    "userId": "uuid or null for SYSTEM",
    "displayName": "string for audit"
  },
  "ttlMs": 1000,
  "reason": "free-text for audit",
  "notIfOpenedSince": "optional ISO-8601, on the bridge's clock"
}
```

`notIfOpenedSince` (additive) makes the order **guarded**: the bridge fires only
if it can prove that the last movement of that relay ended before that instant
(§9.4). Without the member the order fires as always. The cloud sends it with
every order it gives on its own after a `PLATE_READ`.

### 3.2 `ACCESS_DECISION`

Cloud's response to an `ACCESS_REQUEST` (§2.1). Always sent in reply within
5s or the edge times out.

```json
"payload": {
  "inResponseToEventId": "uuid of the ACCESS_REQUEST",
  "granted": true,
  "credentialId": "uuid",
  "reason": "OK | ...",
  "ttlMs": 1000
}
```

### 3.3 `CREDENTIAL_UPSERT`

Adds or updates a credential in the edge's local policy cache. Fired when a
resident is added, a guest QR is issued, or any credential mutation lands.

```json
"payload": {
  "credentialId": "uuid",
  "tag": "hex string of the RFID tag if applicable",
  "publicKey": "base64 Ed25519 public key for HCE / signed-QR validation",
  "scope": ["accessPointId1", "accessPointId2"],
  "validFrom": "ISO-8601",
  "validUntil": "ISO-8601",
  "schedule": "weekly recurring rule (RFC 5545 RRULE) or null"
}
```

The edge MUST persist this to its local SQLite and broadcast a
`CONFIG_UPDATE_ACK` health event with the new credential count.

### 3.4 `CREDENTIAL_REVOKE`

Removes a credential immediately. Higher priority than `CREDENTIAL_UPSERT` —
the edge MUST process revocations before any pending upserts.

```json
"payload": {
  "credentialId": "uuid",
  "reason": "ADMIN_REVOKED | RESIDENT_LEFT | LOST_CARD | SECURITY"
}
```

### 3.5 `CONFIG_UPDATE`

Modifies an access point's configuration (auth methods, schedule,
guard-mediated flag). The edge re-evaluates routing rules immediately.

```json
"payload": {
  "accessPointId": "uuid",
  "authMethods": ["HCE_PHONE", "RFID_CARD", "GUEST_QR"],
  "guardMediated": false,
  "operatingHours": "RRULE or null (24/7)",
  "relayBinding": {
    "type": "LOCAL_READER_INTERNAL | BACKEND_CONTROLLED | VIRTUAL",
    "pluginId": "id of the plugin that handles the binding",
    "config": { /* plugin-specific opaque blob */ }
  }
}
```

`relayBinding.config` is intentionally opaque — only the named plugin reads
it. This keeps the protocol stable when a new fabricant's plugin needs a
field nobody else does.

### 3.6 `GUEST_PASSES_SYNC` (0.1.1-alpha)

A hint: the bridge's guest-pass list changed. It carries no data. On
receipt the bridge schedules a pull of `GET /v1/edge/guest-passes` (§7.4).

```json
{
  "protocolVersion": "0.1.1-alpha",
  "commandId": "gps:<bridgeId>:<time bucket>",
  "commandType": "GUEST_PASSES_SYNC",
  "issuedAt": "ISO-8601",
  "expiresAt": "ISO-8601 (optional, ~2 min after issuedAt)",
  "payload": {}
}
```

- The cloud enqueues one hint per bridge of the community after **any**
  change that can alter that bridge's list (issue, cancel, arrival, exit,
  renew, update, automatic close). A change of **who is inside** alters
  `exits` (§7.3) whatever caused it: a reader, a plate, a guard's scan, a
  manual arrival or exit, a cancellation, the nightly close. It SHOULD
  coalesce bursts by deriving `commandId` from the bridge and a short time
  bucket, so duplicates collapse in its outbox.
- **Coalescing invariant.** A hint that is dropped as a duplicate is covered
  only if the pull triggered by the surviving hint reads the list after the
  dropped change committed. So when the cloud coalesces by time bucket:
  - the bucket is derived from a clock read **after** the change committed
    (an after-commit hook, not the transaction's start time), and
  - the bucket is **at most 2 seconds** wide, which is the bridge's minimum
    debounce (§7.4). A pull then starts at least 2 s after the first hint of
    the bucket was enqueued, so it sees every change of that bucket.

  An outbox that only collapses hints not yet delivered satisfies the
  invariant whatever the bucket width.
- The hint only speeds convergence up. Delivery is best-effort: a lost,
  late or expired hint is harmless because the bridge also pulls on every
  reconnect and periodically (§7.4).
- `payload` is `{}` in 0.1.x; receivers MUST ignore any members.
- A bridge without guest-pass support ignores the command (unknown type).
- **It now means "pull your lists again".** A bridge with resident credentials
  (§8) also pulls `GET /v1/edge/resident-credentials` on this hint. The cloud
  sends it as well when a resident loses access or the feature is switched; a
  bridge without §8 then makes one harmless pull of its guest list.

Schema: [`schemas/commands/guest-passes-sync.schema.json`](../schemas/commands/guest-passes-sync.schema.json).

### 3.7 `WIPE` (decommission)

Tells the bridge to decommission itself: forget its tenant identity and go
back to wizard mode. The cloud queues it when an admin or the ops console
revokes the bridge (reason `OPERATOR_REQUEST`) and when an admin wipes it
without revoking («Borrar»). `payload` carries no data the bridge needs;
receivers MUST ignore its members. `WIPE` is idempotent and is not
acknowledged: the bridge restarts instead.

Every wipe path, this command included, runs one decommission routine
([bridge-self-revoke.md §5](bridge-self-revoke.md#5-edge-edged-behaviour)):

1. stop the guest-pass sync and the pass-use outbox, and purge the local
   cache (credentials, access points, guest passes, pass uses, sync state;
   §7.4) — the data that opens gates goes first;
2. **self-revoke**: `POST /v1/edge/self/revoke` with the bearer token and an
   Ed25519 signature over `colmena-edge-revoke|v1|<bridgeId>|<ts>`, bounded
   to 15 s. `200` means the token is dead in the cloud; a `401` means so
   only after the bridge confirms it with one `POST /v1/edge/heartbeat` on
   the same token that also answers `401` (a cloud without the endpoint
   answers `401` from its JWT chain while the token is alive). Any other
   outcome leaves the old row for an admin to revoke. Skipped when the
   wipe was triggered by the cloud rejecting the token;
3. delete the identity **and the Ed25519 keypair**, then restart into wizard
   mode, which generates a new key.

Before self-revoke, a `WIPE` sent without a revoke left the bridge row
alive with a working token after the bridge forgot it. Now the bridge
retires that row itself; for that reason the cloud keeps the row's public
key until the row is deleted (it no longer releases it when it dispatches a
`WIPE`). Schemas:
[`schemas/edge/self-revoke-request.schema.json`](../schemas/edge/self-revoke-request.schema.json),
[`self-revoke-response.schema.json`](../schemas/edge/self-revoke-response.schema.json),
[`self-revoke-problem.schema.json`](../schemas/edge/self-revoke-problem.schema.json).

### 3.8 `IO_CONFIG_SYNC` (I/O controller v1)

A data-less hint, like `GUEST_PASSES_SYNC`. It means **read your snapshot
again**: the bridge's I/O controller config changed, its plate reads did
(§9.1), its wired readers did ([`wired-readers.md`](wired-readers.md) §1), or
it has a new or a cancelled update order or a list of keys (§10). On receipt
the bridge re-runs its snapshot reconcile and reads the top-level
`ioController` member of the signed `GET /v1/edge/snapshot` (the config object,
or `null` when the bridge has no cloud config; absent on old clouds) and the
`plateReads`, `readers` and `softwareUpdate` members.

```json
{
  "protocolVersion": "0.1.1-alpha",
  "commandId": "ios:<bridgeId>:<revision> | snap:<bridgeId>:<uuid>",
  "commandType": "IO_CONFIG_SYNC",
  "issuedAt": "ISO-8601",
  "expiresAt": "ISO-8601 (optional, ~2 min)",
  "payload": {}
}
```

`ios:…` names a saved revision of the I/O config; `snap:…` is a change with no
revision, never the same twice. The bridge does the same for both and MUST NOT
parse the id.

Validation, persistence and the adapter restart are specified in
[`io-controller-modbus.md` §4](io-controller-modbus.md#4-cloud-io-config).
Schemas: [`schemas/commands/io-config-sync.schema.json`](../schemas/commands/io-config-sync.schema.json),
[`schemas/http/snapshot-io-controller.schema.json`](../schemas/http/snapshot-io-controller.schema.json).

### 3.9 `RELAY_TEST` (I/O controller v1)

A per-relay test click, sent only to bridges that reported `variant:
"modbus-tcp"`, so an installer can click relays before any access point
exists. `expiresAt` is `issuedAt + 10 s` and is enforced; the bridge
deduplicates it by `commandId` like `OPEN_AP`, and never fires a `slot`
above its configured relays or a `pulseMs` outside 50–10000.

```json
"payload": { "slot": 3, "pulseMs": 500 }
```

The bridge pulses `Relay_<slot>` with the module's local pulse (never a
host-timed on/off) and reports the outcome as `ioController.lastRelayTest`
in an immediate `DEVICE_HEALTH` (§2.3); no `ACCESS_RESULT`. On any other
variant it does nothing and reports `errorCode: "UNSUPPORTED_ON_VARIANT"`.
See [`io-controller-modbus.md` §7.4](io-controller-modbus.md#74-per-relay-test-click-post-v1edgebridgesbridgeidio-controllertest-relay).
Schema: [`schemas/commands/relay-test.schema.json`](../schemas/commands/relay-test.schema.json).

## 4. Authentication

Every authenticated request carries:

```
Authorization: Bearer <edge_bridge_token>
X-Colmena-Bridge-Id: <edgeBridgeId>
```

The token is issued during pairing and rotated by the cloud every 90 days
via a `CONFIG_UPDATE` carrying a new token (the edge MUST switch atomically
and use the new one for the next request). The old token remains valid for
24h overlap.

## 5. Error handling

Failures are surfaced via HTTP status codes (edge → cloud) or SSE
`event: error` blocks (cloud → edge). Both sides MUST be prepared for the
other to disappear at any moment — the SSE stream uses 30-second keepalive
pings (`:ping\n\n` comment lines) and the edge reconnects with exponential
backoff (1s, 2s, 4s, …, capped at 60s).

## 6. Conformance

A new implementation claims compliance with this protocol by passing the
test vectors in [`/conformance/test-vectors/`](../conformance/test-vectors/).
Each vector is a `.json` file describing an input message, the expected
state transition, and the expected output message. Vectors are versioned
alongside the protocol — a `0.1.0-alpha` implementation passes the
`v0.1.0-alpha` vectors. The guest-pass vectors (§7) apply to
implementations that claim guest-pass support, the resident vectors (§8) to
those that claim resident credentials; the I/O controller vectors
(`edge-side/io-controller-config/`) apply to bridges that implement the
`modbus-tcp` variant; the plate-read vectors (§9) to bridges that forward
plate reads; `common/software-release-v1.json` to bridges that accept remote
updates (§10).

## 7. Guest passes (0.1.1-alpha)

A guest pass lets an invited guest open an **unattended reader** (a totem
with a code reader) wired to a bridge, with or without internet: at the
entrance to come in and, where the site has one, at the exit to leave. The
cloud owns the passes; the bridge keeps a full copy of the admissible ones,
and of the guests who are inside, and **always decides locally**. Nobody has
to be watching the gate.

```
resident app ──▶ cloud ──── GUEST_PASSES_SYNC (SSE hint) ─────▶ bridge ◀── reader
                 cloud ◀─── GET /v1/edge/guest-passes ────────── bridge
                 cloud ◀─── ACCESS_RESULT (POST /v1/edge/events) bridge ──▶ relay
```

- A guest-pass read never forwards an `ACCESS_REQUEST` to the cloud and never
  waits for it: the decision is local whether or not the cloud is reachable.
  (The reader plugin hands the read to the daemon as a plugin-level
  `AccessRequestEvent`, [plugin-sdk.md §2.1](plugin-sdk.md#21-code-readers-guest-passes);
  that never leaves the bridge.)
- A guest-pass reader works in **one direction**, `ENTRY` or `EXIT`. An
  entry reader decides with §7.5 over `passes`; an exit reader with §7.5.1
  over `exits`. A site with exit totems has one reader per direction; a site
  without them leaves exits to the attended paths. Exit readers are optional
  for a bridge: one without them ignores `exits`.
- Which reader is a guest-pass reader, its direction, and which access point
  it opens, is local bridge configuration (written at installation). It is
  not on the wire.
- Attended paths (a guard scanning or typing a code in caseta) keep using the
  cloud online; they are not part of this protocol.

### 7.1 Data minimization

The bridge receives only what it needs to decide: a guest id, the hash of
the guest's current code, the pass kind and its window, and which of those
guests are inside now. Never names, phone numbers, plates, the inviter, or
the code itself. Neither side logs a
presented code, a QR payload or a guard code: logs and audit trails carry
the `codeHash` only.

### 7.2 Codes and `codeHash`

A pass's current code is one of two formats, told apart by the presence of a
`.`:

| Format | Shape | Example |
|---|---|---|
| **Short** | 16 symbols of Crockford base32 (`0123456789ABCDEFGHJKMNPQRSTVWXYZ`), 80 random bits, no prefix, no separators, no check symbol | `K7Q49MZD3XWPT2HN` |
| **Legacy** | Signed token `base64url(json).base64url(signature)` | `eyJ2IjoxfQ.c2lnbmF0dXJl` |

The first 8 symbols of a short code form the **guard code** (`K7Q4-9MZD`),
printed under the QR for a guard to type. It is accepted **only online, from
an authenticated operator**. A guest-pass reader MUST deny it without a
lookup.

**Computing `codeHash` from a presented string `raw`:**

0. If `raw` contains any character outside ASCII (U+0000–U+007F), the input
   is **malformed**. Every valid code is ASCII; this rule keeps Unicode case
   mapping and Unicode whitespace (e.g. a no-break space, a dotless `ı`) out
   of the hash.
1. Trim ASCII whitespace (space, tab, CR, LF, VT, FF) from both ends. A
   keyboard-wedge reader terminates a read with Enter; that is whitespace.
2. If the result contains `.`, it is **legacy**:
   `codeHash = hex(sha256(utf8(result)))`. No other normalization (base64url
   is case-sensitive).
3. Otherwise normalize: upper-case ASCII letters, remove every `-` and ASCII
   whitespace, read `O` as `0` and `I`/`L` as `1`. If any symbol outside the
   alphabet remains, the input is **malformed**. With 16 symbols it is a
   **short** code: `codeHash = hex(sha256(ascii(canonical)))`. With 8 symbols
   it is a **guard code**. Any other length is **malformed**.
4. `hex` is lowercase, 64 characters. Malformed inputs and guard codes have
   no `codeHash` at a guest-pass reader.

The cloud computes the same hash over the stored current code (canonical for
short codes, raw for legacy), and its own use ledger uses the same value, so
a legacy QR that is still the guest's current QR works offline without the
bridge holding any signing key. Normalization and hashes are pinned by
[`conformance/test-vectors/common/guest-pass-code-hash.json`](../conformance/test-vectors/common/guest-pass-code-hash.json):
a bridge MUST reproduce every case, and the cloud's hash of a stored code
MUST agree with every `SHORT` and `LEGACY` case. The cloud's own online
validator (an operator typing a code) MAY normalize more leniently outside
ASCII; that never affects a hash, because stored codes are ASCII.

### 7.3 `GET /v1/edge/guest-passes`

Bridge-authenticated like every other `/v1/edge/*` call (§4). A separate
endpoint, so bridges without guest-pass support never download passes.

**Request**

```
GET /v1/edge/guest-passes
Authorization: Bearer <edge_bridge_token>
If-None-Match: "<ETag of the list the bridge holds>"     (optional)
Accept-Encoding: gzip                                     (recommended)
```

The request takes no query parameters and no body. The cloud derives the
scope solely from the authenticated bridge and ignores any parameter that
claims a community, sector or access point.

**Responses**

| Status | Meaning | Bridge reaction |
|---|---|---|
| `200` | Body below; headers `ETag` (strong) and `X-Colmena-Generated-At` (equal to `generatedAt`) | Validate and apply (§7.4) |
| `304` | The list is unchanged since that ETag. No body; headers `ETag` and `X-Colmena-Generated-At` | Keep passes; refresh `syncedAt` (§7.4) |
| `401` | Bad or missing bearer (no detail, as on every bridge endpoint) | Keep cache; retry on the next trigger |
| `404` | This cloud has no §7.6 ingest (for example a 0.1.0-alpha cloud). A cloud with the ingest whose list is disabled answers `200` with an empty `passes` array instead | Keep cache; it ages out at `staleAfterSec` |
| other / network error | Transient | Keep cache; retry on the next trigger |

Every response carries `Cache-Control: no-store`.

**200 body** ([`schemas/http/guest-passes-response.schema.json`](../schemas/http/guest-passes-response.schema.json)):

```json
{
  "protocolVersion": "0.1.1-alpha",
  "generatedAt": "2026-12-02T18:00:00.531Z",
  "staleAfterSec": 86400,
  "frequentCooldownSec": 60,
  "clockSkewToleranceSec": 300,
  "passes": [
    {
      "guestId": "uuid",
      "codeHash": "64 lowercase hex",
      "kind": "ONE_TIME | FREQUENT | (later kinds)",
      "validFrom": "ISO-8601 or null",
      "validUntil": "ISO-8601"
    }
  ],
  "exits": [
    {
      "guestId": "uuid",
      "codeHash": "64 lowercase hex"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `generatedAt` | Cloud time of one consistent read of the list. The bridge's freshness anchor. |
| `staleAfterSec` | Maximum age of the cache before the bridge denies every pass. Default 86400 (24 h), tunable per community. |
| `frequentCooldownSec` | Anti-passback window for `FREQUENT` passes. Default 60; `0` disables it. |
| `clockSkewToleranceSec` | How far the bridge clock may read **behind** `syncedAt` before the bridge treats its clock as unset (§7.5 rule 1). Default 300. The cloud MUST send it; a bridge that receives a body without it uses 300. |
| `passes[].guestId` | Echoed back as `ACCESS_RESULT.credentialId`. |
| `passes[].codeHash` | §7.2. Unique within the list. |
| `passes[].kind` | `ONE_TIME`: one local admission per issue cycle. `FREQUENT`: many, with anti-passback. Later versions may add kinds; a bridge skips a pass whose kind it does not know (§7.4). |
| `passes[].validFrom` | Inclusive start of the window; `null` = no lower bound. |
| `passes[].validUntil` | Exclusive end of the window; always later than `generatedAt`. |
| `exits` | Optional (additive). The guests who are inside now and may leave at an exit reader (§7.5.1). Absent or `null` means empty. |
| `exits[].guestId` | Echoed back as `ACCESS_RESULT.credentialId`. |
| `exits[].codeHash` | §7.2, of the guest's current code. Unique within `exits`; the same code MAY also be in `passes`. |

**Cloud rules**

- **Full list, never a delta.** The bridge replaces its cache with exactly
  this list, so a pass that is absent is no longer admissible: cancellation,
  expiry and a spent one-time entry all converge by omission.
- **Never truncated.** At most 50 000 `passes` and 50 000 `exits`; a list the
  cloud cannot serve whole is an error status, never a partial `200`.
- **Scope:** the passes of every sector of the bridge's community, read in
  one consistent (read-only) transaction.
- **Included** (pinned by
  [`conformance/test-vectors/cloud-side/guest-passes-inclusion/`](../conformance/test-vectors/cloud-side/guest-passes-inclusion/cases.json)):
  the guest has a current QR in status `ACTIVE` with `validUntil` later than
  `generatedAt`; a `ONE_TIME` guest is still waiting to enter (not arrived,
  exited, used, cancelled or expired); a `FREQUENT` guest is in any status but
  cancelled, expired or used; the inviter is currently allowed to have guests
  admitted **and** has no entry-time window (the reader does not enforce
  schedules in 0.1.x; those guests are left to the attended, online check).
- **Who is in `exits`** (pinned by
  [`conformance/test-vectors/cloud-side/guest-passes-exits/`](../conformance/test-vectors/cloud-side/guest-passes-exits/cases.json)):
  every guest of the community who is **inside now** and has a current code.
  Nothing else counts: not the window of the pass, nor its kind, nor whether
  the inviter may still have guests admitted, nor a schedule, nor the legacy
  cutoff. Nobody is kept inside by an expired pass. `exits` has no window for
  that reason.
- **`exits` never go in `passes`.** An installed bridge admits at the ENTRY
  whatever `passes` lists, so a spent pass that reappeared there would open
  the entrance again. A guest with a `FREQUENT` pass who is inside is in both
  arrays, each for its own reason.
- **Legacy cutoff.** When the cloud has a cutoff for legacy signed QRs (the
  instant after which it rejects them online), a guest whose current QR is
  legacy is **excluded** once `generatedAt` is at or past the cutoff, and is
  otherwise listed with `validUntil = min(validUntil, cutoff)`. Without a
  configured cutoff legacy passes are listed like short ones. Short codes
  ignore the cutoff. A reader therefore never admits offline a code the
  cloud would reject online.
- **Canonical order and ETag.** `passes` and `exits` are each ordered by
  `codeHash` (ascending, byte order of the lowercase hex). The **ETag** is a
  strong hash of a deterministic serialization of everything in the body
  **except `generatedAt`** (so changes of `exits`, `staleAfterSec`,
  `frequentCooldownSec` and `clockSkewToleranceSec` do produce a `200`): the
  same content MUST give the same ETag whatever order the lists were read in,
  otherwise a `304` is never produced. An unchanged list answers `304` to a
  matching `If-None-Match`. Pinned by
  [`conformance/test-vectors/cloud-side/guest-passes-etag/`](../conformance/test-vectors/cloud-side/guest-passes-etag/cases.json).
- **ETag and content coding.** The `ETag` MAY vary with the response's
  `Content-Encoding` (RFC 9110 §8.8.3), for example when a proxy or the
  server adds a suffix to a gzip-coded representation. The bridge treats the
  `ETag` as opaque: it stores the value exactly as received and echoes it
  unchanged in `If-None-Match`. The cloud MUST answer `304` to any tag it
  issued for the same list content, in either coding (identity or gzip).
- **List disabled.** A cloud that implements the §7.6 ingest but has the
  list turned off for this bridge's community answers `200` with empty
  `passes` and `exits`, never `404`: the bridge applies it, so its readers fail
  closed within one pull instead of waiting for `staleAfterSec`. Pinned by
  the `list-disabled-empty-200` case of
  [`conformance/test-vectors/edge-side/guest-passes-pull/`](../conformance/test-vectors/edge-side/guest-passes-pull/cases.json).
- **Precondition for serving.** A cloud MUST NOT answer `200` or `304` on
  this endpoint unless it ingests local decisions as §7.6 requires
  (synchronously, `2xx` only after applying). Without that, the bridge's
  pruning (§7.4) re-enables spent `ONE_TIME` passes. Such a cloud answers
  `404`; `404` is reserved for clouds without the ingest.

### 7.4 Bridge cache and sync

**When to pull**

- On every (re)connect to the cloud, next to the configuration snapshot.
- On every `GUEST_PASSES_SYNC` hint.
- Every **60 seconds** while connected. This periodic pull is what makes a
  lost hint harmless.

Pulls are **single-flight**: at most one in flight and one pending. Triggers
are debounced: a pull starts **at least 2 seconds** after the trigger that
scheduled it (and SHOULD start within 5 seconds, unless a pull is in flight). The 2-second floor is what the cloud's
hint coalescing relies on (§3.6).

**Applying a `200`**

1. Validate the whole body. A missing required member, a malformed
   `codeHash`, or a `codeHash` listed twice in `passes`, or twice in `exits`,
   rejects the response; the cache is never partially applied. Validation
   MUST NOT reject a pass because of its `kind` value (any non-empty string is
   well-formed) or because of members it does not know.
2. Discard the response if `generatedAt` is not later than the stored
   `syncedAt`.
3. Skip passes whose `kind` the bridge does not know (never admit them);
   ignore unknown members.
4. In **one durable transaction**: replace the passes and the exits (a body
   without `exits` leaves none), store `syncedAt = generatedAt`,
   `staleAfterSec`, `frequentCooldownSec`, `clockSkewToleranceSec` (300 when
   absent) and the `ETag`, and prune pass uses (below).

A bridge that starts to use `exits` holds an `ETag` it stored before, for a
body whose `exits` it threw away. It MUST NOT send that tag: the `304` would
leave it without exits until the list changes. It makes its first pull after
the upgrade without `If-None-Match`.

**Applying a `304`**: keep the passes and the exits, and set `syncedAt` to the
`X-Colmena-Generated-At` header if it parses and is later than the stored
value; otherwise leave `syncedAt` as is. Then prune pass uses: a `304`, with
or without the header, is a successful pull.

A pull is **successful** when it ends in an applied `200` or in a `304`. A
discarded or rejected `200` and every error status are not: they change
nothing, pass uses included.

**Pass uses.** Every local admission is recorded as a pass use (`useId`,
`codeHash`, `guestId`, `direction`, `kind`, `accessPointId`, `occurredAt`,
`relayFired`, `openedAt`, `uploadedAt`) **durably, before the relay fires**,
with `relayFired` and `openedAt` null until the local open returns. A use
with no recorded `direction` is an `ENTRY` one. A bridge holds at most one
`ENTRY` use per `ONE_TIME` `codeHash` (the check-and-insert of §7.5
guarantees it; an implementation SHOULD back it with a unique index).
`uploadedAt` is set when the cloud acknowledges (2xx) the use's
`ACCESS_RESULT`. After a successful pull that **started at**
`pullStartedAt`, the bridge deletes the `ENTRY` uses with `uploadedAt <
pullStartedAt` that are either `ONE_TIME`, or `FREQUENT` with `occurredAt <=
now - frequentCooldownSec` (they no longer block anything). Everything else
stays.

A grant at an exit reader is recorded the same way with `direction: "EXIT"`
and no `kind` (`exits` does not carry one, and an exit spends nothing). After
the same pull, and once the `ENTRY` uses have been pruned, the bridge deletes
an `EXIT` use when all three hold:

- `uploadedAt < pullStartedAt`;
- `occurredAt <= now - max(frequentCooldownSec, 30 s)`, so rule 2 of §7.5.1
  still finds it;
- no `ENTRY` use of the same `codeHash` recorded before it, with `relayFired`
  not `false`, is still held. Without the exit after it, that entry would
  read as "still inside" (rule 3 of §7.5.1).

The bridge also stores `lastPullStartedAt`, the `pullStartedAt` of its last
successful pull, which rule 5 of §7.5.1 compares with `uploadedAt`.

This is safe only because the cloud applies an acknowledged admission
**before** it answers 2xx (§7.6), and only serves this endpoint if it does
(§7.3): a list read after that acknowledgement already reflects the
admission. A `ONE_TIME` admission with `relayFired: true` removes the pass
from the list, so the list changed and the pull that prunes it is a `200`
that no longer lists it. A `304` can only prune `FREQUENT` uses, `ONE_TIME`
uses with `relayFired: false` (audit only; the pass stays listed and the
guest may try again), and `ONE_TIME` uses whose pass was already absent from
the list. When the cloud renews a `ONE_TIME` pass, it reappears in the list
and its old use has been pruned, so the guest can enter again.

**Pass uses are the outbox of grant events.** The `ACCESS_RESULT` of a
grant MUST reach the cloud even if the daemon stops between the relay and
the event, or the event buffer overflows:

- The bridge SHOULD record the relay outcome on the use and enqueue the
  event in one transaction.
- On start, and periodically (at least every 5 minutes), the bridge
  re-emits an `ACCESS_RESULT` for every use with `uploadedAt` null that has
  no event in the buffer. The event is rebuilt from the use, with `eventId =
  useId`, so a duplicate is a no-op at the cloud (§1.2). When the use has no
  relay outcome (the daemon stopped before the open returned), the event
  reports `relayFired: true` and `openedAt: null`: the bridge cannot prove
  the gate stayed shut, so the pass is treated as spent (fail closed for
  single use). The periodic sweep skips a use whose local open is still in
  flight in this process; only the start-up sweep may find an outcome
  missing for good.
- Granted `GUEST_QR` / `EDGE_LOCAL` events MUST NOT be dropped by buffer
  backpressure (offline-semantics.md §4); the bridge drops other events
  first, and if only such events remain the buffer grows past its limit.
- A bridge with an exit reader sends the grants of one `codeHash` in the order
  it recorded them: it does not send one while an earlier one is not
  acknowledged. The cloud places each report after the ones it has, so an
  exit that overtook its entry could leave a guest who is gone listed as
  inside.

Pinned by
[`conformance/test-vectors/edge-side/guest-pass-outbox/`](../conformance/test-vectors/edge-side/guest-pass-outbox/cases.json).

**Wipe.** Decommissioning (`WIPE`, and every other wipe path, §3.7) deletes
the passes, the exits, the pass uses and the sync state.

Apply rules are pinned by
[`conformance/test-vectors/edge-side/guest-passes-pull/`](../conformance/test-vectors/edge-side/guest-passes-pull/cases.json).

### 7.5 Local decision

When a code is presented at a guest-pass reader at time `now`, the bridge
computes the `codeHash` (§7.2), looks the pass up, and decides with the
first matching rule:

| # | Condition | Decision | `reason` |
|---|---|---|---|
| 1 | Never synced, or `now - syncedAt > staleAfterSec`, or `now < syncedAt - clockSkewToleranceSec` | DENY | `CACHE_STALE` |
| 2 | No `codeHash` (malformed or guard code), or no cached pass with it | DENY | `UNKNOWN_CREDENTIAL` |
| 3 | `validFrom` is set and `now < validFrom` | DENY | `NOT_YET_VALID` |
| 4 | `now >= validUntil` | DENY | `EXPIRED` |
| 5 | `ONE_TIME` and a pass use with this `codeHash` exists | DENY | `ALREADY_USED` |
| 6 | `FREQUENT` and a pass use with this `codeHash` has `occurredAt > now - frequentCooldownSec` | DENY | `ANTI_PASSBACK` |
| 7 | otherwise | GRANT | `OK` |

- Rule 1 is the **freshness bound**: an unattended reader cannot learn about
  a cancellation while offline, so after `staleAfterSec` it fails closed.
  `syncedAt` is cloud time and is refreshed by every successful pull, so a
  bridge clock a little behind the cloud's must not deny: only a clock more
  than `clockSkewToleranceSec` behind (never set on a board without an RTC,
  or moved back) does. Implementations SHOULD keep the bridge clock within a
  few seconds of the cloud (NTP) and MAY log the offset they observe against
  `X-Colmena-Generated-At`.
- A `ONE_TIME` replay is denied: there is no "open anyway" at an unattended
  reader. A guard in caseta can still admit the guest online.
- On GRANT the bridge inserts the pass use and the decision in **one durable
  transaction** (the `ONE_TIME` check and insert are atomic: concurrent
  presentations of the same code yield exactly one GRANT), then dispatches a
  local `OPEN_AP` to the reader's access point with `commandId =
  "local-<useId>"` and `expiresAt = now + 10 s`.
- The reader gives the presenter no detail on a denial (no oracle).

**Events**

- A presentation whose `codeHash` matches a cached pass emits exactly **one**
  `ACCESS_RESULT`: `method: "GUEST_QR"`, `decisionSource: "EDGE_LOCAL"`,
  `credentialId: guestId`, `codeHash`, `direction: "ENTRY"`, `granted` and
  `reason` from the table, `occurredAt` = decision time. (An exit reader
  sends `direction: "EXIT"`; §7.5.1 says what it matches.)
- On GRANT, `eventId` is the `useId` (UUIDv4); the event is sent once the
  local open returned, with `relayFired`/`openedAt` describing the real
  actuation. If the open failed or timed out, the event still says `granted:
  true` but carries `relayFired: false`, `openedAt: null` and `reason:
  "PLUGIN_ERROR"`; the use stays recorded (it blocks a replay until a pull
  prunes it, §7.4) and the cloud treats the event as audit only (§7.6). On
  DENY, `eventId` is a fresh UUIDv4 and `relayFired` is false.
- A presentation that matches **no** cached pass emits **no** event; it only
  increments `unknownCodeCount` (§2.3). Guessing codes does not flood the
  audit trail or the buffer.
- Events go through the normal buffer: when the cloud is unreachable they
  are stored and replayed (offline-semantics.md §4). Grant events are also
  covered by the pass-use outbox (§7.4).

Decisions are pinned by
[`conformance/test-vectors/edge-side/guest-pass-evaluator/`](../conformance/test-vectors/edge-side/guest-pass-evaluator/cases.json).

#### 7.5.1 Decision at an exit reader

An exit reader does not ask whether the guest may enter. It asks whether
whoever holds this code is inside, so that a code cannot open the gate for
someone the site never let in. The window of the pass, its kind and the
inviter do not matter: nobody is kept inside by an expired pass.

At time `now`, over the pass uses of this `codeHash`:

- **U** is the latest `EXIT` use whose `relayFired` is not `false`. An exit
  whose open failed is not a **U**: the gate never moved, so it blocks
  nothing and the guest may try again at once.
- **E** is the latest `ENTRY` use whose `relayFired` is not `false`.
- "Latest" and "later" follow the order in which the bridge **recorded** the
  uses, not their `occurredAt`: a clock that moves back must not make an
  entry look older than the exit before it.

The first matching rule decides:

| # | Condition | Decision | `reason` |
|---|---|---|---|
| 1 | No `codeHash` (malformed or guard code) | DENY | `UNKNOWN_CREDENTIAL` |
| 2 | U exists, no E is later than U, and `0 <= now - U.occurredAt < 30 s` | GRANT | `OK` |
| 3 | E exists, and it is later than U or there is no U | GRANT | `OK` |
| 4 | The cache is not fresh (rule 1 of §7.5) | DENY | `CACHE_STALE` |
| 5 | U exists, and `U.uploadedAt` is null or not earlier than `lastPullStartedAt` | DENY | `ALREADY_USED` |
| 6 | `codeHash` is in `exits` | GRANT | `OK` |
| 7 | otherwise | DENY | `NOT_INSIDE` if `codeHash` matches a cached pass, else `UNKNOWN_CREDENTIAL` |

- Rule 2 lets the guest try again when the gate closed before the car moved,
  with the same grace a guard's repeated scan has online; the cloud answers
  the second event as a duplicate exit (§7.6). A code held in front of the
  scanner is one read
  ([plugin-sdk.md §2.1](plugin-sdk.md#21-code-readers-guest-passes)).
- Rule 3 needs no list: this bridge let them in, so they can leave with no
  internet and with a stale cache. Once a successful pull reflects the entry,
  `exits` carries it and the entry use may be pruned (§7.4).
- Rule 5 covers the time between an exit and the first list that knows about
  it. `U.uploadedAt < lastPullStartedAt` means that the cloud had applied the
  exit before it read the list, so from then on `exits` is right about this
  guest, also when they came back in through a guard. Both times are readings
  of the bridge's own clock, never compared with the cloud's.
- An exit never spends the pass and never blocks an entry: rules 5 and 6 of
  §7.5 look at `ENTRY` uses only. An entry never blocks an exit.

On GRANT the bridge does what §7.5 says for an entry: the use (`direction:
"EXIT"`) and the decision in one durable transaction, then the local
`OPEN_AP`, one `ACCESS_RESULT` with `eventId = useId` and `direction:
"EXIT"`, `PLUGIN_ERROR` when the open failed, the outbox and the wipe of
§7.4, and no detail for the presenter.

Every GRANT, and every denial with `ALREADY_USED` or `NOT_INSIDE`, emits
exactly one event. `CACHE_STALE` emits one when the `codeHash` matches a cached pass, an entry of `exits`, or when U or E exists.
`credentialId` is the `guestId` found in any of them. Every other
presentation (`UNKNOWN_CREDENTIAL`, and `CACHE_STALE` for a code the bridge
knows nothing of) emits no event and increments `unknownCodeCount`.

Decisions are pinned by
[`conformance/test-vectors/edge-side/guest-pass-exit-evaluator/`](../conformance/test-vectors/edge-side/guest-pass-exit-evaluator/cases.json).

### 7.6 Cloud ingest of local decisions

On `POST /v1/edge/events`, for an `ACCESS_RESULT` with `method: "GUEST_QR"`
and `decisionSource: "EDGE_LOCAL"`, the cloud MUST:

1. **Deduplicate by `eventId`.** A repeated `eventId` is a silent no-op. The
   dedupe record is written in the same transaction as the effects of rule 2,
   so an event whose processing failed is not remembered as seen.
2. **Apply synchronously**, in the same transaction that answers 2xx: once
   the bridge sees the 2xx, any later `GET /v1/edge/guest-passes` reflects
   the admission. Asynchronous application breaks the pruning rule of §7.4
   and lets a `ONE_TIME` pass in twice.
3. **Check scope.** The guest must belong to the bridge's community;
   otherwise the event is audited and has no effect.
4. For `direction: "ENTRY"` (or none), record the guest's entry and the code
   use only when `granted` and `relayFired` are both true, and only while the
   guest can still enter:
   - **Already inside** (it entered through another reader or caseta): audit a
     **duplicate use** instead of rejecting. The entry already happened, and
     the earliest `occurredAt` wins.
   - **Cancelled** (the cancellation did not reach the bridge, e.g. it was
     offline): record the physical entry as an access event flagged
     **admitted after revocation**, do **not** change the guest's status (the
     pass is not revived and is not listed again), and notify the inviter
     and the community's administrators. This notification is a security
     alert: it is sent even when `occurredAt` is more than 1 hour old
     (offline-semantics.md §7).
   - **Expired** (the cloud closed the guest after the bridge's local window
     check passed, e.g. clock difference or a late replay): record the
     physical entry flagged **admitted after expiry**, without changing the
     guest's status. Audit only; no notification is required.
   - If `codeHash` is not the hash of the guest's current code (the code
     changed after the bridge's last sync), the cloud SHOULD add a **code not
     current** flag to whatever it records.
   For `direction: "EXIT"`, and on the same two conditions, record that the
   guest left:
   - **Inside:** mark the exit at `occurredAt`. The guest leaves `exits` with
     that same commit, which is what rule 5 of §7.5.1 relies on.
   - **Already out** (they left by another path, or the guest tried again
     under rule 2 of §7.5.1): audit a **duplicate exit**; the first one
     stands.
   - **Not recorded inside** (the entry has not been reported yet, the
     nightly close came first, or the guest was cancelled), or an exit of an
     **earlier visit** reported late: record the physical exit in the history
     without changing the guest's status. When the entry of that visit is
     reported afterwards, the cloud SHOULD close the visit with this exit
     instead of listing the guest in `exits`.
   - Never an entry and never a use of the pass, whatever the guest's status.
5. Treat `granted: false`, and `granted: true` with `relayFired: false`, as
   audit only: no state change. In the second case the pass stays listed (and
   a guest who was leaving stays in `exits`), so the bridge prunes its use and
   the guest can try again.
6. **Never** send an `OPEN_AP` for it: the relay already fired.
7. Treat the relay plugin's acknowledgement of a bridge-local open
   (`eventId = "local-<useId>-ack"`) as relay telemetry, never as a guard
   override.
8. Answer `202` **only after** the transaction of rules 1–5 committed, or
   after a definitive decision that the event is a no-op (duplicate
   `eventId`, out of scope, denial, `relayFired: false`). Every definitive
   outcome gets `202` so the bridge's buffer does not retry it forever.
   A **transient failure** (lock timeout, database unavailable, any error
   before commit) MUST be answered `5xx`, so the bridge keeps the event and
   its pass use unacknowledged and retries. When one request carries several
   events, `202` means every one of them reached a definitive outcome;
   otherwise the request is answered `5xx` and the bridge retries all of them
   (the ones already applied are deduplicated).

Any change this makes enqueues `GUEST_PASSES_SYNC` for the community's other
bridges (§3.6), so they stop admitting a spent `ONE_TIME` pass within
seconds. Pinned by
[`conformance/test-vectors/cloud-side/guest-qr-access-result-ingest/`](../conformance/test-vectors/cloud-side/guest-qr-access-result-ingest/cases.json).

### 7.7 Compatibility

- Everything in this section is additive. A 0.1.0-alpha bridge ignores
  `GUEST_PASSES_SYNC`, never calls the endpoint, and never sends the new
  fields; a 0.1.0-alpha cloud answers the endpoint `404`, which leaves a
  newer bridge with no passes (every code is denied).
- **Serving passes implies synchronous ingest.** A cloud MUST NOT answer
  `200` or `304` on `GET /v1/edge/guest-passes` before it implements §7.6
  (synchronous apply, `5xx` on transient failure). A cloud that serves the
  list but acknowledges local grants without applying them re-enables every
  spent `ONE_TIME` pass at the next pull. Deploy the ingest first, then turn
  on the list.
- Support is detected by behavior, not by version: the hint is ignored when
  unknown and the endpoint answers `404` when the cloud has no §7.6 ingest.
  A cloud with the ingest whose list is disabled answers `200` with an empty
  `passes` array (§7.3), so readers fail closed within one pull. Implementations
  that support guest passes SHOULD advertise `0.1.1-alpha`.
- **Exits are additive.** `exits` is an optional member and a bridge ignores
  members it does not know (§7.4), so an installed bridge applies the same
  `passes` as before. An entry reader never reads `exits`. The reason
  `NOT_INSIDE` and `direction: "EXIT"` are sent only by a bridge with an exit
  reader.
- **Exit readers need a cloud that serves `exits`** and that ingests
  `direction: "EXIT"` (§7.6); deploy it before turning one on. With an older
  cloud such a reader fails closed, not open: it lets out only the guests
  whose entry use this bridge still holds (rule 3 of §7.5.1). As soon as a
  pull prunes that use, a `ONE_TIME` guest reads as `UNKNOWN_CREDENTIAL` and a
  `FREQUENT` one as `NOT_INSIDE`, and a guard has to open. The same holds for
  a guest admitted in caseta, whose entry this bridge never saw.
- A legacy signed QR keeps working at a reader while it is still the
  guest's current QR (§7.2) and the cloud's legacy cutoff has not passed
  (§7.3); the list caps its `validUntil` at the cutoff. Once the guest's pass
  moves to a short code, the old long QR matches no cached pass and is
  denied at the reader.

## 8. Resident credentials (0.1.1-alpha)

A resident opens a **pedestrian door** by showing a QR that their phone makes
and signs. It works without internet on both sides. The phone holds a P-256
private key that cannot leave it; the cloud gives each bridge the public keys
of the people who may enter now, and the bridge **always decides locally**.

```
phone ──── public key ────▶ cloud ◀─── GET /v1/edge/resident-credentials ─ bridge
phone ──── QR (signed "key id + time") ────────────────▶ reader ─────────▶ bridge ──▶ relay
                            cloud ◀─── ACCESS_RESULT (POST /v1/edge/events) bridge
```

The same readers read guest passes (§7) and resident codes. Nothing on this
list is a secret: a stolen bridge cannot imitate a resident.

### 8.1 Code format

The QR text has exactly **122 characters**, only `0-9 A-Z`:
`"CR1" + BASE32(body)`, where `body` has **74 bytes** (119 symbols).

| Offset | Bytes | Field |
|---|---|---|
| 0 | 6 | `keyId`: the first 6 bytes of the SHA-256 of the public key (65 bytes) |
| 6 | 4 | `time`: unsigned big-endian Unix seconds, in **cloud time** |
| 10 | 64 | signature `r \|\| s`, 32 bytes each, big-endian, zero padded |

- **BASE32**: Crockford alphabet `0123456789ABCDEFGHJKMNPQRSTVWXYZ`, most
  significant bit first, 592 bits and 3 zero bits. No separators and no
  checksum. A decoder MUST reject non-zero padding bits and any other symbol;
  unlike a guest short code (§7.2), `O` is not read as `0` nor `I` as `1`.
- **Signature**: ECDSA P-256 with SHA-256 over 26 bytes: ASCII
  `colmena-door-v1`, one `0x0A`, and bytes 0 to 9 of the body.
- **Public key on the wire**: 65 bytes `04 || X || Y`, base64url without
  padding, 87 characters, canonical (encoding it again gives the same string).
- `CR1` is the version. A later format gets a new prefix.

A bridge trims ASCII whitespace from both ends and upper-cases the read. With
122 characters and the prefix `CR1` it is a **resident read**. Everything
else goes, unchanged, to the guest-pass parser (§7.2). This check runs first.
A bridge without this section finds a resident code malformed and denies it.

Pinned by
[`conformance/test-vectors/common/resident-door-code.json`](../conformance/test-vectors/common/resident-door-code.json).

### 8.2 `GET /v1/edge/resident-credentials`

Same mechanics as `GET /v1/edge/guest-passes` (§7.3): bridge-authenticated
and signed, no parameters, strong `ETag` with `If-None-Match` and `304` (any
tag the cloud issued for the same content, in either content coding),
`X-Colmena-Generated-At` equal to `generatedAt`, `Cache-Control: no-store`.
Above 50 000 credentials the answer is `503` with `Retry-After`, never a
partial `200`.

**200 body** ([`schemas/http/resident-credentials-response.schema.json`](../schemas/http/resident-credentials-response.schema.json)):

```json
{
  "protocolVersion": "0.1.1-alpha",
  "generatedAt": "2026-12-17T00:00:00.000Z",
  "staleAfterSec": 86400,
  "clockSkewToleranceSec": 300,
  "codeMaxAgeSec": 20,
  "codeMaxFutureSec": 10,
  "reopenAfterSec": 15,
  "doors": ["<accessPointId>"],
  "credentials": [
    {"credentialId": "<uuid>", "kind": "PHONE_KEY", "keyId": "b18b86ce1389", "publicKey": "<87 characters>"}
  ]
}
```

All members are required.

| Field | Meaning |
|---|---|
| `staleAfterSec` | Maximum age of the list before every resident code is denied. 60 to 604800. |
| `clockSkewToleranceSec` | How far the system clock may read behind `syncedAt` before the list counts as stale. 0 to 3600. It is never applied to the time of a code. |
| `codeMaxAgeSec` | Oldest code accepted. 5 to 120. |
| `codeMaxFutureSec` | How far ahead a code may be. 0 to 60. |
| `reopenAfterSec` | Least difference between the times of two codes of one key at one door. 0 to 300. |
| `doors` | Access points of **this** bridge that a resident code opens, ascending. A code is denied at any other reader, so a reader at a vehicle gate never opens with it. |
| `credentials[]` | Ascending by `credentialId`. `kind` is an open string: a bridge skips a kind it does not know. `PHONE_KEY` has `keyId` (12 lowercase hex) and `publicKey`. |

**Cloud rules**

- The list is complete, never a delta: a key that is absent no longer opens.
- It carries no names and no user ids.
- With the feature off in the community the answer is `200` with empty `doors`
  and `credentials`, never `404`.
- **An empty list is sent only when "off" was really read.** When the cloud
  cannot read whether the feature is on, it MUST answer `5xx`; an empty list
  would erase every key of the bridge.
- `ETag`: a strong hash of everything in the body except `generatedAt`.
- A cloud MUST NOT serve this list before it implements §8.5.

**Bridge rules.** Pull on every connect, on every `GUEST_PASSES_SYNC` hint
(§3.6, same debounce) and every 60 seconds; single flight. Discard a response
whose `generatedAt` is not later than the stored `syncedAt`. Replace the whole
list in one durable transaction. A `304` refreshes `syncedAt`; a `404` or any
failure keeps the list. An invalid or duplicated **credential** is skipped and
counted, it does not reject the list; a missing member or a parameter out of
bounds does reject it. Wiping (§3.7) deletes the list, the uses and the sync
state.

### 8.3 Clock

The time of a code is in cloud time, so the bridge judges it against
`doorNow`, its estimate of the cloud clock. On each successful pull (`200`, or
`304` with `X-Colmena-Generated-At`) it keeps in memory `generatedAt` and the
midpoint of the request on its monotonic clock, unless the round trip took
more than 4 seconds. `doorNow` is `generatedAt` plus the monotonic time since
that midpoint; before the first pull of the process, the system clock.
`age = doorNow - time`, in whole seconds.

### 8.4 Local decision

First match wins. From row 2 on, the check and the insert of the use are one
durable transaction.

| # | Condition | Result |
|---|---|---|
| 1 | The hardware is frozen (the bridge is restarting onto a new I/O controller configuration), or the access point of the reader is unknown or not wired | DENY `PLUGIN_ERROR`, nothing consumed |
| 2 | The list is not fresh: never synced, older than `staleAfterSec`, or the system clock more than `clockSkewToleranceSec` behind `syncedAt` | DENY `CACHE_STALE` |
| 3 | Undecodable, or `keyId` not listed | DENY `UNKNOWN_CREDENTIAL` |
| 4 | The signature does not verify | DENY `SIGNATURE_INVALID` |
| 5 | The access point is not in `doors` | DENY `WRONG_AP_SCOPE` |
| 6 | `age > codeMaxAgeSec` | DENY `EXPIRED` |
| 7 | `age < -codeMaxFutureSec` | DENY `NOT_YET_VALID` |
| 8 | A use of this `keyId` at **any** door of the bridge has a code time equal to or later than `time` | DENY `ALREADY_USED` |
| 9 | The newest use of this `keyId` at **this** door has a code time less than `reopenAfterSec` before `time` | DENY `ANTI_PASSBACK` |
| 10 | Otherwise | GRANT |

- Rows 8 and 9 compare only the times inside the codes, never a clock, so
  correcting the clock of the bridge cannot lock anybody out. Row 9 exists
  because the QR changes while it is held at the glass.
- A grant follows §7.4 and §7.5: the use is durable before the relay fires,
  the local `OPEN_AP` is `local-<useId>` and expires after 10 s, and the use is
  the outbox of the event until the cloud acknowledges it.
- **A denial sends no event.** Rows 2, 3 and 4 increment `unknownCodeCount`
  (§2.3). A bridge never logs the code, the signature or the public key.

The event of a grant:

```json
"payload": {
  "accessPointId": "uuid",
  "credentialId": "credentialId of the matched key",
  "method": "RESIDENT_QR",
  "granted": true,
  "decisionSource": "EDGE_LOCAL",
  "reason": "OK",
  "relayFired": true,
  "openedAt": "ISO-8601",
  "direction": "ENTRY"
}
```

`eventId` is the `useId`. There is no `codeHash`. When the open failed the
event still says `granted: true`, with `relayFired: false`, `openedAt: null`
and `reason: "PLUGIN_ERROR"`. The direction of the reader (§7) changes nothing
here: a resident code at an exit reader opens only when that access point is
one of the credential's `doors`, and is reported as above. Pinned by
[`conformance/test-vectors/edge-side/resident-code-evaluator/`](../conformance/test-vectors/edge-side/resident-code-evaluator/cases.json).

### 8.5 Cloud ingest

For an `ACCESS_RESULT` with `method: "RESIDENT_QR"` and `decisionSource:
"EDGE_LOCAL"` the transaction, deduplication and `202`/`5xx` rules of §7.6
apply. Besides:

- The owner of the key is found **whatever its state**: a key replaced, or a
  session ended, before the event arrived still has an owner.
- An unknown credential, a person who never had a home in the community of the
  bridge, and `relayFired: false` are definitive: `202` and no entry.
- When the person no longer had access at the time the event arrived, the
  entry is recorded all the same and marked for support. The door did open.
- The entry is dated `min(occurredAt, cloud clock)`.
- It never sends an `OPEN_AP`.

Pinned by
[`conformance/test-vectors/cloud-side/resident-qr-ingest/`](../conformance/test-vectors/cloud-side/resident-qr-ingest/cases.json).

### 8.6 Vehicle tags (additive)

A bridge with a tag reader also gets `tagKey`, `lanes` and credentials of kind
`VEHICLE_TAG` in this list. A tag opens only `lanes`, a resident code only
`doors`. Format, decision and ingest: [`wired-readers.md`](wired-readers.md) §2
and §3. An `ACCESS_RESULT` with `method: "RFID_CARD"` and `decisionSource:
"EDGE_LOCAL"` follows §8.5, with the tag's car in the place of the key's person.

### 8.7 Compatibility

Additive. An older bridge never asks for the list and denies resident codes as
malformed. An older cloud answers the endpoint `404`: a newer bridge is never
synced and denies every resident code, so no entry can be lost. Guest passes
do not change.

## 9. Plate reads (additive)

A plate reader on site reads the plate of each car that stops at a lane and
keeps the result in its own durable store. The bridge forwards it as text. **The
cloud decides**; when it opens, it sends an ordinary `OPEN_AP` that the bridge
fires only after checking the lane itself.

```
reader ◀── polled by ── bridge ──── PLATE_READ (POST /v1/edge/events) ────▶ cloud
                        bridge ◀─── OPEN_AP + notIfOpenedSince ──────────── cloud
                        bridge ──── ACCESS_RESULT (<commandId>-ack) ──────▶ cloud
```

- **A gate never opens on a doubt.** Every rule that cannot be proven refuses.
- **Off by default.** With no reader linked, or without `plateReads` in the
  snapshot, the bridge sends nothing and behaves as before.
- How the bridge and the reader find, authenticate and poll each other is
  local to the site and **not part of this protocol**. The reference
  implementation describes its own in `docs/plate-reads.md` of `colmena-edge`.

### 9.1 The switch: `plateReads` in the snapshot

`GET /v1/edge/snapshot` gains a top-level member
([`schemas/http/snapshot-plate-reads.schema.json`](../schemas/http/snapshot-plate-reads.schema.json)):

```json
"plateReads": { "enabled": true, "laneIds": ["entrada-1", "salida-1"] }
```

| Arrives | The bridge understands |
|---|---|
| The object | That value |
| `null`, or an object with a wrong type inside | The switch could not be read: it keeps the value it had and asks again |
| No member | A cloud without plate reads: off |

Until the first object or absence since it started, the bridge neither reads nor
confirms anything at the reader. While off, reads are confirmed to the reader
without being sent. A change of the switch or of a camera queues an
`IO_CONFIG_SYNC` (§3.8). A stale "on" is harmless: the cloud checks its switch on
every read.

### 9.2 Obligations of the bridge

1. **`PLATE_READ` never enters the event buffer** (offline-semantics.md §4). The
   buffer stops at the first event that is not accepted, and a read must not hold
   an entry behind it. The durable store is the reader's: the bridge confirms a
   read there once it is settled (§9.3).
2. **New reads go first.** A backlog never delays a live read.
3. **`live: true` at most once per `eventId`**: on the first attempt to send a
   read just received, with a known age and validity left. Every retry and every
   backlog is `live: false`.
4. **Safety rests on elapsed time.** `ageMs` and `validForMs` are measured with
   monotonic clocks, count the transit from the reader as age, and are computed
   again for each HTTP attempt, a repeat after a signature problem included.
   `occurredAt` is the bridge's system clock at the instant of sending minus
   `ageMs`; never a clock corrected for request signing, because
   `notIfOpenedSince` comes back from it.
5. **Never invent a date.** When the age cannot be measured (the reader's machine
   restarted since), the read is sent only if the reader's own date is between 15
   minutes and 24 hours old: with that `occurredAt`, no `ageMs`, `live: false` and
   `validForMs: 0`. Otherwise it is confirmed without being sent. A backlog dated
   "a minute ago" would look to the cloud like a busy lane.
6. **Only the lanes of `laneIds`.** A read of another lane is confirmed without
   being sent.
7. **Repair or drop, never pass on.** The cloud refuses the whole read if one
   member has a wrong type or is past its limit. A member that a gate depends on
   and had to be repaired turns `gateReady` off. A plate that does not fit is
   omitted, with outcome `UNREADABLE`: it is **never truncated**. Without a valid
   `passageId`, `revision`, `eventId`, `laneId` or `direction` the read is dropped:
   confirmed without being sent, and logged without its content.
8. **`gateReady: false` while the bridge does not trust its clock.** The bridge
   compares its system clock with the `Date` of the cloud's answers. Reads are
   still forwarded, so the guard still learns of them.
9. **`laneGuard: true` only if §9.4 holds** for the relay driver in use.

The mapping is pinned by
[`conformance/test-vectors/edge-side/plate-read-mapping/`](../conformance/test-vectors/edge-side/plate-read-mapping/cases.json).

### 9.3 Answers

With a correct envelope, every definitive outcome is `202`: accepted, repeated,
malformed payload, unknown lane, or plate reads switched off. The bridge must
never be stuck behind one read. The cloud MUST answer `5xx` only for a transient
failure.

| Answer | Settled? |
|---|---|
| 2xx | Yes |
| `403` with `code: TENANT_ARCHIVED` | Yes, logged |
| `401`, any other `403` (request signature included) | **No** |
| `404`, `407`, `408`, `425`, `429` | **No** |
| Any other 4xx | Yes, logged: status and `code`, never the body |
| 3xx, 5xx, network error, timeout | **No** |

A settled read is confirmed to the reader and not sent again. One that is not
settled is retried with growing waits and `live: false`: those answers speak of
the bridge, the route or the moment, not of the read, and confirming it would
discard a good read. So that one read cannot hold the queue for ever, a read more
than 24 hours old, or one that has been failing at the head of the queue for 24
hours, is confirmed without being sent. A `401` here MUST NOT start a decommission.

### 9.4 Lane guard

The cloud learns of a local opening only after the pulse ends and its event
arrives. A plate read one second after a guest showed a QR would earn a second
pulse, which can hit a car. Only the bridge knows, so it has the last word.

An `OPEN_AP` that carries `notIfOpenedSince` (`T`), whatever its value and its
`reason`, is **guarded**. Unguarded orders never look at any of this.

| `notIfOpenedSince` | The order |
|---|---|
| Absent | Unguarded: fires as always |
| Valid instant | Guarded |
| `null`, not a string, or unparseable | Guarded, and always refused. It MUST NOT make the command undecodable: a command dropped in silence tells the cloud nothing |

The check and the pulse happen under **one lock of the relay**, not of the access
point: two access points on one relay share it. If the lock is taken, the relay
is moving: the bridge refuses at once and never waits. Holding it, the bridge
fires only if all of these hold:

| # | Condition | Why |
|---|---|---|
| a | `T` is not in the future, nor more than 180 s ago | Otherwise it is a clock problem |
| b | The relay is proven to be at rest | After a start, a crash may have left it closed |
| c | Its last movement ended before `T`. Equal refuses | The rule itself |
| d | The monotonic time since that end is longer than the time since `T` | The same, without trusting the system clock |
| e | The system clock was not stepped by more than 250 ms in the last 180 s | c and d lose their meaning across a step |

- **Every movement of the relay counts**, whoever asked for it: guard, resident,
  guest pass, plate, exit button, `RELAY_TEST`, or the driver returning it to rest.
- A pulse timed by the hardware ends at the return of the call plus the pulse plus
  500 ms, **also when the call failed**: a write whose answer was lost may have
  been applied. For that bound to hold, a write the bridge gave up on MUST die
  with its connection and never be delivered later. A pulse timed by the bridge ends when the resting write returns.
- **Rest is proven** by a successful write of the resting level: at start, on
  every connect of the module, or after a pulse. A failed one takes the proof away
  until a later one succeeds. So a bridge that started after `T` refuses, with no
  special case. A driver that cannot prove rest sends `laneGuard: false`.

**The answer** is the usual `ACCESS_RESULT` with `eventId` `<commandId>-ack`. The
cloud reads `relayFired: false` as "the gate certainly did not move" and leaves the
pass good, so a guarded order says it only when that is certain:

| What happened | Answer |
|---|---|
| Refused by the rule above | `granted: true`, `reason: "PLUGIN_ERROR"`, `relayFired: false`, `relayError: "LANE_JUST_OPENED"` |
| Refused by a fault of the equipment, which is looked at first | The same with its own code, for example `MODULE_DISCONNECTED`, or without `relayError` when it has none |
| Refused by the hardware in a way that proves nothing was applied | `relayFired: false` with its code |
| Fired | `relayFired: true` |
| It may have fired and the bridge cannot tell | **No answer.** The cloud marks the order as unconfirmed, does not spend the pass and does not open by itself again |

As with every command, an expired or repeated order gets no answer either.

Pinned by
[`conformance/test-vectors/edge-side/open-ap-lane-guard/`](../conformance/test-vectors/edge-side/open-ap-lane-guard/cases.json).

### 9.5 Compatibility

Additive. An older bridge ignores `plateReads` and `notIfOpenedSince` and never
sends a `PLATE_READ`, so nothing opens by plate. That is why `laneGuard` travels
in every read: the cloud MUST NOT send an order by itself for a read without it.
An older cloud has no `plateReads` member, which means off. In each environment
deploy the cloud first, then the bridge.

## 10. Software update (additive)

The cloud can order a bridge to replace its own program with a release signed with
the owner's key, which the cloud does not have. The order is the top-level
`softwareUpdate` member of `GET /v1/edge/snapshot`
([`schemas/http/snapshot-software-update.schema.json`](../schemas/http/snapshot-software-update.schema.json)),
hinted by `IO_CONFIG_SYNC` (§3.8); the report is `software` in `DEVICE_HEALTH`
(§2.3). There is no new command, event or endpoint. The normative contract is
[`software-update.md`](software-update.md).

## Open questions for v0.2

- Should `ACCESS_REQUEST` carry rate-limit hints so the cloud can
  back-pressure noisy edges?
- Bulk `CREDENTIAL_UPSERT` (array form) for initial sync, or do we keep
  it one-at-a-time and let the edge handle aggregation?
- Whether `CONFIG_UPDATE` deltas should be patch-style (`JSONPatch`) or
  full-state (current).

Move proposals to the issue tracker with the `rfc:` prefix.
