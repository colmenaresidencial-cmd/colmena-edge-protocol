# Changelog

All notable changes to this protocol are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the protocol adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Pre-1.0 caveat.** Until v1.0.0, the protocol is considered unstable. Every
> `0.x.0` increment may contain breaking changes; patch versions (`0.x.y` →
> `0.x.z`) remain compatible. The reference implementation in
> `colmena-edge` and the cloud will continue to support the previous minor
> for at least one cycle so installers in the field have time to update.

## [Unreleased]

Pairing claim-v1: the bridge pulls its identity over TLS instead of having
it pushed over the LAN. **Security fix with breaking changes** for the bridge
local API and for admin clients of codes minted with `claim-v1`; per the
pre-1.0 rule it ships in the next minor (`0.2.0-alpha`). Bridges and codes
without the `claim-v1` capability keep the old behaviour for now.

Bridge self-revoke v1: a wipe revokes the bridge token in the cloud
(additive endpoint; see `docs/bridge-self-revoke.md`).

Bridge request signing v1: every bearer-authenticated bridge request also
carries an Ed25519 signature by the bridge key, so a leaked token alone can
no longer impersonate a bridge (additive headers and problem codes; see
`docs/bridge-request-signing.md`).

I/O controller v1: a third bridge variant, `modbus-tcp`, lets edged drive a
Modbus TCP I/O module (reference profile `waveshare-eth-relay`) from generic
Linux or a CM4, configured from the admin through the cloud. Additive only:
old bridges drop the new commands and ignore the new snapshot member, old
clouds ignore the new event members (see `docs/io-controller-modbus.md`).

Resident credentials: a resident opens a pedestrian door with a QR signed by
their phone, decided by the bridge without internet (additive; see
`docs/wire-protocol.md` §8).

Plate reads: the bridge forwards what a plate reader on site reads, and checks
the lane itself before it fires an order the cloud sent on its own. Additive and
off by default: old bridges ignore the new members and never send the event, old
clouds never turn it on (see `docs/wire-protocol.md` §9).

Exit readers: a guest leaves with the same QR at a totem at the exit, decided by
the bridge without internet. Additive: installed bridges ignore the new `exits`
member and admit exactly what they admitted before (see
`docs/wire-protocol.md` §7.5.1).

Remote software update v1: the cloud orders a bridge to replace its own program
with a release signed with the owner's key; the bridge tries it and goes back by
itself if it fails. Additive and off by default: old bridges ignore the new
snapshot member and report no `updater`, so the cloud orders them nothing (see
`docs/software-update.md`).

### Added

- `docs/software-update.md`: normative software-update v1 contract. Signed
  envelope over `colmena-edge-release|v1\n` + the exact document bytes; documents
  `edged`, `edge-updater` and `trust` (`schemas/release/*.schema.json`); release
  and recovery keys, rotated as data, one list after another.
  `GET /v1/edge/snapshot` top-level `softwareUpdate` member (`{trust, target}`
  or `null`; absent on old clouds), schema
  `schemas/http/snapshot-software-update.schema.json`, hinted by
  `IO_CONFIG_SYNC` (§3.8). `DEVICE_HEALTH` optional member `software` (§2.3).
  Examples `examples/payloads/release-*.json`, `snapshot-software-update-*.json`
  and `device-health-software-*.json`. Vectors
  `conformance/test-vectors/common/software-release-v1.json`.
- Wired readers v1 (`docs/wired-readers.md`): `readers` in the snapshot,
  `DEVICE_HEALTH.readers`, the command `READER_LISTEN` and the event
  `READER_HEARD`; vehicle tags in `GET /v1/edge/resident-credentials`
  (`tagKey`, `lanes`, kind `VEHICLE_TAG`) decided by the bridge without
  internet; and the barrier guard for every open a wired reader decides.
  Additive: off until a reader is configured. Vectors
  `common/vehicle-tag-mac.json`, `edge-side/reader-decoders/` and
  `edge-side/vehicle-tag-evaluator/`.
