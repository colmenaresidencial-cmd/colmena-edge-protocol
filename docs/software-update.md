# Remote software update v1

> Status: draft, additive after `0.1.1-alpha`. Normative for every cloud that
> orders an update and every bridge that accepts one. Off by default: a bridge
> without an updater never reports the capability (§8) and nothing changes for
> it.

A bridge replaces its own program on order of the cloud, tries it, and goes back
by itself when it does not work. Three rules come before everything else:

- **The cloud chooses; the owner's signature authorizes.** The bridge runs only
  programs signed with the owner's release key, which the cloud does not have. A
  stolen cloud can only choose among programs already signed, and never an older
  one except the previous.
- **The gates come first.** There is always a program to run. An update never
  opens a gate, never cuts a pulse and never makes the bridge forget a pass that
  was used.
- **Going back needs nobody.** No cloud, no person, no internet.

How a bridge stores, starts and supervises its programs is local to it. This
document fixes what both sides must agree on: the signed documents, the order and
the report.

## 1. The path of an update

1. The owner signs a release (§3, §4). The program is published at an address
   anyone can read; it is not a secret.
2. An operator orders it. The order is in the bridge's snapshot (§7) until it
   ends.
3. The bridge checks the signature, downloads the program, checks it again (§6)
   and waits for a moment without movement.
4. It starts the new program **on trial** (§9). If it proves itself, it stays; if
   not, the previous one comes back.
5. Every step is in `DEVICE_HEALTH` (§8).

## 2. Release number

One integer, which orders versions by lineage and not by date:

```
release = X·10^11 + Y·10^8 + Z·10^5 + N        vX.Y.Z, N commits after the tag
```

`0.2.0` is `200000000`; 27 commits after `0.1.3` is `100300027`. `X` is at most
9999, `Y` and `Z` at most 999 and `N` at most 99999, so it is always a safe
integer in JavaScript. Only an exact tag (`N = 0`) can be signed. Two programs
MUST NOT carry the same number.

## 3. Envelope

```json
{ "manifest": "<base64>", "keyId": "10ba682c8ad13513", "signature": "<base64>" }
```

| Member | Value |
|---|---|
| `manifest` | Standard base64 of the exact document bytes |
| `keyId` | First 8 bytes of SHA-256 of the raw public key, lowercase hex. It only says which key to try |
| `signature` | Standard base64 of the Ed25519 signature |

The signed message is one ASCII line and its newline, then the document:

```
colmena-edge-release|v1\n<document bytes>
```

- An envelope has at most 65536 bytes.
- Base64 carries its padding and has one spelling per value: a reader MUST refuse
  line breaks, the URL alphabet and trailing bits that are not zero.
- Member names are exact, here and in the documents of §4 and §5, at any depth.
  They MUST be ASCII, none may appear twice in one object, and none may differ only
  in case from another one or from a name of this contract (`SHA256`). One reader
  would take the first value, another the last and another none: with a second
  `manifest` and `signature`, one envelope would be two signed releases.
- **A reader MUST check the signature before it parses the document.** Everything
  wrong up to there is `BAD_SIGNATURE`.
- Whoever stores or forwards an envelope MUST keep its text. Nobody writes the
  document again: other bytes, other signature.

Schema: [`envelope.schema.json`](../schemas/release/envelope.schema.json).

## 4. Release manifest

The document of kinds `edged` and `edge-updater`
([schema](../schemas/release/manifest.schema.json),
[example](../examples/payloads/release-manifest.json)):

```json
{ "schema": 1, "kind": "edged", "channel": "stable",
  "release": 200000000, "version": "0.2.0", "commit": "<40 hex>",
  "variants": ["cm4-gpio", "modbus-tcp"],
  "requires": { "updaterApi": 1, "unitRevision": 1 },
  "compatFrom": 100300027,
  "securityFloor": 0,
  "notes": "Corrige la lectura de QR en la salida.",
  "files": [{ "arch": "arm64", "size": 24117248, "sha256": "<hex>", "url": "https://…" }],
  "packages": [{ "name": "colmena-edge_0.2.0_arm64.deb", "sha256": "<hex>" }] }
```

| Member | Meaning |
|---|---|
| `kind` | `edged`, the bridge program; `edge-updater`, the replaceable part of the updater, which runs as root |
| `channel` | `stable`, or `bench`: signed only to be tried. A bridge accepts `bench` only when somebody marked it on site as a test bridge |
| `release`, `version` | §2. They MUST name the same release |
| `variants` | Hardware it was proven on |
| `requires` | The oldest base, installed by hand, that can run it: the updater's interface and the revision of the service files |
| `compatFrom` | Oldest release that can run on data this one has touched. It protects the way back |
| `securityFloor` | Once this release is in place, nobody can order a return below this number. `0`: none. Later releases carry it on, or a bridge that skipped this one could still go back |
| `files` | One program per processor, with its exact size |
| `packages` | Optional. Installers for the installation by hand; the bridge does not use them |

