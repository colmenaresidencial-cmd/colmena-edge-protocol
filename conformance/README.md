# Conformance Test Vectors

A test vector is a JSON file that describes an input message, the expected
state transition (if any), and the expected output message. An
implementation that passes every vector in this folder can claim
**"Colmena Edge Protocol compatible"** for the protocol version recorded
in `VERSION`.

Vectors are deliberately language-agnostic: any implementation in any
language can ingest them as fixtures. The reference implementation in
`colmena-edge` includes a runner that walks these vectors as integration
tests; vendors writing their own bridges should do the same.

## Layout

```
test-vectors/
├── README.md
├── edge-side/
│   ├── access-result-on-known-credential/
│   │   ├── given.json          ← initial state of the bridge
│   │   ├── input-command.json  ← what the cloud sends
│   │   └── expected-events.json ← what the bridge MUST emit (in order)
│   ├── access-result-on-revoked-credential/
│   │   ├── ...
│   └── offline-replay/
│       └── ...
├── plugin-side/
│   ├── shelly-open-ap/
│   ├── wiegand-listener-reads-card/
│   └── ...
└── cloud-side/
    ├── pairing-success/
    ├── pairing-expired-code/
    └── ...
```

Each subfolder is one scenario, named by what it verifies.

## Vector schema

`given.json`:
```json
{
  "protocolVersion": "0.1.0-alpha",
  "bridgeId": "fixture-uuid",
  "policyCache": {
    "credentials": [/* CredentialUpsertPayload[] */],
    "accessPoints": [/* AccessPoint config[] */]
  },
  "buffer": {
    "pendingEvents": []
  },
  "cloudReachable": true
}
```

`input-command.json`: a single command from `/schemas/commands/`.

`expected-events.json`: an ordered array of events from `/schemas/events/`,
optionally with `"matchMode": "structural"` to ignore time-bound fields
(eventIds, occurredAt timestamps).

`expected-side-effects.json` (optional): assertions about state mutations
the test runner inspects after the scenario (e.g. relay fired, credential
cache size changed).

## Table vectors

When many scenarios share one starting state, a folder may hold a single
`given.json` plus a `cases.json` instead of one folder per scenario:

```json
{
  "protocolVersion": "0.1.1-alpha",
  "description": "what the table verifies and how to read it",
  "cases": [
    {
      "name": "kebab-case-id",
      "description": "the property this case locks in",
      "givenOverrides": { "…": "keys of given.json replaced for this case" },
      "…": "inputs (now, presentation, request/response, event…)",
      "expected": { "…": "decision, events, side effects" }
    }
  ]
}
```

Each table's `description` states its exact inputs and expectations. Pure
functions shared by both sides (e.g. code hashing) live in `common/` as a
`cases` table with no `given.json`.

## Guest-pass vectors (0.1.1-alpha)