- Exit readers for guest passes (`wire-protocol.md` §7.5.1): optional member
  `exits` in the `200` body of `GET /v1/edge/guest-passes` (who is inside now,
  part of the `ETag`), exit decision table, pass uses with a `direction`,
  `direction: "EXIT"` in `ACCESS_RESULT` and its ingest (§7.6), and the reason
  `NOT_INSIDE`. A change of who is inside enqueues `GUEST_PASSES_SYNC` (§3.6).
  Example `examples/payloads/access-result-guest-qr-local-exit.json`. Vectors
  `edge-side/guest-pass-exit-evaluator/` and `cloud-side/guest-passes-exits/`,
  and new cases in `edge-side/guest-passes-pull/`,
  `edge-side/guest-pass-outbox/`, `edge-side/guest-pass-evaluator/`,
  `cloud-side/guest-passes-etag/` and
  `cloud-side/guest-qr-access-result-ingest/`.
- Plate reads (`wire-protocol.md` §9): event `PLATE_READ` (§2.5), sent outside the
  event buffer, schema `schemas/events/plate-read.schema.json`;
  `GET /v1/edge/snapshot` top-level `plateReads` member (`{enabled, laneIds}` or
  `null`; absent on old clouds), schema
  `schemas/http/snapshot-plate-reads.schema.json`. Examples
  `examples/payloads/plate-read-*.json` and `snapshot-plate-reads.json`.
- `OPEN_AP` optional member `notIfOpenedSince`: the bridge fires only if it can
  prove that the relay's last movement ended before that instant (lane guard,
  §9.4), and otherwise answers with the new `relayError` `LANE_JUST_OPENED`.
  Examples `examples/payloads/open-ap-plate-guarded.json` and
  `access-result-lane-just-opened.json`.
- `DEVICE_HEALTH` optional member `plateReader` (`connected`, `lastContactAt`,
  `errorCode`), absent when no reader is linked (§2.3). Example
  `examples/payloads/device-health-plate-reader.json`.
- Conformance `conformance/test-vectors/edge-side/open-ap-lane-guard/` and
  `edge-side/plate-read-mapping/`.
- Resident credentials (`wire-protocol.md` §8): code format `CR1`,
  `GET /v1/edge/resident-credentials`, local decision table, cloud ingest.
  Schema `schemas/http/resident-credentials-response.schema.json`;
  `ACCESS_RESULT.method` gains `RESIDENT_QR`, which with `EDGE_LOCAL` requires
  `credentialId` and `direction`. `GUEST_PASSES_SYNC` now means "pull your
  lists again" (§3.6); `pendingPassUses` and `unknownCodeCount` include
  residents (§2.3). Vectors `common/resident-door-code.json`,
  `edge-side/resident-code-evaluator/` and `cloud-side/resident-qr-ingest/`.
- `docs/io-controller-modbus.md`: normative I/O controller v1 contract
  (variant `modbus-tcp` and its `hardware.env` keys, the verified
  `waveshare-eth-relay` register profile with the mandatory local flash-on
  pulse, cloud I/O config, heartbeat additions, admin/backend API, RBAC,
  NC rejection, presets, rollout order).
- `GET /v1/edge/snapshot`: top-level `ioController` member (config object,
  schema version 1, or `null`; absent on old clouds). Schema
  `schemas/http/snapshot-io-controller.schema.json`; examples
  `examples/payloads/snapshot-io-controller-*.json`.
- Commands `IO_CONFIG_SYNC` (data-less hint, commandId
  `ios:<bridgeId>:<revision>`) and `RELAY_TEST` (`{slot, pulseMs}`, expires
  after 10 s, result via `DEVICE_HEALTH`): `wire-protocol.md` §3.8–§3.9,
  schemas `schemas/commands/io-config-sync.schema.json` and
  `schemas/commands/relay-test.schema.json`, examples
  `examples/payloads/io-config-sync-hint.json` and `relay-test.json`.