Every member but `packages` is required, and `null` is a missing member. Unknown
members are ignored. A document that is not valid is `UNKNOWN_KIND`, and so is:

- a member name that breaks the rule of §3;
- `compatFrom` or `securityFloor` above `release`; two files with one `arch`;
- `notes` with anything that is not printable text, which could disguise what the
  owner reads before he signs.

`schema` above 1 is `UPDATER_TOO_OLD`. There is no expiry date, because a bridge
may start with a wrong clock.

## 5. Keys

| Key | Signs | Kept |
|---|---|---|
| Release | `edged` | Where the cloud cannot read it. Used for every release |
| Recovery | `trust`, `edge-updater` | Offline and apart, almost never used |

A known key that signs a kind of the other role is `KEY_NOT_ALLOWED`: the everyday
key cannot change whom the bridge believes nor what runs as root.

The programs carry a first list, `trustVersion` 1. A document of kind `trust`
([schema](../schemas/release/trust.schema.json),
[example](../examples/payloads/release-trust.json)) replaces it whole:

```json
{ "schema": 1, "kind": "trust", "trustVersion": 2,
  "releaseKeys": [{ "id": "…", "publicKey": "…" }],
  "recoveryKeys": [{ "id": "…", "publicKey": "…" }] }
```

- A recovery key **of the list in use** signs it, and `trustVersion` MUST be higher
  than the one in use, or it is `NOT_NEWER`. So the lists are a chain: after one
  that changes the recovery keys, a bridge that missed it cannot check the later
  ones. It gets them in order (§7).
- `releaseKeys` may be empty: a stolen key can go before the next one exists.
  `recoveryKeys` never is.
- `id` MUST be the one of its key (§3), and no key may appear twice, in one list or
  in both.
- With a list compiled in and another one stored, the higher `trustVersion` counts.

## 6. Checks

The bridge runs them in this order; the first that fails gives the code.

| # | Check | Code |
|---|---|---|
| 1 | The order was not run before | none: it is ignored |
| 2 | Envelope and signature (§3) | `BAD_SIGNATURE` |
| 3 | The document and its kind (§4); the role of the key (§5) | `UPDATER_TOO_OLD`, `UNKNOWN_KIND`, `KEY_NOT_ALLOWED` |
| 4 | `channel` | `BENCH_ONLY` |
| 5 | `requires.updaterApi`, then `requires.unitRevision` | `UPDATER_TOO_OLD`, `UNITS_TOO_OLD` |
| 6 | `variants`, when the bridge knows its own | `WRONG_VARIANT` |
| 7 | A file for its processor | `WRONG_ARCH` |
| 8 | `release` is not below the highest ever committed, and is above the committed and the packaged one | `NOT_NEWER` |
| 9 | The packaged and the committed release are at least `compatFrom` | `PACKAGED_TOO_OLD` |
| 10 | Space; size and hash of the program; the program says the version it should | §8.2 |

For a `REVERT`: a previous release exists (`NO_PREVIOUS`) and is not below the
highest `securityFloor` ever committed (`BELOW_FLOOR`). Nothing else can be its
target. The automatic way back does not look at the floor: the gate comes first.

Equal to the highest in check 8 is what lets a bridge that went back install the
same release again.

The cloud SHOULD run the same checks to refuse early, and it MUST NOT rely on
them. Only the bridge's protect it.

## 7. The order: `softwareUpdate` in the snapshot

`GET /v1/edge/snapshot` gains a top-level member
([schema](../schemas/http/snapshot-software-update.schema.json)):

```json
"softwareUpdate": {
  "trust": null,
  "target": { "orderId": "5f0c3f0e-…", "action": "INSTALL", "envelope": { "…": "…" } } }
```

| Arrives | The bridge understands |
|---|---|
| `target` is an object | That order. `INSTALL` carries an envelope, `REVERT` does not |
| `target: null` | No order. It cancels the open one, only before its trial starts |
| `null`, or something it cannot decode | It could not be read: keep what it had. It never costs the rest of the snapshot |
| No member | A cloud without remote updates: no order |

- A bridge runs each `orderId` at most once, also across restarts. The order stays
  in the snapshot until the cloud sees a final phase; repeating it is harmless.
- `trust` carries the envelope of **the next list of keys, not the newest**: the one
  with the lowest `trustVersion` above the one the bridge reports, or `null` when
  there is none. The bridge applies it and reports the new number, and then gets the
  following one. The cloud MUST keep every list, and MUST refuse a new one that a
  bridge with the list before it would refuse.
- While `trust` is not `null` the bridge starts no `INSTALL`: the key that signed it
  may be in a list still to come. A `REVERT` needs no key and does not wait.
