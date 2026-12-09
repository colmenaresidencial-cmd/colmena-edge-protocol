# Pairing claim-v1: bridge pulls its identity (replaces LAN `/admit`)

Status: normative for edged ≥ the release that ships it, backend, admin SPA, ops console.

Signature test vectors: [`conformance/test-vectors/common/claim-v1-signature.json`](../conformance/test-vectors/common/claim-v1-signature.json) (`/claim`) and [`conformance/test-vectors/common/codes-v1-signature.json`](../conformance/test-vectors/common/codes-v1-signature.json) (`/codes`, §3.0).

Schemas: [`schemas/pairing/codes-request.schema.json`](../schemas/pairing/codes-request.schema.json),
[`schemas/pairing/claim-request.schema.json`](../schemas/pairing/claim-request.schema.json),
[`schemas/pairing/claim-response.schema.json`](../schemas/pairing/claim-response.schema.json),
[`schemas/pairing/claim-problem.schema.json`](../schemas/pairing/claim-problem.schema.json).

Shape test vectors: [`conformance/test-vectors/common/claim-v1-shape.json`](../conformance/test-vectors/common/claim-v1-shape.json).

Supersedes the LAN `POST /admit` push described in [`pairing.md`](pairing.md) §3.

## 1. Problem being fixed

Before claim-v1:

1. The cloud minted `{bridgeId, token}` at `POST /v1/edge/pair` without binding it to the bridge that showed the code. `bridgePublicKey` was stored on the code row and never read.
2. The installer pasted that identity into the bridge's unauthenticated LAN endpoint `POST /admit` over plain HTTP.

Consequences:

- **Cross-tenant adoption.** Anyone on the LAN of an unpaired bridge who held a token minted in their own fraccionamiento could `POST /admit` it. The bridge then obeyed `OPEN_AP` from the attacker's tenant. Endpoint pinning does not stop this, because the attacker uses the genuine Colmena cloud.
- **Token theft.** The bearer token crossed the LAN in clear text, so anyone sniffing could steal it.
- **Race / DoS.** A second `/admit` could overwrite the first ("last write wins") or block pairing.

## 2. New flow (claim-v1)

```
bridge (wizard mode)                     cloud                                 admin SPA / ops console
  │ POST /v1/edge/codes {bridgePublicKey, capabilities:["claim-v1"], ts, signature, suggestedLabel}
  │────────────────────────────────────────►│ verify codes-v1 signature (§3.0), store code row
  │◄──────────────── 201 {code, expiresAt} ──│
  │ shows code on local dashboard            │
  │                                          │◄──── POST /v1/edge/pair {code, fraccionamientoId, label, ...}
  │                                          │  code has claim-v1 → create bridge bound to the code's public key,
  │                                          │  NO usable token yet, mark code claimed
  │                                          │────► 201 {bridgeId, deliveryMode:"CLAIM", publicKeyFingerprint, ...}
  │ POST /v1/edge/claim (signed, every ~4 s) │
  │────────────────────────────────────────►│ verify sig; find PENDING-CLAIM bridge with public_key = key
  │◄────────── 202 {status:"PENDING"} ───────│ (until the admin pairs)
  │◄── 200 {status:"CLAIMED", bridgeId, token, tokenRotateAfter, cloudEndpoints, fraccionamientoName, label}
  │ endpoint pinning check → persist identity (once) → restart in normal mode
```

The token only travels over TLS, from the cloud straight to the bridge that holds the private key. It never goes through the admin SPA, the clipboard or the LAN.

## 3. Wire contract

All JSON keys are camelCase.

Encoding rules:

