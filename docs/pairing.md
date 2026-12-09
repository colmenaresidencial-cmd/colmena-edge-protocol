# Pairing & Commissioning

How a freshly-flashed Edge bridge connects itself to a fraccionamiento's
tenant in the Colmena Cloud. Designed so the installer in the field never
touches a terminal — everything happens via the admin SPA on a phone or
tablet.

> **claim-v1 (current).** The bridge pulls its identity from the cloud over
> TLS by signing with its Ed25519 key. The normative contract is
> [`pairing-claim-v1.md`](pairing-claim-v1.md); where this page and that one
> disagree, that one wins. The older flow, where the admin SPA pushed the
> identity to the bridge's LAN endpoint `POST /admit`, is superseded (see
> §3.1).

## 1. Flow at a glance

```
┌──────────────┐    1. Bridge boots, advertises itself via mDNS
│ Edge bridge  │       (colmena-edge-XXXX._colmena._tcp.local.)
│  (no pair)   │    2. Registers its Ed25519 public key with
│              │       POST /v1/edge/codes (signed with that key, proof
│              │       of possession) and gets a one-time pairing
│              │       code; displays it on its local dashboard, any
│              │       attached HDMI/serial, AND prints it to its logs.
└──────┬───────┘
       │
       │  3. Installer opens admin SPA → "Agregar puente" → scans QR
       │     OR enters the code shown by the bridge
       │
┌──────▼───────┐    4. SPA calls POST /v1/edge/pair with the code +
│  Admin SPA   │       the target fraccionamientoId
│              │    5. Cloud validates code, creates the bridge bound to
└──────┬───────┘       the code's public key, pending claim; the SPA gets
       │               bridgeId + publicKeyFingerprint, NO token
       │
       │  6. Meanwhile the bridge polls POST /v1/edge/claim (signed with
       │     its key, every ~4 s); once paired, the cloud answers with the
       │     identity (bridgeId + bearer token) over TLS — bridge checks
       │     endpoint pinning, persists + becomes paired
       │
┌──────▼───────┐    7. Bridge connects SSE to /v1/edge/commands with
│ Edge bridge  │       its new token, starts streaming
│  (paired!)   │
└──────────────┘
```

The token never travels through the admin SPA, the clipboard or the LAN:
only from the cloud to the bridge that holds the private key.

The whole flow takes ~30 seconds. No SSH, no IP configuration, no certs to
copy. The installer needs the code shown by the bridge (on its local page,
which is why the tablet is usually on the same LAN) and can compare the
`publicKeyFingerprint` the SPA shows with the one on the bridge page. Both
show it as 4 groups of 4 lowercase hex characters (`5647 5aa7 5463 474c`);
on the wire it is the same 16 characters without spaces.

## 2. mDNS discovery

The bridge advertises:

```
Service:  _colmena._tcp.local.
Name:     colmena-edge-XXXX (where XXXX is the last 4 hex of the MAC)
Port:     8080  (local HTTP API)
TXT:      version=0.1.0-alpha
          paired=false
          model=raspi-4b
```

mDNS only helps the installer find the bridge's local page to read the
pairing code and the `publicKeyFingerprint`; the pairing itself needs
nothing but the code. Bridges that show `paired=true` are already
pointing somewhere.

For networks that block mDNS (some enterprise / hotel / coworking
networks), the installer reads the code from the screen attached to the
bridge via HDMI and types it into the SPA.

The `bridgeLocalIp` the SPA may send with `POST /v1/edge/pair` is
informational: the cloud never connects to it, and it was only used by the
legacy `ADMIT` path (§3.1).

## 3. Pairing code

A 6-digit numeric code that the cloud issues for the bridge's key.
Properties:

