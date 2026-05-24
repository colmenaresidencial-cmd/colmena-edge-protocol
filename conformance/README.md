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