- `bridgePublicKey` (§3.1), `publicKey` (§3.3) and every `signature` (§3.0, §3.3) are **base64url without padding** (RFC 4648 §5).
- The decoded public key is exactly 32 bytes (Ed25519).
- The decoded signature is exactly 64 bytes.
- **Only the canonical encoding is valid.** Senders MUST emit, and receivers MUST accept only, the canonical spelling: 43 characters for a key, 86 for a signature. Receivers MUST reject padding (`=`), characters of the standard alphabet (`+`, `/`) and non-zero unused trailing bits, so each key and signature has exactly one valid spelling (43 and 86 characters). A rejected `bridgePublicKey` is `400 INVALID_PUBLIC_KEY` (§3.1); a rejected `publicKey` or `signature` is `400 INVALID_CLAIM` (§3.0, §3.3). Lenient decoders are not enough: Java's `Base64.getUrlDecoder()` accepts padding and Go's `base64.RawURLEncoding` accepts non-zero trailing bits unless `.Strict()` is used. Re-encoding the decoded bytes and comparing with the input is a portable check.
- The server stores the public key in that canonical spelling (or as the raw 32 bytes) and compares keys only in that form, for the `BRIDGE_KEY_IN_USE` uniqueness (§3.2) and the claim lookup (§3.3). It never normalises a non-canonical spelling into a canonical one; it rejects it.
- `ts` (in `/claim` and in claim-v1 `/codes`) is a plain JSON integer literal (no fraction, exponent or quotes) between 1 and 2^53 − 1. Receivers MUST reject anything else with `400 INVALID_CLAIM`.
- **`ts` in a signing string is its canonical decimal text:** ASCII digits `0-9` only, no sign, no leading zeros, no fraction, exponent, separator or whitespace (`1765200000`). Signers MUST write it that way. Verifiers MUST rebuild it from the parsed integer (`Long.toString`, `strconv.FormatInt(ts, 10)`), never copy the raw JSON text, so `1765200000.0` or `1.7652e9` can never reach a signing string even if a parser accepted them.

Shape vectors for these rules: [`conformance/test-vectors/common/claim-v1-shape.json`](../conformance/test-vectors/common/claim-v1-shape.json).

### 3.0 Addendum (round 2): codes-v1 signature (proof of possession)

**Threat closed.** A bridge's public key is not secret: it is sent to anonymous endpoints, may end up in logs, and its fingerprint is on the bridge's LAN page. Without this rule anyone who learned it could call `POST /v1/edge/codes` with that key and `capabilities:["claim-v1"]`, pair the resulting code into their own tenant, and the genuine bridge's `/claim` poll would then return that tenant's identity. The code minting now proves possession of the private key.

**Rule.** When the request's `capabilities` contains `"claim-v1"`, the body MUST also contain:

- `ts`: Unix seconds, under the same rules as `/claim` (§3 encoding rules: plain JSON integer, 1..9007199254740991, canonical decimal text in the signing string).
- `signature`: Ed25519 signature, canonical base64url without padding (86 characters), by the private key of `bridgePublicKey`, over the UTF-8 bytes of

```
codesSigningString = "colmena-edge-codes|v1|" + bridgePublicKey + "|" + ts
```

  where `bridgePublicKey` is the exact (canonical, 43-character) string sent.

**Server checks, in this order:**

1. `bridgePublicKey` shape (§3.1) → `400 INVALID_PUBLIC_KEY`. This runs first for every request, legacy or not.
2. If `capabilities` contains `"claim-v1"`: `ts` and `signature` present and well-formed (§3 encoding rules) → otherwise `400 INVALID_CLAIM`.
3. `|now − ts| ≤ 300 s` → otherwise `400 CLAIM_CLOCK_SKEW` with `serverTime` (Unix seconds), exactly as `/claim`. The bridge applies the same offset correction (§4).
4. Signature verifies against `bridgePublicKey` → otherwise `401 INVALID_CLAIM_SIGNATURE`.
5. Only then is the code row written.

Error bodies use the same problem shape as `/claim` ([`schemas/pairing/claim-problem.schema.json`](../schemas/pairing/claim-problem.schema.json)).

**Legacy requests.** A request **without** `"claim-v1"` in `capabilities` (old firmware) keeps today's behaviour: the code is minted on the `ADMIT` path, `ts` and `signature` are not required, and if present they are ignored. Such a code can never produce a `CLAIM` pairing, so it cannot be used to steal a claim-v1 bridge's identity.