- `DEVICE_HEALTH` optional members `variant`, `supportedVariants` and
  `ioController` (`configSource`, `appliedRevision`, `rejectedRevision`,
  `rejectedCode`, and on `modbus-tcp` only `profile`, `relays`, `inputs`, `connected`,
  `lastGoodReadAt`, `firmware`, `lastErrorCode`; `lastRelayTest`).
  Examples `examples/payloads/device-health-io-controller-*.json`.
- `ACCESS_RESULT` optional member `relayError` (only with
  `relayFired: false`): `MODULE_DISCONNECTED`, `MODULE_TIMEOUT`,
  `MODBUS_EXCEPTION_<hh>`, `IFACE_MISSING`, `BIND_FAILED`,
  `CONTROL_MODE_NOT_NORMAL`, `NC_NOT_SUPPORTED`, `SLOT_OUT_OF_RANGE`,
  `PULSE_OUT_OF_RANGE`, `SET_ON_FORBIDDEN`. Example
  `examples/payloads/access-result-relay-error-modbus.json`.
- Conformance `conformance/test-vectors/edge-side/io-controller-config/cases.json`:
  cloud config validation and rejection codes (including `IFACE_UNBOUND`
  for an unbound local module socket), restart decision, pulse rounding and
  the 10000 ms pulse cap (refused, never clamped).
- Safety rules: a pulse above 10000 ms is refused on `modbus-tcp`; a CM4
  running `modbus-tcp` still holds its GPIO relay lines at rest; the module
  socket never falls back to unbound; the periodic rest check and
  `PulseFor` share one per-relay lock; `RELAY_TEST` is deduplicated by
  `commandId`; the backend locks the bridge row across the I/O config save
  and access-point NC/slot checks.
- `docs/bridge-request-signing.md`: normative request-signing v1 contract.
  Headers `X-Colmena-Timestamp`, `X-Colmena-Nonce` (16 random bytes,
  base64url) and `X-Colmena-Signature` over
  `colmena-edge-req|v1|<METHOD>|<requestTarget>|<bridgeId>|<ts>|<nonce>|<bodySha256>`
  on `/v1/edge/commands` (opening request), `/snapshot`, `/guest-passes`,
  `/events`, `/heartbeat` and `/self/revoke`; ±90 s window; nonces burned in
  a shared store; enforced per bridge after its first signed request
  (`request_signing_since`), rows without a key stay token-only. Errors are
  `403` (never `401`, so no signature failure can trigger the bridge's
  self-wipe): `SIGNATURE_REQUIRED`, `INVALID_REQUEST_SIGNATURE`,
  `REQUEST_CLOCK_SKEW` (with `serverTime`), `REPLAYED_NONCE`. Vectors
  `conformance/test-vectors/common/request-signing-v1.json` (including a
  cross-domain claim-v1 signature and query-string cases).
- `docs/pairing-claim-v1.md`: normative claim-v1 contract.
- `POST /v1/edge/claim`: anonymous, Ed25519-signed claim polled by a bridge
  in wizard mode; `202 PENDING` (same body for every not-yet-claimable case)
  or `200 CLAIMED` with the identity; errors `INVALID_CLAIM`,
  `CLAIM_CLOCK_SKEW` (with `serverTime`), `INVALID_CLAIM_SIGNATURE`,
  `ALREADY_CLAIMED`, `429` with `Retry-After` in delta-seconds
  (`schemas/pairing/claim-request.schema.json`,
  `schemas/pairing/claim-response.schema.json`,
  `schemas/pairing/claim-problem.schema.json`, examples in
  `examples/payloads/claim-*.json`).
- `POST /v1/edge/codes`: optional `capabilities` (e.g. `["claim-v1"]`);
  `bridgePublicKey` must be a base64url-without-padding 32-byte key
  (`400 INVALID_PUBLIC_KEY`).
