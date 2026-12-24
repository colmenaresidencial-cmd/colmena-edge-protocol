# Glossary

Common terms used across this protocol, the reference implementation, and
the cloud-side admin documentation. When a term is defined here, the spec
uses it consistently and SHOULD NOT redefine it inline.

### AccessPoint

A logical entry/exit governed by the system. A pluma vehicular is one AP;
a peatonal door is another; a torniquete is another. An AccessPoint has:

- An `id` (UUID assigned by the cloud).
- A `name` (operator-facing string: "Entrada vehicular norte").
- A set of allowed `AuthMethod`s.
- A `RelayBinding` that says how to physically fire the gate.
- Optional `operatingHours` (an RRULE).

One Edge bridge can drive multiple AccessPoints. One AccessPoint always
belongs to exactly one bridge.

### AuthMethod

How a credential is presented at an AccessPoint. The protocol defines
seven values:

| Value         | Means                                                          |
|---------------|----------------------------------------------------------------|
| `HCE_PHONE`   | Resident's smartphone acting as an NFC card (Host Card Emulation) |
| `RFID_CARD`   | Physical RFID card (fallback for residents without a compatible phone) |
| `GUEST_QR`    | Guest pass code shown by a guest: scanned by the caseta tablet, typed by a guard, or read by an unattended guest-pass reader |
| `RESIDENT_QR` | QR a resident's phone signs, read by an unattended reader at a pedestrian door ([wire-protocol.md §8](wire-protocol.md#8-resident-credentials-011-alpha)) |
| `LPR_PLATE`   | License plate recognized by a camera                            |
| `GUARD_TAP`   | Caseta operator presses "Abrir" in the app — no credential, manual override |
| `INTERCOM`    | Visitor calls via intercomunicador IP, guard decides            |

An AccessPoint can allow multiple methods simultaneously.

### Credential

A grant that allows a specific identity to use one or more AccessPoints
during a time window. Stored on the edge as a `CREDENTIAL_UPSERT`
projection. Fields:

- `credentialId` — UUID.
- `tag` — optional hex string for the RFID/HCE card identifier.
- `publicKey` — base64 Ed25519 public key for verifying signed presentations
  (HCE phones sign a challenge; signed QRs carry a payload signed at
  issuance time).
- `scope` — list of `accessPointId`s this credential can open.
- `validFrom` / `validUntil` — wall-clock window.
- `schedule` — optional RRULE for recurring (e.g. weekdays 7am–10pm).

A credential is **eventually consistent** between cloud and edge: the
cloud issues, the edge caches. See `offline-semantics.md`.

### EdgeBridge

A physical device (or a process inside one) that hosts the Colmena Edge
daemon for a fraccionamiento. Receives commands from cloud, sends events,
hosts plugins. Identified by a `bridgeId` (UUID) issued during pairing.

A single fraccionamiento can have multiple bridges (e.g. one per caseta).
A single bridge belongs to exactly one fraccionamiento.

### Plugin

A subprocess managed by an EdgeBridge that adapts a piece of hardware (or
a family) to the Edge SDK. See `plugin-sdk.md` for the contract.

### RelayBinding

How an AccessPoint physically opens. Three variants:

- `LOCAL_READER_INTERNAL` — the reader (e.g. Suprema BioStation) has its
  own relay output wired directly to the barrier. The bridge syncs the
  authorized-credentials list to the reader and listens for events, but
  the open path doesn't go through the bridge.
- `BACKEND_CONTROLLED` — the bridge fires a relay (IoT relay like Shelly,
  GPIO on the Pi, USB relay, etc.) via a plugin. The open command goes
  cloud → bridge → plugin → relay → barrier.