**Domain separation.** The `/codes` prefix `colmena-edge-codes|v1|` and the `/claim` prefix `colmena-edge-claim|v1|` differ, so a `/claim` signature never verifies as a `/codes` signature and vice versa, even with the same key and `ts`. Verifiers MUST build the signing string with the prefix of the endpoint being called. The vector `cross-domain-claim-signature` in [`codes-v1-signature.json`](../conformance/test-vectors/common/codes-v1-signature.json) locks this in.

**Replay.** There is no nonce: inside the 300-second window the same signed request can be sent again. That is accepted. Replaying it only mints another code bound to the same key; the genuine bridge does not display that code, and the cloud still delivers the identity only to a `/claim` signed by the private key, so the replay neither yields a token nor a key the replayer does not already have. To pair such a code into another tenant the replayer must first obtain the signed body, which travels only from the bridge to the cloud over TLS; the bridge MUST NOT log it or expose it on its local API. Anyone who could read it could just as well read the code shown on the bridge's page, so the worst case is the residual risk already accepted in §6, not a new one.

Signature test vectors: [`conformance/test-vectors/common/codes-v1-signature.json`](../conformance/test-vectors/common/codes-v1-signature.json) (same seeds and `ts` as the `/claim` vectors).

### 3.1 `POST /v1/edge/codes` (anonymous, existing; extended)

Request:

```json
{
  "bridgePublicKey": "<b64url 32B>",
  "suggestedLabel": "optional",
  "capabilities": ["claim-v1"],
  "ts": 1765200000,
  "signature": "<b64url 64B over colmena-edge-codes|v1|<bridgePublicKey>|<ts>>"
}
```

Schema: [`schemas/pairing/codes-request.schema.json`](../schemas/pairing/codes-request.schema.json); example: [`examples/payloads/codes-request-claim-v1.json`](../examples/payloads/codes-request-claim-v1.json).