For implementations that claim guest-pass support
([wire-protocol.md §7](../docs/wire-protocol.md#7-guest-passes-011-alpha)):

| Vector | Side | Locks in |
|---|---|---|
| `test-vectors/common/guest-pass-code-hash.json` | both | Code normalization, format detection and `codeHash` |
| `test-vectors/edge-side/guest-pass-evaluator/` | edge | Local decision order, reasons, events and side effects |
| `test-vectors/edge-side/guest-pass-exit-evaluator/` | edge | Decision at an exit reader (§7.5.1), only for bridges that support one |
| `test-vectors/edge-side/guest-passes-pull/` | edge | Applying `200`/`304`/error responses and pruning pass uses |
| `test-vectors/edge-side/guest-pass-outbox/` | edge | Re-emitting unacknowledged grants from pass uses; backpressure never drops them |
| `test-vectors/cloud-side/guest-passes-inclusion/` | cloud | Which passes `GET /v1/edge/guest-passes` lists, and the `validUntil` it lists |
| `test-vectors/cloud-side/guest-passes-exits/` | cloud | Who `GET /v1/edge/guest-passes` lists in `exits` |
| `test-vectors/cloud-side/guest-passes-etag/` | cloud | Canonical order of both lists and when the `ETag` must (not) change |
| `test-vectors/cloud-side/guest-qr-access-result-ingest/` | cloud | Ingesting local decisions: dedupe, synchronous apply, `202` only after commit, revoked/expired guests, no relay |

The codes in these fixtures are made up for the tests; they are listed in
`fixtureCodes` so a reader can follow which code maps to which hash.

`exits`, exit uses and their pruning are optional for a bridge: one without
exit readers skips the cases that carry `"requires": "exits"`.

## Resident credential vectors (0.1.1-alpha)

For implementations that claim resident credentials
([wire-protocol.md §8](../docs/wire-protocol.md#8-resident-credentials-011-alpha)):

| Vector | Side | Locks in |
|---|---|---|
| `test-vectors/common/resident-door-code.json` | phone, edge | Routing and decoding of a read, the signature, DER to `r\|\|s`, and the time a phone writes into a code |
| `test-vectors/edge-side/resident-code-evaluator/` | edge | Local decision order, reuse and wait by code time, skipped credentials, side effects |
| `test-vectors/cloud-side/resident-qr-ingest/` | cloud | Outcomes of local entries, including those that arrive after the person lost access |

The keys in these fixtures are for tests only.

## Pairing claim-v1 vectors

For every implementation of `POST /v1/edge/claim`
([pairing-claim-v1.md §3.3](../docs/pairing-claim-v1.md#33-post-v1edgeclaim-new-anonymous-on-the-edge-filter-chain-rate-limited))
and of the signed claim-v1 `POST /v1/edge/codes`
([§3.0](../docs/pairing-claim-v1.md#30-addendum-round-2-codes-v1-signature-proof-of-possession)):
bridges sign with them, the cloud verifies with them.

| Vector | Side | Locks in |
|---|---|---|
| `test-vectors/common/claim-v1-signature.json` | both | `signingString`, base64url-without-padding encoding of `publicKey` and `signature`, and Ed25519 verification: a signer MUST reproduce every `valid: true` signature byte for byte (Ed25519 is deterministic); a verifier MUST accept every `valid: true` case and reject every `valid: false` case (tampered `ts`, signature by another key) |
| `test-vectors/common/codes-v1-signature.json` | both | The same checks for the codes-v1 proof of possession (`signingString` = `colmena-edge-codes\|v1\|<bridgePublicKey>\|<ts>`, same seeds and `ts` as the claim vectors), plus `cross-domain-claim-signature`: a valid `/claim` signature presented at `/codes` MUST be rejected |
| `test-vectors/common/revoke-v1-signature.json` | both | Self-revoke v1 ([bridge-self-revoke.md §4.2](../docs/bridge-self-revoke.md#42-signing-string)): `signingString` = `colmena-edge-revoke\|v1\|<bridgeId>\|<ts>`, same seeds and `ts` as the claim vectors; a verifier MUST reject `tampered-ts`, `signed-by-other-key`, `cross-domain-claim-signature` (a valid `/claim` signature) and `other-bridge-id` (a valid signature replayed with another bridge id) |
| `test-vectors/common/claim-v1-shape.json` | cloud | Strict encoding rules of §3 and §3.3 step 1: padded, standard-alphabet or non-canonical `publicKey`/`signature`, wrong decoded lengths and non-integer `ts` → `400 INVALID_CLAIM`; the same key spellings at `POST /v1/edge/codes` → `400 INVALID_PUBLIC_KEY`; a signature over a re-encoded `publicKey` → `401 INVALID_CLAIM_SIGNATURE` |

These files are `vectors` arrays rather than `cases` tables: each entry holds
its own inputs and the boolean `valid`. `privateKeySeedHex` is the 32-byte
RFC 8032 seed of a key made up for the tests; never use it on a real bridge.
In `claim-v1-shape.json` each `body` is the raw request body as a string, so
number spellings such as `1765200000.0` reach the server unchanged; run them
with the server clock at the file's `now`. Malformed spellings are signed over
their exact text, so a lenient decoder would accept them: only strict decoding
rejects them. The clock-skew and lookup rules of §3.3 are not part of these
vectors.

## I/O controller vectors

For bridges that implement the `modbus-tcp` variant
([io-controller-modbus.md](../docs/io-controller-modbus.md)):

| Vector | Side | Locks in |
|---|---|---|
| `test-vectors/edge-side/io-controller-config/cases.json` | edge | `validateCloudConfig`: which snapshot `ioController` objects are accepted and the `rejectedCode` of each refused one (§4.1, §4.3 step 1), defaults of omitted `modbus` members; `requiresRestart`: canonical comparison ignoring `revision` (§4.3 step 2); `pulseUnits`: `waveshare-eth-relay` flash-on value `ceil(pulseMs / 100)` clamped to `[1, 0x7FFF]` and the FC05 PDU (§3) |

Every `validateCloudConfig` case has exactly one fault; `supportedVariants`
is the host's set (§2.3). The cloud can reuse the same table for its own
`PUT .../io-controller` validation, mapping bridge codes to its `422` field
codes (§7.2); `UNKNOWN_PROFILE` and `VARIANT_NOT_SUPPORTED` cases are valid
JSON Schema and are only caught by the profile catalogue and the host check.

## Plate-read vectors

For bridges that forward plate reads
([wire-protocol.md §9](../docs/wire-protocol.md#9-plate-reads-additive)):

| Vector | Side | Locks in |
|---|---|---|
| `test-vectors/edge-side/open-ap-lane-guard/cases.json` | edge | When an `OPEN_AP` with `notIfOpenedSince` fires and what it answers otherwise (§9.4): the member in every shape, conditions a to e, equipment faults, what counts as a movement and as proof of rest, two access points on one relay, a pulse still running, clock steps |
| `test-vectors/edge-side/plate-read-mapping/cases.json` | edge | From one read of the site's reader to the whole `PLATE_READ`, or to nothing (§9.2): what is repaired, what is dropped, what turns `gateReady` off, and the times of each attempt |

Both are tables without a `given.json`; the `description` of each file defines
its inputs. In the lane-guard table a case with `driver` (`timed` or `held`)
applies to that kind of relay driver only; the others apply to every driver
that sends `laneGuard: true`. Its clocks are two, so run it with an injected
clock and not in real time. What a bridge answers when the ordered pulse itself
fails depends on the driver and is not in the table. The mapping table uses the
member names of the reference reader: an implementation with another reader
maps its own names first. Every `expected.event` is valid against
`schemas/events/plate-read.schema.json`. Plates are made up.

## Software-update vectors

For bridges that accept remote updates, and for a cloud that checks a release
before it orders it ([software-update.md](../docs/software-update.md)):

| Vector | Side | Locks in |
|---|---|---|
| `test-vectors/common/software-release-v1.json` | both | `documents`: which signed envelopes are accepted and the code of each refusal (§3 to §5). `install` and `revert`: the checks of an order, in their order (§6). `trust`: replacing the list of keys (§5) |

One file with four tables; its `description` defines how to read them. An
`envelope` is raw text, so spellings a parser would hide reach the reader
unchanged. A cloud can skip `install` and `revert`; `trust` is what it checks before
it stores a list. Codes that depend on the machine (space, the program's own answer,
the trial) are not here. The seeds in `keys` are public: a program that ships MUST
NOT believe their keys.

## Running

The reference runner lives in the `colmena-edge` repository. From there:

```sh
go test ./conformance/... -vectors=../colmena-edge-protocol/conformance/test-vectors
```

A third-party implementation should write its own runner that ingests the
same fixture format. The fixtures are the contract; runners are
implementation detail.

## Adding a new vector

1. Create a subfolder under the appropriate side (`edge-side/`, `plugin-side/`, `cloud-side/`).
2. Add `given.json`, `input-command.json` (or `input-event.json`), and `expected-events.json`.
3. Update `index.json` (or the runner's auto-discovery, TBD) so CI picks it up.
4. The PR description should explain what scenario this verifies and which
   property of the protocol it locks in.

## Pre-1.0 caveat

These vectors will churn with the protocol until v1.0.0. Don't pin a
specific commit hash of this folder in production CI — pin the protocol
version (e.g. `v0.1.0-alpha`) instead.