- Strict encoding rules for claim-v1 keys, signatures and `ts`: no padding,
  no standard alphabet, no non-zero trailing bits, `ts` a plain integer
  literal; keys are stored and compared only in canonical form.
- `POST /v1/edge/pair`: `deliveryMode` (`CLAIM` or legacy `ADMIT`),
  `publicKeyFingerprint` in `CLAIM` mode, `409 BRIDGE_KEY_IN_USE`.
- `POST /v1/edge/codes` with `capabilities: ["claim-v1"]` MUST carry `ts`
  and an Ed25519 `signature` over `colmena-edge-codes|v1|<bridgePublicKey>|<ts>`
  (proof of possession, `pairing-claim-v1.md` §3.0): `400 INVALID_CLAIM`,
  `400 CLAIM_CLOCK_SKEW` (with `serverTime`), `401 INVALID_CLAIM_SIGNATURE`.
  Requests without `claim-v1` are unchanged. Domain-separated from the
  `/claim` prefix. Schema `schemas/pairing/codes-request.schema.json`,
  examples `examples/payloads/codes-request-claim-v1.json` and
  `codes-request-legacy.json`, vectors
  `conformance/test-vectors/common/codes-v1-signature.json` (including a
  cross-domain case).
- `409 BRIDGE_PENDING_CLAIM` on rotate-token for a bridge that has not
  claimed yet (§3.5), and a problem-code table (§3.6).
- `publicKeyFingerprint` display format: 4 groups of 4 lowercase hex
  separated by spaces (`5647 5aa7 5463 474c`); the wire value stays 16
  characters unbroken.
- Conformance: Ed25519 claim signature vectors
  (`conformance/test-vectors/common/claim-v1-signature.json`) and shape
  vectors (`conformance/test-vectors/common/claim-v1-shape.json`).
- `docs/bridge-self-revoke.md`: normative self-revoke v1 contract.
- `POST /v1/edge/self/revoke`: bridge-authenticated (bearer token) **and**
  Ed25519-signed over `colmena-edge-revoke|v1|<bridgeId>|<ts>` with the key
  stored on the bridge row; same effect as an admin revoke (row deleted,
  `REVOKED` event, `WIPE` queued), audited as `BRIDGE_SELF_REVOKED`.
  Optional informational `reason` (`LOCAL_FACTORY_RESET`, `CLOUD_WIPE`;
  unknown values accepted). `200 REVOKED`; errors `400 INVALID_SELF_REVOKE`,
  `400 SELF_REVOKE_CLOCK_SKEW` (with `serverTime`),
  `403 INVALID_SELF_REVOKE_SIGNATURE`, `409 BRIDGE_KEY_UNBOUND`; a `401` means
  the token is already dead only after the bridge confirms it with a
  `POST /v1/edge/heartbeat` that also answers `401` (a cloud without the
  endpoint answers `401` from its JWT chain). Idempotent. Schemas
  `schemas/edge/self-revoke-request.schema.json`,
  `schemas/edge/self-revoke-response.schema.json`,
  `schemas/edge/self-revoke-problem.schema.json`; examples
  `examples/payloads/self-revoke-*.json`; vectors
  `conformance/test-vectors/common/revoke-v1-signature.json` (including a
  cross-domain claim-v1 signature and a signature bound to another bridge
  id).
- `wire-protocol.md` §3.7: the `WIPE` command and the decommission routine
  every wipe path runs (purge cache → self-revoke → delete identity and
  keypair → wizard mode); §1 transport table lists `/v1/edge/self/revoke`.

### Changed

- `IO_CONFIG_SYNC` now means "read your snapshot again" (`wire-protocol.md`
  §3.8): `commandId` may also be `snap:<bridgeId>:<uuid>`, for a change with no
  revision. The old schema rejected it. Bridges already re-read the whole
  snapshot on this hint.
- Presets (`io-controller-modbus.md` §10): `MAG_LOCK` default pulse 4000 ms
  and NO (was 3000 ms, NC on the backend); `ELECTRIC_STRIKE` 4000 ms (was
  800 ms). Pre-fill only; stored access points keep their values.