| Property              | Value                                                |
|-----------------------|------------------------------------------------------|
| Length                | 6 digits (e.g. `483921`)                             |
| Validity              | 15 minutes from issue                                |
| Generation            | Issued by the cloud at `POST /v1/edge/codes`, which binds it to the bridge's Ed25519 public key; cryptographically random, not a derivative of MAC |
| Proof of possession   | A `claim-v1` code request carries `ts` and an Ed25519 `signature` over `colmena-edge-codes\|v1\|<bridgePublicKey>\|<ts>`, so only the holder of the private key can mint a claim-v1 code for it ([pairing-claim-v1.md §3.0](pairing-claim-v1.md#30-addendum-round-2-codes-v1-signature-proof-of-possession)) |
| Single-use            | Cloud invalidates the code after a successful pair   |
| Refresh               | The bridge requests a new code every 13 minutes, and on demand (button or local API, at most once per 60 s) |
| Claim                 | The bridge claims by key, not by code, so a pairing done with an older code is still claimed |

The cloud's `POST /v1/edge/pair` accepts:

```json
{
  "code": "483921",
  "bridgeLocalIp": "192.168.1.42",
  "fraccionamientoId": "uuid",
  "label": "Caseta principal"
}
```

When the code was minted with `capabilities: ["claim-v1"]` it returns `201`
with `deliveryMode: "CLAIM"`, the bridge's `publicKeyFingerprint` and **no**
token or endpoints ([pairing-claim-v1.md §3.2](pairing-claim-v1.md#32-post-v1edgepair-admin-jwt-existing-and-the-ops-console-variant-post-v1platformbridgespair)).
If another non-revoked bridge already has the same public key it returns
`409 BRIDGE_KEY_IN_USE`.

The bridge then receives its identity from `POST /v1/edge/claim`
([pairing-claim-v1.md §3.3](pairing-claim-v1.md#33-post-v1edgeclaim-new-anonymous-on-the-edge-filter-chain-rate-limited),
schemas in [`schemas/pairing/`](../schemas/pairing/)), checks that every
`cloudEndpoints` URL has the scheme and host of its bootstrap
`cloudBaseUrl`, writes the identity atomically to
`/etc/colmena-edge/identity.json` (mode 0600) and restarts in normal mode.

### 3.1 History: the `/admit` push (superseded)

Up to 0.1.1-alpha, `POST /v1/edge/pair` returned the identity (`bridgeId`,
`token`, `tokenRotateAfter`, `cloudEndpoints`) to the SPA, which POSTed it to
the bridge's unauthenticated local endpoint
`http://<bridgeLocalIp>:8080/admit`. That let anyone on the LAN of an
unpaired bridge adopt it with a token minted in another tenant, and the token
crossed the LAN in clear text ([pairing-claim-v1.md §1](pairing-claim-v1.md#1-problem-being-fixed)).
claim-v1 bridges remove `POST /admit` and the `/admit-token` page (`404`).
The cloud keeps answering codes minted without the `claim-v1` capability
the old way, tagged `deliveryMode: "ADMIT"`, only so bench units on old
firmware can still pair; that path will be removed in a later release.

## 4. Security properties

- **The pairing code is a bearer for 15 minutes only.** If an attacker on
  the same LAN sniffs the code from screen / mDNS broadcast / log file,
  they have a 15-minute window to misuse it. The bridge requests a fresh
  code every 13 minutes.
- **The pairing call binds the bridge to a `fraccionamientoId`.** Only
  an admin user holding credentials for that fraccionamiento can complete
  the pair. A leaked code is useless to someone without an admin account.
  Residual risk: an attacker on the LAN who also holds an admin account in
  another tenant can read the code and pair the bridge first. That is
  detectable (the legitimate pair fails, the bridge dashboard shows the
  wrong fraccionamiento name) but not prevented
  ([pairing-claim-v1.md §6](pairing-claim-v1.md#6-residual-risk-documented-accepted-for-now)).
- **The identity is bound to the bridge's Ed25519 key.** The code row
  carries the bridge's public key, the bridge row created at pairing keeps
  it, and the cloud hands the identity only to a claim signed by that key.
  A token minted in another tenant can no longer be pushed into a bridge.
- **Only the key holder can mint a claim-v1 code.** `POST /v1/edge/codes`
  with `capabilities: ["claim-v1"]` must be signed by the bridge's private
  key (`colmena-edge-codes|v1|` prefix, ±300 s, else `400 INVALID_CLAIM` /
  `400 CLAIM_CLOCK_SKEW` / `401 INVALID_CLAIM_SIGNATURE`). Knowing a
  bridge's public key is therefore not enough to mint a code bound to it
  and pair it into another tenant. Legacy requests without `claim-v1` stay
  unsigned and can only produce `ADMIT` pairings
  ([pairing-claim-v1.md §3.0, §6](pairing-claim-v1.md#30-addendum-round-2-codes-v1-signature-proof-of-possession)).
- **The bearer token is per-bridge and travels only over TLS**, from the
  cloud to the bridge that holds the private key (the `POST /v1/edge/claim`
  response). It never passes through the admin SPA, the clipboard or the
  LAN, and the bridge keeps it out of log files and `DEVICE_HEALTH`
  reports. (Before claim-v1 it was shown in the SPA and sent over the LAN
  in plain HTTP; see §3.1.)
- **A bridge is claimed once.** After the claim the cloud answers
  `409 ALREADY_CLAIMED` once the bridge has authenticated or 15 minutes
  have passed; getting a new identity requires revoking the bridge and
  pairing it again with a new code.
- **Re-pairing requires a factory reset** of the bridge (a physical
  button + 10-second hold) **and revoking the old bridge** in the admin
  SPA. The Ed25519 keypair survives the reset (§6), and the cloud refuses
  to pair a key that a non-revoked bridge still holds
  (`409 BRIDGE_KEY_IN_USE`). This prevents a stolen bridge from being
  silently re-paired to a different fraccionamiento.

## 5. Multi-bridge fraccionamientos

A single fraccionamiento can have multiple bridges (e.g. one in caseta
norte and one in caseta sur, with different access points). Each pair
generates a distinct `bridgeId`; access points are assigned to a specific
bridge in the admin SPA.

Bridges within the same fraccionamiento do NOT need to talk to each other
— each handles its assigned access points independently. The cloud
aggregates events across them.

## 6. Factory reset

Physical button on the bridge enclosure, hold 10 seconds. Effects:

1. Wipe `/etc/colmena-edge/identity.json`
2. Wipe `/var/lib/colmena-edge/cache.db` (the credential cache)
3. Keep `/etc/colmena-edge/plugins/` (the installed plugins themselves)
4. Keep the Ed25519 keypair (`/etc/colmena-edge/bridge.key`,
   `bridge.pub`): the bridge's hardware identity does not change
5. Reboot
6. Bridge comes up in unpaired state and requests a new code for the same key

Because the key is kept, the cloud still has a bridge row with that key
until an admin revokes it. Pairing the reset bridge before that returns
`409 BRIDGE_KEY_IN_USE`: revoke the old bridge first, then pair with the
new code.

Plugins are kept because they're heavy to re-install and they don't carry
secrets — the tenant secrets all lived in `identity.json`. The private key
is not tied to any tenant until a claim binds it.

The factory reset emits a final `DEVICE_HEALTH` event to the cloud (if
reachable) tagged `reason: FACTORY_RESET` so the admin sees it disappear
from their fleet and can pair it again cleanly.

## 7. Recovery flows

| Situation                                    | Recovery                                            |
|----------------------------------------------|-----------------------------------------------------|
| Lost local IP / mDNS blocked                 | HDMI/screen attached to bridge shows IP at boot     |
| Lost pairing code                            | Hardware button: regenerate                         |
| Lost bearer token (bridge filesystem damage) | Factory reset → revoke the old bridge in the admin SPA → re-pair (cache reseeds from cloud) |
| Bridge offline >24h                          | Admin SPA shows red status; no action needed once it comes back |
| Cloud cannot reach bridge for an OPEN_AP     | None yet: the caseta tablet's local fallback is not available under claim-v1 (offline-semantics.md §6) |