- **Validation of `bridgePublicKey`:** it MUST be the canonical base64url-without-padding spelling (43 characters) of exactly 32 bytes, per the strict rules of §3. Otherwise return `400`, problem code `INVALID_PUBLIC_KEY`. This applies to every request, including legacy ones that omit `capabilities`, and runs before any other check.
- **`ts` and `signature`:** required when `capabilities` contains `"claim-v1"`, and verified as §3.0 says (`400 INVALID_CLAIM`, `400 CLAIM_CLOCK_SKEW`, `401 INVALID_CLAIM_SIGNATURE`). Not required, and ignored, otherwise.
- **`capabilities`:** optional array of strings, max 8 entries of max 32 chars each. Unknown values are ignored. It is stored on the code row; for example `claim_v1 BOOLEAN NOT NULL DEFAULT FALSE` (implementer's choice).
- **Code collision:** check for a live row with the same code before saving and re-draw if one exists.
- **Response:** unchanged.

### 3.2 `POST /v1/edge/pair` (admin JWT, existing) and the ops-console variant `POST /v1/platform/.../bridges/pair`

Request: unchanged.

**If the consumed code has `claim-v1`:**

1. Create the `edge_bridge` row with `public_key = code.bridge_public_key`.
2. The bridge is in **pending-claim** state. Its `token_hash` must not correspond to any secret anyone knows: use a random unrecoverable hash or a nullable column. The implementer chooses, but no bearer token is usable until claimed.
3. Response `201`:

```json
{
  "bridgeId": "<uuid>",
  "deliveryMode": "CLAIM",
  "publicKeyFingerprint": "<first 8 bytes of SHA-256(raw 32-byte key), lowercase hex, 16 chars>",
  "label": "...",
  "createdCaseta": ..., "unboundCasetas": ...
}
```

**Fingerprint format.** On the wire `publicKeyFingerprint` is always 16 lowercase hex characters with no separator (`56475aa75463474c`). Every UI that shows it to a person (bridge dashboard, admin SPA, ops console) MUST display it as 4 groups of 4 lowercase hex characters separated by single spaces: `5647 5aa7 5463 474c`. The grouping is display only; it is never sent or compared in that form.

The response has **no** `token`, `tokenRotateAfter` or `cloudEndpoints`. The caseta-related fields are unchanged.

4. If another **non-revoked** `edge_bridge` row already has this `public_key`, return `409`, problem code `BRIDGE_KEY_IN_USE`. Use the repo's partial-unique-index + `DataIntegrityViolationException` → `Conflict(code)` pattern. Do not reveal the other row's tenant.

**If the code lacks `claim-v1` (legacy firmware):**

- Keep the current behaviour and response.
- Add `"deliveryMode": "ADMIT"`.
- Still persist `public_key` when the key is valid.

The legacy path stays only so bench units on old firmware can pair. Remove it in a later release.

### 3.3 `POST /v1/edge/claim` (NEW; anonymous on the edge filter chain; rate-limited)

Request:

```json
{ "publicKey": "<b64url 32B>", "ts": 1765200000, "signature": "<b64url 64B>" }
```

- `signingString = "colmena-edge-claim|v1|" + publicKey + "|" + ts`, UTF-8 bytes. `publicKey` is the exact (canonical) string sent; `ts` is Unix seconds in its canonical decimal text (§3 encoding rules).
- `signature = Ed25519.Sign(privateKey, signingString)`.

The server checks, in this order:

1. **Shape** (lengths, decoding and `ts`, per the encoding rules of §3). On failure return `400` `INVALID_CLAIM`.
2. **Clock:** `|now − ts| ≤ 300 s`. On failure return `400` `CLAIM_CLOCK_SKEW` with body field `serverTime` (Unix seconds), so the bridge can correct its offset and retry.
3. **Signature** verifies against `publicKey`. On failure return `401` `INVALID_CLAIM_SIGNATURE`.
4. **Lookup** of the bridge whose `public_key = publicKey`:
   - No such bridge, the bridge is revoked, or the key is only on unpaired code rows → `202` `{ "status": "PENDING" }`. The same response is used for every case, so the endpoint is not an oracle: the body is exactly `{ "status": "PENDING" }`, with no other field.
   - The bridge is in pending-claim state, **or** it was claimed less than 15 minutes ago and has not yet authenticated any other call (lost-response recovery) → mint a fresh token, replacing the hash. Use the existing token format `<bridgeId>.<secret>` with BCrypt as today. Mark the bridge claimed (store `claimed_at`), delete the code rows for this key, write audit `BRIDGE_CLAIMED`, and return `200`:

```json
{
  "status": "CLAIMED",
  "bridgeId": "<uuid>",
  "token": "<bridgeId>.<secret>",
  "tokenRotateAfter": "<ISO-8601>",
  "cloudEndpoints": { "events": "https://…", "commands": "https://…", "heartbeat": "https://…" },
  "fraccionamientoName": "…",
  "label": "…"
}
```

   `fraccionamientoName` is always present and non-empty (the bridge shows it so the installer can spot a wrong tenant, §6).
   - The bridge was already claimed more than 15 minutes ago, or has already authenticated → `409` `ALREADY_CLAIMED`. The bridge must be re-paired (revoke + new code).

**Error bodies** are problem details (RFC 9457) carrying the code in the `code` member, as everywhere else in the API; schema: [`schemas/pairing/claim-problem.schema.json`](../schemas/pairing/claim-problem.schema.json). `CLAIM_CLOCK_SKEW` MUST also carry `serverTime`, the server clock as a JSON integer of Unix seconds.

**Replay protection** comes from TLS plus the 300-second window. A replayed request inside that window can only re-deliver a token to whoever can already sign, so it is not a concern. The `colmena-edge-claim|v1|` prefix is distinct from the `/codes` prefix (§3.0), so a captured codes-v1 signature is never a valid claim and vice versa.

**Rate limits** (per Cloud Run instance, reusing the existing limiter pattern):

- 30 requests/min per client IP and 20 requests/min per `publicKey`.
- Above that, return `429` with `Retry-After` in delta-seconds (a non-negative integer, RFC 9110 §10.2.3), never an HTTP-date.

**Audit:**

- `BRIDGE_CLAIMED` on success, written in the bridge's tenant.
- Invalid signatures are not audited per request; log them at WARN with the IP.

### 3.4 First authenticated call

After a successful claim, the first successful bearer-authenticated call by that bridge (any of events, heartbeat, snapshot, guest-passes or the commands SSE) records `first_authenticated_at`, if that column is used. This closes the 15-minute re-delivery window early.

### 3.5 Rotate-token on a pending-claim bridge

`POST /v1/edge/bridges/{bridgeId}/rotate-token` (admin) and `POST /v1/platform/bridges/{bridgeId}/rotate-token` (ops console) on a bridge that is still in pending-claim state return `409`, problem code `BRIDGE_PENDING_CLAIM`. Rotating would hand a working token to the admin caller and bypass the key proof; the first token of a claim-v1 bridge comes only from `/claim`. Once the bridge has claimed, rotation works as before.

### 3.6 Problem codes introduced or used by claim-v1

| Status | Code | Endpoint(s) | Meaning |
|---|---|---|---|
| 400 | `INVALID_PUBLIC_KEY` | `/v1/edge/codes` | `bridgePublicKey` is not the canonical 43-character spelling of 32 bytes (§3, §3.1) |
| 400 | `INVALID_CLAIM` | `/v1/edge/claim`, claim-v1 `/v1/edge/codes` | Shape or encoding of `publicKey`, `ts` or `signature` (§3, §3.0, §3.3) |
| 400 | `CLAIM_CLOCK_SKEW` | `/v1/edge/claim`, claim-v1 `/v1/edge/codes` | `\|now − ts\| > 300 s`; body carries `serverTime` |
| 401 | `INVALID_CLAIM_SIGNATURE` | `/v1/edge/claim`, claim-v1 `/v1/edge/codes` | Signature does not verify against the key with that endpoint's prefix |
| 409 | `ALREADY_CLAIMED` | `/v1/edge/claim` | Claimed over 15 minutes ago or already authenticated; revoke and pair again |
| 409 | `BRIDGE_KEY_IN_USE` | `/v1/edge/pair`, ops-console pair | A non-revoked bridge already holds the key (§3.2) |
| 409 | `BRIDGE_PENDING_CLAIM` | rotate-token (admin and ops console) | The bridge has not claimed yet; nothing to rotate (§3.5) |
| 429 | — | `/v1/edge/claim` | Rate limit; `Retry-After` in delta-seconds |

## 4. Bridge (edged) behaviour

1. **Wizard mode, minting codes:** `POST /v1/edge/codes` sends `capabilities:["claim-v1"]` plus `ts` and the codes-v1 `signature` (§3.0), signed with the same keypair and the same clock offset as the claim poller. On `CLAIM_CLOCK_SKEW` it stores the offset from `serverTime` and retries; the offset is shared with the poller. It never logs the signed body.
2. **Claim poller:** while in wizard mode, poll `POST /v1/edge/claim` every 4 s with ±1 s jitter.
   - Sign with the bridge keypair, which wizard mode already loads.
   - On `CLAIM_CLOCK_SKEW`, store `offset = serverTime − localNow` and use `localNow + offset` for `ts` on later attempts.
   - On `429`, honour `Retry-After`.
   - On network errors, back off exponentially up to 30 s.
3. **On `200 CLAIMED`:**
   - Apply the existing endpoint pinning: every `cloudEndpoints` URL must match the scheme and host of `bootstrap.cloudBaseUrl`. On failure, log at ERROR, do not persist, and keep polling.
   - Then run the existing persist sequence: remove cache files → `SaveIdentity` → update mDNS → trigger exit.
   - Guard the sequence with `sync.Once` plus a mutex so it can run only once per process.
4. **Local HTTP API:**
   - **Remove `POST /admit` and the `/admit-token` page and its JS.** Any request to them returns `404`.
   - `GET /pair-code` and `GET /info` stay.
   - `/info` and the dashboard show the claim state: «Esperando vinculación en el panel» while polling, and «Vinculado a «<fraccionamientoName>» · reiniciando» after the claim.
   - The dashboard also shows `publicKeyFingerprint`, computed locally the same way as §3.2 and displayed in the grouped form (`5647 5aa7 5463 474c`), so the installer can compare it with what the admin shows.
5. **`POST /pair-code/regenerate`:**
   - Allow at most 1 regeneration every 60 s; otherwise return `429`.
   - Require `Content-Type: application/json`, so a browser must preflight it.
   - Replace `Access-Control-Allow-Origin: *` with no CORS header; the dashboard is same-origin.
6. **Code refresh:** codes still refresh every 13 minutes, but the poller authenticates by **key**, not by code. A pairing done with an older code is still claimed.

## 5. Admin SPA / ops console behaviour

**`deliveryMode: "CLAIM"`**

The success dialog replaces the «Copiar token / pegar en el puente» steps with:

- «Listo. El puente se conectará solo en unos segundos.»
- The bridge's `publicKeyFingerprint` in the grouped display form of §3.2 (`5647 5aa7 5463 474c`), so the installer can verify it matches the one on the bridge page.
- The bridge row then shows its live state. Poll or use the existing realtime mechanism until the bridge becomes ONLINE.
- No token is shown or copied anywhere.

**`deliveryMode: "ADMIT"` (legacy firmware)**

Keep the current steps, but:

- Remove the always-visible `<pre>` that leaks the token.
- Add a warning: «Este puente tiene firmware antiguo; actualízalo».

**`409 BRIDGE_KEY_IN_USE`**

Show: «Este puente ya está registrado. Revoca el registro anterior antes de vincularlo de nuevo.»

**`409 BRIDGE_PENDING_CLAIM`** (rotate-token)

Explain that the bridge has not connected yet and there is no token to rotate; if it never claims, revoke it and pair again.

## 6. Residual risk (documented, accepted for now)

A LAN attacker who also holds a legitimate admin account in another tenant can read the code from the bridge's local page and pair it first. Effects:

- The legitimate installer then gets `404`/`409` on `/pair`.
- The bridge dashboard shows the wrong fraccionamiento name.

The attack is detectable but not prevented. A later mitigation is a physical-presence factor or showing the code only off-LAN.

**Legacy-path key squatting (until `ADMIT` is removed).** §3.0 binds only claim-v1 codes to a key proof. Someone who knows a bridge's public key can still mint a legacy code (no `claim-v1`) for it, unsigned, and pair it in their own tenant on the `ADMIT` path. That yields a token for a bridge row the attacker controls, never the genuine bridge's identity: the genuine bridge's `/claim` looks only for a pending-claim bridge, and an `ADMIT` row never is one. Because §3.2 persists `public_key` on legacy pairs too, the squatting row makes the genuine pairing fail with `409 BRIDGE_KEY_IN_USE` (denial of service, detectable, cleared by revoking the squatting bridge from the ops console). Removing the legacy path closes it.

## 7. Out of scope (follow-ups)

- Signing every steady-state request with the bridge key (`X-Colmena-Signature`): specified in [bridge-request-signing.md](bridge-request-signing.md).
- Forcing a rotate-token of already-paired bridges after rollout.
- The guard tablet's local fallback (`POST /open` on the bridge's LAN API, [offline-semantics.md §6](offline-semantics.md#6-guard-override-during-outage)). It assumed the tablet held the bridge bearer token; under claim-v1 that token reaches only the bridge, and it MUST NOT be copied to a tablet or sent over the LAN. The fallback needs its own per-tablet credential, designed separately.
- Setup-wizard (colmena-edge-image) hardening is in the same wave but tracked separately:
  - a server-side allowlist for `cloudBaseUrl` in `/api/finalize`;
  - the exposure of `/api/hardware/test-fire`.