- `VIRTUAL` — no physical relay; only audit. Used for events captured by
  passive taps (e.g. a Wiegand line we're sniffing on an existing system
  we don't control).

### Tenant / Empresa / Fraccionamiento / Sector / Casa

Colmena's four-level hierarchy (renamed 2026-05-10):

- **Empresa** — the legal entity (top-level customer).
- **Fraccionamiento** — a physical residential complex within an empresa.
- **Sector** — a security zone within a fraccionamiento (e.g. "1er sector"
  vs "2do sector").
- **Casa** — a household within a sector.

A FRACCIONAMIENTO is what owns AccessPoints. A SECTOR is what owns
AccessPoint scopes (a credential might only open AccessPoints within its
sector). The full hierarchy lives in the cloud database; only `bridgeId`,
`fraccionamientoId`, and per-credential `scope` cross the protocol.

### Resident / Guest / Provider / Guard

The four kinds of identities that present credentials:

- **Resident** — a person living in a casa. Long-lived credential, usually
  HCE on their phone.
- **Guest** — a one-time visitor invited by a resident. Short-lived
  credential, usually a signed QR.
- **Provider** — a service worker (Uber, plumber, delivery) with a
  pre-scheduled access window. Similar to guest but with a different
  notification pipeline.
- **Guard** — a caseta operator. Doesn't present a credential to a reader
  but operates from the caseta tablet, which uses its own cloud session. The
  tablet never holds the bridge's bearer token (see
  [pairing-claim-v1.md](pairing-claim-v1.md)).

### Guest pass

A guest's right to enter, issued by the cloud and shown as a QR (see
[wire-protocol.md §7](wire-protocol.md#7-guest-passes-011-alpha)). The bridge
caches only `guestId`, `codeHash`, `kind` and the validity window, and the
`guestId` and `codeHash` of the guests who are inside.

- **Short code** — the pass's current code: 16 Crockford base32 symbols
  (80 random bits), stable for the life of the guest's invitation.
- **Legacy code** — an older signed QR token (`<base64url>.<base64url>`),
  still accepted while it is the guest's current QR.
- **Guard code** — the first 8 symbols of a short code (`XXXX-XXXX`), for a
  guard to type. Accepted online from an authenticated operator only; never
  at an unattended reader.
- **codeHash** — lowercase hex SHA-256 of a code (§7.2). The only form in
  which a code leaves the cloud or appears in logs.
- **Kind** — `ONE_TIME` (one entry per issue cycle) or `FREQUENT`
  (repeated entries, with anti-passback).

### Guest-pass reader

An unattended code reader (a totem) bound to one access point, and to one
direction (ENTRY unless it is an [exit reader](#exit-reader)), in the
bridge's local configuration. The bridge decides every presentation locally
from its cached pass list.

### Exit reader

A guest-pass reader bound to an EXIT access point. It opens for a guest who
is inside: one this bridge admitted, or one the cloud lists in `exits`, even
if the pass has expired since
([wire-protocol.md §7.5.1](wire-protocol.md#751-decision-at-an-exit-reader)).
Otherwise it answers `NOT_INSIDE`, or `UNKNOWN_CREDENTIAL` for a code it does
not know.

### Anti-passback

The rule that denies a `FREQUENT` pass presented again within
`frequentCooldownSec` of its last admission at that bridge, so one code
cannot let a queue of people in. At an exit reader, the rule that denies the
same code within 10 seconds of its last exit; from there to 2 minutes the
gate opens again, for a car that did not get through.

### Freshness (`syncedAt`, `staleAfterSec`)

`syncedAt` is the cloud time of the last pass list the bridge applied (or
confirmed unchanged). Once `now - syncedAt > staleAfterSec` (default 24 h),
or the bridge clock reads more than `clockSkewToleranceSec` (default 5 min)
earlier than `syncedAt`, the bridge denies every guest pass until a sync
succeeds.

### Pass use

The bridge's durable record of one local guest-pass grant, an entry or an
exit. An entry use blocks a `ONE_TIME` replay and enforces anti-passback, and
says that the guest is inside; an exit use never spends the pass. Both are the
outbox of the grant's `ACCESS_RESULT`: re-sent until the cloud acknowledges
it, then pruned by a later successful pull.

### Decision source

Where the answer to "should this open?" came from:

| Value             | Means                                                          |
|-------------------|----------------------------------------------------------------|
| `EDGE_LOCAL`      | The bridge's policy cache resolved it                           |
| `CLOUD`           | The bridge emitted ACCESS_REQUEST, cloud sent ACCESS_DECISION   |
| `GUARD_OVERRIDE`  | Caseta tablet's "Abrir" button (cloud-mediated; local fallback once specified) |

### Protocol versions, plugin versions, daemon versions

These are independent. The protocol versions itself (this repository).
The daemon and the cloud each version themselves; both advertise the
highest protocol version they support. Plugins also version themselves
and declare a `protocolVersion` floor.

A daemon can run plugins built against an older protocol minor (it
back-translates). It refuses plugins built against a newer minor.