- Encoding rules: canonical spelling is a MUST for senders and receivers;
  `ts` in a signing string is its canonical decimal text (digits only, no
  leading zeros), rebuilt from the parsed integer.
- `claim-problem.schema.json` also covers `POST /v1/edge/codes` errors and
  adds `INVALID_PUBLIC_KEY`.
- `POST /v1/edge/pair` binds the new bridge to the code's public key and, in
  `CLAIM` mode, returns no `token`, `tokenRotateAfter` or `cloudEndpoints`.
- `pairing.md`: flow, pairing-code and security properties rewritten for
  claim-v1; the old statements that the token never leaves the bridge and
  that a leaked code is useless are corrected.
- `wire-protocol.md` §1: transport table lists `/v1/edge/codes` and
  `/v1/edge/claim`, and `/v1/edge/pair` as admin-authenticated.
- `pairing.md`: the Ed25519 keypair survives a factory reset, so re-pairing
  needs the old bridge revoked first (else `409 BRIDGE_KEY_IN_USE`);
  `bridgeLocalIp` is informational.
- `offline-semantics.md` §6: the guard tablet's local fallback is not
  available under claim-v1; it needs a per-tablet credential, never the
  bridge bearer token (follow-up).
- `pairing.md` §4/§6/§7 (self-revoke): the Ed25519 keypair **no longer
  survives a wipe**; every wipe deletes it and the bridge generates a new one
  in wizard mode (supersedes the "keypair survives a factory reset" entry
  above). The physical factory-reset button is documented as not
  implemented. The final `DEVICE_HEALTH` with `reason: FACTORY_RESET` is
  dropped (never implemented; replaced by the self-revoke). Recovery table
  adds the offline-wipe / re-flash case: an admin revokes the old row.
- Cloud `WIPE` dispatch without a revoke no longer releases the bridge
  row's public key, so the bridge can still sign its self-revoke. Firmware
  that keeps its key across a wipe gets `409 BRIDGE_KEY_IN_USE` on re-pair
  until an admin revokes the old row.

### Deprecated

- `deliveryMode: "ADMIT"` (codes minted without `claim-v1`): kept only for
  bench units on old firmware; to be removed in a later release.

### Removed

- Bridge local API: `POST /admit` and the `/admit-token` page (`404`).

### Security

- Fixes cross-tenant adoption of an unpaired bridge through `POST /admit`
  with a token minted in another tenant, and the bearer token crossing the
  LAN in plain HTTP.
- Fixes identity hijack through `POST /v1/edge/codes`: knowing a bridge's
  public key no longer lets anyone mint a claim-v1 code bound to it, pair it
  into their own tenant and have the genuine bridge claim that tenant's
  identity. Documented residual: legacy (unsigned) codes can still squat a
  key and block pairing with `409 BRIDGE_KEY_IN_USE` until `ADMIT` is
  removed.
- Fixes a wiped or factory-reset bridge leaving its bearer token valid in
  the cloud: whoever kept a copy of the token or the disk (resold or stolen
  unit) could keep using it and the stale row stayed in the tenant. Online
  wipes now revoke the token and destroy the key; offline wipes and
  re-flashes remain a documented residual that an admin closes by revoking
  the «Sin conexión» row.

## [0.1.1-alpha] — 2026-12-02

Guest passes decided offline at unattended entry readers. Every change is
additive: 0.1.0-alpha peers keep working and simply do not use the feature.

### Added

- `GUEST_PASSES_SYNC` command: a data-less hint that the bridge's guest-pass
  list changed (`wire-protocol.md` §3.6,
  `schemas/commands/guest-passes-sync.schema.json`).