- A new or cancelled order and a new list of keys queue an `IO_CONFIG_SYNC`
  ([wire-protocol.md §3.8](wire-protocol.md#38-io_config_sync-io-controller-v1)), and
  so does a report with a new `trustVersion` when another list follows. Losing it is
  harmless, because every reconnection reads the snapshot.
- The download is public: `https` only, no bridge credentials, no redirects, never
  more than the signed size.

There is no new command and no new endpoint for the bridge.

## 8. The report: `software` in `DEVICE_HEALTH`

```json
"software": { "version": "0.1.5", "release": 100500000, "arch": "arm64",
  "packagedRelease": 100500000, "previousVersion": null, "ncDoorHeld": false,
  "updater": { "api": 1, "version": "0.1.5", "unitRevision": 1, "trustVersion": 1, "bench": false },
  "update": { "orderId": "5f0c3f0e-…", "release": 200000000, "phase": "DOWNLOADING",
    "progressPct": 40, "waitingSince": null, "code": null } }
```

- **`updater` is the capability.** It is there only while the updater works, and
  without it the cloud MUST NOT order anything. A bridge without an updater may
  still send the rest.
- `ncDoorHeld`: the bridge holds a door by keeping a relay energized, and a restart
  would release it. It refuses updates.
- The bridge sends an extra `DEVICE_HEALTH` when the phase changes, within the
  limit of one every 5 s
  ([wire-protocol.md §2.3](wire-protocol.md#23-device_health)).

### 8.1 Phases

`DOWNLOADING` → `VERIFYING` → `WAITING_QUIET` → `TRIAL` → one of the final ones:

| Final phase | Means |
|---|---|
| `COMMITTED` | The new program stays |
| `REVERTED` | It ran, and the previous one is back |
| `REJECTED` | The updater refused it before it ran |
| `FAILED` | The bridge program gave up before handing it over or starting it |
| `CANCELLED` | The order was withdrawn in time |

A final phase repeats in every report until another order arrives, so losing one
costs nothing. The cloud MUST NOT replace a final phase with one that is not, and
MUST ignore a report older than the one it has. The only change after a final phase
is `COMMITTED` to `REVERTED`, with a code that ends in `_LATER`.

### 8.2 Codes

`REVERTED`, `REJECTED` and `FAILED` always carry one. Receivers MUST tolerate codes
they do not know, and a known one in another phase.

The codes of §6 come in two phases. The bridge program runs checks 2 to 9 of an
`INSTALL` by itself, to refuse before it downloads, and then the phase is `FAILED`.
The updater runs every check again, and it alone those of a `REVERT`; from it the
phase is `REJECTED`.

| Phase | Codes |
|---|---|
| `FAILED` | Those of checks 2 to 9 of §6 (`BAD_SIGNATURE`, `KEY_NOT_ALLOWED`, `UNKNOWN_KIND`, `UPDATER_TOO_OLD`, `BENCH_ONLY`, `UNITS_TOO_OLD`, `WRONG_VARIANT`, `WRONG_ARCH`, `NOT_NEWER`, `PACKAGED_TOO_OLD`), `DOWNLOAD_CORRUPT`, `NO_SPACE`, `NC_DOOR_HELD`, `APPLY_NOT_STARTED` |
| `REJECTED` | Those of §6, `HASH_MISMATCH`, `NO_SPACE`, `SELF_CHECK_FAILED`, `STAGING_FAILED` |
| `REVERTED` | `RESTARTED_3_TIMES`, `NOT_STARTED`, `HUNG`, `IDENTITY_LOST`, `LOCAL_FAILED`, `IO_FAILED`, `PLUGIN_FAILED`, `NO_CLOUD`, `TIMEOUT`, `CRASH_LOOP_LATER`, `HUNG_LATER` |

## 9. The trial

- It starts only when no relay is moving, nobody was just let in, and the cloud
  answers. While the bridge changes program it refuses reads **before** it spends a
  pass.
- The new program stays only after five minutes in a row with its database, its
  relays and its readers working, and with the cloud answering. No relay is ever
  fired to prove it.
- Whatever else happens goes back to the program that worked: it hangs, it ends
  three times, the relays or the cloud do not answer in time. A power cut never
  leaves the new program in place without its proof.
- During the trial a rejected token MUST NOT make the bridge erase its identity
  ([bridge-self-revoke.md](bridge-self-revoke.md)); a `WIPE` still does.
- Only the program goes back, never the data. That is why `compatFrom` exists.

## 10. Compatibility

| Bridge \ cloud | Without this document | With it |
|---|---|---|
| Without | As today | Ignores `softwareUpdate`; reports no `updater`, so the cloud orders nothing |
| With | No member: no order. The cloud ignores `software` | Works |

Later kinds of document use the same envelope and the same order; a bridge that
does not know one answers `UNKNOWN_KIND`.

## 11. Conformance

[`conformance/test-vectors/common/software-release-v1.json`](../conformance/test-vectors/common/software-release-v1.json)
pins §3 to §6: which documents are accepted, the code of each refusal, and the
rotation of keys. The codes that depend on the machine (check 10 of §6, and those
of §8.2 that are not of §6) are not in it. The keys in that file and in the examples
are for tests: a program that ships MUST NOT believe them, and whoever signs MUST
refuse a list that names one.