- `GET /v1/edge/guest-passes`: full-replace list of admissible passes with
  `ETag` / `If-None-Match` (canonical `codeHash` order),
  `X-Colmena-Generated-At`, freshness, clock-skew and anti-passback
  parameters, a legacy-QR cutoff, and no personal data (`wire-protocol.md`
  §7.3, `schemas/http/guest-passes-response.schema.json`). `kind` is an open
  string: bridges skip unknown kinds instead of rejecting the list. The
  `ETag` may vary with `Content-Encoding` (RFC 9110 §8.8.3); bridges echo it
  opaquely and the cloud answers `304` to any tag it issued for the same
  content in either coding. A cloud with the §7.6 ingest whose list is
  disabled answers `200` with an empty `passes` array (readers fail closed
  within one pull); `404` is reserved for clouds without the ingest.
- Guest-pass code formats, normalization (non-ASCII input is malformed) and
  `codeHash` (§7.2); bridge cache, sync triggers, pass-use pruning and pass
  uses as the outbox of grant events (§7.4); local decision table with a
  clock-skew tolerance, and relay-failure reporting (§7.5); cloud ingest
  rules for local decisions: `202` only after commit, `5xx` on transient
  failure, admissions of cancelled or expired guests (§7.6). A cloud serves
  the pass list only if it implements that ingest (§7.3, §7.7).
- Hint coalescing invariant: time buckets of at most 2 s taken after commit,
  matched by a bridge debounce of at least 2 s (§3.6, §7.4).
- `ACCESS_RESULT`: optional `codeHash` and `direction`; reasons
  `NOT_YET_VALID`, `ANTI_PASSBACK` and `CACHE_STALE`; local guest-pass
  decisions must carry `credentialId`, `codeHash` and `direction`.
- `DEVICE_HEALTH`: optional `guestPassesSyncedAt`, `guestPassCount`,
  `pendingPassUses` and `unknownCodeCount`; first schema for the payload
  (`schemas/events/device-health.schema.json`).
- Offline semantics for unattended guest-pass readers: bounded freshness,
  then fail-closed (`offline-semantics.md` §5.1).
- Plugin SDK guidance for code readers (`plugin-sdk.md` §2.1).
- Conformance: table-vector format and guest-pass vectors (code hashing,
  evaluator, pull handling, pass-use outbox and backpressure, cloud
  inclusion, `ETag`, cloud ingest), including an empty `200` for a disabled
  list.
- Glossary: guest pass, guest-pass reader, anti-passback, freshness, pass use.

### Changed

- `ACCESS_RESULT.eventId` is documented as an opaque idempotency key of up to
  128 characters: relay acknowledgements already use `<commandId>-ack`.
- `commandId` is opaque to the bridge and is not always a UUID; unknown
  command types are ignored. `open-ap.schema.json` no longer requires a UUID
  `commandId`.
- Buffer backpressure never drops granted local guest-pass events
  (`offline-semantics.md` §4).

## [0.1.0-alpha] — 2026-05-24

### Added

- Initial scaffolding of the protocol repository.
- High-level architecture and design principles in `README.md`.
- Folder layout: `docs/`, `schemas/`, `examples/`, `conformance/`.
- First-cut spec in `docs/wire-protocol.md` covering the eight core message
  types (four edge → cloud, four cloud → edge).
- Plugin SDK gRPC contract in `schemas/proto/plugin.proto`.
- Offline-semantics contract in `docs/offline-semantics.md`.
- Glossary of terms in `docs/glossary.md`.
- Apache License 2.0.

### Notes

This release is an _alpha_. The wire formats and plugin SDK methods are
likely to change as we exercise them with the reference implementation. Do
not build production hardware against this version — wait for `0.1.0`.

[Unreleased]: https://github.com/colmenaresidencial-cmd/colmena-edge-protocol/compare/v0.1.1-alpha...HEAD
[0.1.1-alpha]: https://github.com/colmenaresidencial-cmd/colmena-edge-protocol/compare/v0.1.0-alpha...v0.1.1-alpha
[0.1.0-alpha]: https://github.com/colmenaresidencial-cmd/colmena-edge-protocol/releases/tag/v0.1.0-alpha
