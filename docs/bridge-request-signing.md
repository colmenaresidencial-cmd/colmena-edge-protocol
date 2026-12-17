# Bridge request signing v1: a leaked token alone cannot impersonate a bridge

Status: **normative design**, not implemented yet. Applies to
`colmena-backend` (staging), `colmena-edge` (main), this repo, and one audit
label in `colmena-platform` (staging). Builds on
[pairing-claim-v1.md](pairing-claim-v1.md) (key, encoding and `ts` rules,
§3 there) and [bridge-self-revoke.md](bridge-self-revoke.md) (the `401`
invariant and the token-liveness probe, §4.4 and §5.2 there). Closes the
follow-up "Signing every steady-state request with the bridge key" of
pairing-claim-v1 §7.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in
RFC 2119.

Test vectors: [`conformance/test-vectors/common/request-signing-v1.json`](../conformance/test-vectors/common/request-signing-v1.json) (§10).

## 1. Problem and goal

After pairing, a bridge authenticates every call to the cloud with one
bearer token, `<bridgeId>.<secret>` (BCrypt hash on `edge_bridge`). Whoever
copies that string can act as the bridge until it is rotated or revoked:

- subscribe to `GET /v1/edge/commands` and receive the site's commands,
  including `OPEN_AP` and **`TOKEN_ROTATE`, which carries the next token**,
  so a single leak survives a reactive rotation. The subscription also
  replaces the genuine bridge's stream on that instance
  (`SseCommandDispatcher.register` completes the previous emitter), so the
  real bridge stops receiving commands;
- pull `GET /v1/edge/snapshot` (access points, relay bindings) and
  `GET /v1/edge/guest-passes` (the site's guest-pass hashes);
- post forged `ACCESS_RESULT` / `DEVICE_HEALTH` events and heartbeats (fake
  audit trail, fake ONLINE status);
- inside the 24 h previous-token grace after a rotation, use the **old**
  token too.

The token can leak without the bridge being compromised: a log line, a
support bundle, a backup of `identity.json`, a debugging proxy, a
cloud-side mistake (request logging of headers). Since claim-v1 every new
bridge also holds an Ed25519 private key (`bridge.key`), and its public key
is on the row (`edge_bridge.public_key`). The key never leaves the bridge.

**Goal.** After pairing, every bridge → cloud request carries the bearer
token **and** an Ed25519 signature by the bridge's key over the request, so
that the token alone is useless once the bridge has started signing.

Non-goals: protecting against someone who holds **both** the token and the
key (a full disk image of the bridge: same blast radius as today, cured by
revoking the row); confidentiality or integrity of cloud → bridge responses
(TLS and endpoint pinning already cover them); hardware-bound keys
(self-revoke follow-up F3).

## 2. What exists today (findings)

References are to the remote base branches at the time of writing:
`colmena-edge` `origin/main` (d08ed5f), `colmena-backend` `origin/staging`
(d1f1fa55), this repo `origin/main` (d5ed51b).

### 2.1 Every bridge → cloud call

All calls go through `internal/cloudclient` in normal mode, to
`baseURL + <constant path>` where `baseURL` is `scheme://host` derived from
the `events` endpoint (`cmd/edged/main.go` `deriveCloudBaseURL`). No call
uses a query string today; `X-Colmena-Bridge-Id` is a diagnostic header.

| Call | Method, path | Body | Where in edged | Cadence per bridge | Backend controller | Auth today |
|---|---|---|---|---|---|---|
| Command stream | `GET /v1/edge/commands` (SSE) | none | `client.go` `SubscribeCommands` | on every (re)connect: backoff 1 s → 30 s, the 90 s read watchdog, and Cloud Run's request timeout (`--timeout=3600s`) → at least ~1/h | `EdgeCommandsController` | `authenticate` (archived tenant still served: it carries the WIPE) |
| Config snapshot | `GET /v1/edge/snapshot` | none | `client.go` `FetchSnapshot` | after every successful subscribe | `EdgeSnapshotController` | `admit` |
| Guest-pass list | `GET /v1/edge/guest-passes` (`If-None-Match`) | none | `guestpasses.go` | every 60 s (`DefaultGuestPassPullEvery`), on every reconnect and on `GUEST_PASSES_SYNC` hints (2 s debounce) | `EdgeGuestPassesController` | `admit` |
| Events | `POST /v1/edge/events` | JSON, one event per request | `client.go` `PublishEvent` | `DEVICE_HEALTH` every 60 s (`--health-tick`), every access event, the buffer drain (every 5 s, up to 100 events, only while the buffer is not empty), the pass-use outbox (every 5 min) | `EdgeEventsController` | `admit`; `@RequestBody @Valid` binds before auth |
| Heartbeat | `POST /v1/edge/heartbeat` | JSON | `selfrevoke.go` `probeHeartbeat` (only as the self-revoke token-liveness probe) | rare | `EdgeHeartbeatController` | `admit`; body binds before auth |
| Self-revoke | `POST /v1/edge/self/revoke` | JSON, carries its own body signature | `selfrevoke.go` | once per wipe | `EdgeSelfRevokeController` | `authenticate` + body signature |

Not bridge → cloud bearer calls: `POST /v1/edge/codes` and
`POST /v1/edge/claim` (wizard mode, anonymous, already signed over their
own strings), `GET /v1/edge/probe` (setup wizard, anonymous). There is no
WebSocket, no command acknowledgement endpoint (acks are events) and **no
bridge-initiated rotate-token call**: rotation is cloud-initiated, the new
token arrives as a `TOKEN_ROTATE` command on the stream and edged restarts
with it (`cmd/edged/main.go` `OnTokenRotate`).

**Steady-state load:** about 2 signed requests per minute per bridge
(health event + guest-pass pull), plus bursts from gate activity. 500
bridges ≈ 1 000 requests/min ≈ 17 requests/s fleet-wide.

### 2.2 Backend authentication

- `BridgeAuthenticator.authenticate(header)`: parse the bearer →
  `findById` → refuse `claimPending` → BCrypt against `token_hash`, or
  `previous_token_hash` inside `EDGE_BRIDGE_PREVIOUS_TOKEN_GRACE` (24 h) →
  stamp `first_authenticated_at`. `admit()` adds `403 TENANT_ARCHIVED`.
  Controllers call it themselves; a failure is an empty `401`.
- `edgeBridgeSecurityChain` (`shared/shared-security/.../SecurityConfig.kt`,
  `@Order(2)`) claims an explicit path list without an OAuth2 resource
  server; CSRF off, CORS default, `permitAll`.
- Ed25519 verification exists: port `BridgeSignatureVerifier`, adapter
  `JdkEd25519SignatureVerifier`, `BridgePublicKey` parsing (claim-v1).
- `edge_bridge.public_key` is `NOT NULL` for claim-v1 rows and for `ADMIT`
  rows paired since claim-v1 (the key is persisted when valid); it is
  `NULL` for rows paired before claim-v1.

### 2.3 Clock handling in edged

- Wizard mode: `wizard.SigningClock` (shared by `/codes` and `/claim`),
  `offset = serverTime − localNow` learned from `CLAIM_CLOCK_SKEW`, `ts`
  clamped to `[1, 2^53 − 1]` so a board without an RTC that boots at the
  epoch still earns a correctable skew answer.
- Normal mode: only the self-revoke has a skew offset (local to the call).
  CM4 boards have no RTC; edged starts before NTP has synced.

### 2.4 The self-wipe on repeated `401`

`runCommandLoop` (`internal/core/daemon.go`) counts **consecutive** `401`s
on the command subscription (`core.ErrUnauthorized`); at 5
(`SelfHealAuthFailThreshold`) it runs `decommission(TriggerAuthRejected)`,
which purges the cache, deletes `identity.json` **and the key**, and
restarts into wizard mode. Any other status does not count. The self-revoke
(bridge-self-revoke §4.4) also relies on "`401` = the token is not
accepted", confirmed by the heartbeat probe. **This invariant MUST survive
request signing**, otherwise a signing bug, a clock problem or a downgrade
would wipe a healthy bridge (§5.7).

### 2.5 Proxy, Cloud Run and the request URI

- TLS terminates at Cloud Run's front end; the container speaks plain HTTP.
- `server.forward-headers-strategy: none`; `TrustedForwardedHeaderFilter`
  (shared-web) **drops** `X-Forwarded-Prefix`/`-Host`/`-Port`/`Forwarded`,
  so `HttpServletRequest.getRequestURI()` is never rewritten by a header.
  `Host` is not used by any bridge endpoint.
- Tested for this design:
  - Embedded Tomcat 10.1.48 (the backend's version) echoing
    `getRequestURI()` / `getQueryString()` against Go's `net/http` client:
    for every case Go's `req.URL.RequestURI()` equals
    `getRequestURI() + ("?" + getQueryString() when non-null)` byte for byte,
    including `?kind=a+b%2Bc&since=2026-12-09T18%3A30%3A00Z` and
    `?b=2&a=1` (raw, undecoded, unsorted). `getRequestURI()` stays raw for
    non-canonical paths (`/v1/edge/%65vents`, `/v1/edge//events`,
    `/v1/edge/./events`, `/v1/edge/events;x=1`) while the servlet path is
    normalised; a trailing `?` gives a non-null empty query string.
  - Against `api-stg.colmena-app.com` (Cloud Run): `/v1/edge//probe` and
    `/v1/edge/probe;x=1` → `400` (Spring Security's firewall: the front end
    forwarded them raw), `/v1/edge/./probe` → `302`, `/v1/edge/%70robe` →
    `200`, `/v1/edge/probe?b=2&a=1` → `200`.
  - Against the same host, `GET /v1/edge/probe`, `GET /v1/edge/snapshot` and
    `GET /v1/edge/commands` (both with a dead token) answer identically
    (`200`, `401`, `401`) with and without the three new headers: today's
    backend ignores them.
- Conclusion: the verifier uses the **raw** request URI and query string;
  the sender restricts itself to a grammar (§4.3) that no proxy on the path
  has a reason to rewrite. Paths outside the grammar never reach a handler
  in practice and are rejected anyway.

### 2.6 Token rotation grace

`RotateBridgeTokenService` (`BridgeLifecycleServices.kt`) keeps the previous hash for 24 h
(`EDGE_BRIDGE_PREVIOUS_TOKEN_GRACE`) so a bridge that was offline during
the rotation can still connect and receive the `TOKEN_ROTATE`. Under this
design both tokens still authenticate during the grace, but on a bridge
that signs, neither works without the key (§8).

## 3. Design overview

1. Every bearer-authenticated bridge → cloud request carries three headers:
   `X-Colmena-Timestamp`, `X-Colmena-Nonce`, `X-Colmena-Signature`, an
   Ed25519 signature over a domain-separated canonical string that binds
   the method, the request target, the bridge id, the time, the nonce and
   the SHA-256 of the body (§4).
2. The cloud verifies the signature **after** the bearer check, against the
   key on the row, inside a ±90 s window, and burns the nonce in a
   Postgres-backed store (§5).
3. **No downgrade.** The first valid signed request of a row records
   `edge_bridge.request_signing_since`; from then on that row's unsigned
   requests are refused. Rows without a key (`public_key IS NULL`, pre
   claim-v1) stay token-only and need a re-pair (§6).
4. All signature failures are `403` problems, never `401`: `401` keeps
   meaning "this token is not accepted", so no signature failure can count
   toward the self-wipe (§5.6, §5.7).
5. Backend first; old firmware keeps working unchanged; new firmware works
   against an old backend because unknown headers are ignored (§7).

## 4. Wire contract

### 4.1 Scope

These endpoints, and every bearer-authenticated bridge endpoint added later,
are **signed endpoints**:

| Endpoint | Signed request |
|---|---|
| `GET /v1/edge/commands` | the opening request only (see §4.6) |
| `GET /v1/edge/snapshot` | yes |
| `GET /v1/edge/guest-passes` | yes |
| `GET /v1/edge/resident-credentials` | yes |
| `POST /v1/edge/events` | yes |
| `POST /v1/edge/heartbeat` | yes |
| `POST /v1/edge/self/revoke` | yes; the body signature of bridge-self-revoke §4.2 is kept and still verified |

Not signed with these headers: `/v1/edge/codes`, `/v1/edge/claim` (they
have no token and sign their own strings) and `/v1/edge/probe`.

### 4.2 Headers

```
Authorization:        Bearer <bridgeId>.<secret>
X-Colmena-Timestamp:  1765200000
X-Colmena-Nonce:      AAECAwQFBgcICQoLDA0ODw
X-Colmena-Signature:  <86 chars>
```

| Header | Rules |
|---|---|
| `X-Colmena-Timestamp` | Unix seconds, canonical decimal text: ASCII digits only, no sign, no leading zero, no fraction, exponent, separator or whitespace inside the value; 1 ≤ value ≤ 2^53 − 1 (pairing-claim-v1 §3 rules for `ts`). The verifier parses it to an integer and rebuilds the text with `Long.toString`, so only the canonical spelling can verify. |
| `X-Colmena-Nonce` | Exactly **16 bytes (128 bits) from a CSPRNG**, base64url without padding: exactly 22 characters, canonical (no `=`, no `+`/`/`, zero trailing bits; re-encode-and-compare check as in pairing-claim-v1 §3). A fresh nonce for **every attempt**, retries included. |
| `X-Colmena-Signature` | Ed25519 signature, base64url without padding, exactly 86 characters / 64 bytes, canonical as above. |

Each header MUST appear at most once. A header counts as **present** as
soon as its field appears, even with an empty value (an empty value is
malformed, never "absent"), so blanking a header cannot turn a signed
request into an unsigned one. Leading and trailing whitespace
around a value (HTTP OWS) is ignored; anything else outside these rules is
malformed. Header names are case-insensitive as always in HTTP.

`X-Colmena-Bridge-Id` stays a diagnostic header; it is not signed and never
used for verification.

### 4.3 Canonical request string

```
requestSigningString =
    "colmena-edge-req|v1|" + METHOD + "|" + requestTarget + "|" + bridgeId
    + "|" + ts + "|" + nonce + "|" + bodySha256
```

UTF-8 bytes; `X-Colmena-Signature = Ed25519.Sign(bridgePrivateKey, requestSigningString)`.

- **`METHOD`**: the HTTP method exactly as on the request line, uppercase
  ASCII letters (`GET`, `POST`).
- **`requestTarget`**: the origin-form request target **exactly as sent**:
  the path, then, only if there is a query, `?` and the query. Never
  decoded, re-encoded, normalised or sorted. Senders MUST only send targets
  in this grammar, and verifiers MUST reject any other target with
  `INVALID_REQUEST_SIGNATURE`:
  - path: `/` followed by one or more segments separated by `/`; each
    segment is one or more of `A-Z a-z 0-9 - . _ ~` and is neither `.` nor
    `..`; no empty segment (`//`), no trailing `/`, no `%`, no `;`;
  - query (optional): non-empty; characters from RFC 3986 `query` where
    every percent-encoding uses **uppercase** hex (`%3A`, not `%3a`), and
    never `|` (it is the field separator; it must travel as `%7C`, which
    Go's `url.Values.Encode` already does). An empty query (a bare
    trailing `?`) is forbidden, because a proxy may drop it.
  - Go: `req.URL.RequestURI()` of a URL built from a constant path plus
    `url.Values.Encode()` is in the grammar. Server:
    `request.getRequestURI() + (request.getQueryString()?.let { "?$it" } ?: "")`
    on the request as the servlet container hands it over (§2.5).
- **`bridgeId`**: the lowercase canonical UUID of the bridge. The signer
  takes the part of its token before the first `.`, lowercased (as the
  self-revoke does); the **verifier MUST use the authenticated row's id**
  (`bridge.id.value`), never a header or the body. The id binds a captured
  signature to one row.
- **`ts`** and **`nonce`**: the header values (canonical forms, §4.2).
- **`bodySha256`**: SHA-256 of the request body bytes **exactly as sent on
  the wire** (after any `Content-Encoding`, before any decoding by the
  server; chunked transfer coding removed), base64url without padding (43
  characters). A request without a body (every `GET` today) uses the hash
  of the empty string, `47DEQpj8HBSa-_TImW-5JCeuQeRkm5NMpJWZG3hSuFU`.
  edged does not compress request bodies.

**Domain separation.** The prefix `colmena-edge-req|v1|` differs from
`colmena-edge-claim|v1|`, `colmena-edge-codes|v1|` and
`colmena-edge-revoke|v1|`, and the field count differs too, so no claim,
codes or self-revoke signature ever verifies as a request signature and
vice versa. Vector `cross-domain-claim-signature` (§10) locks this in.

**Unambiguity.** `METHOD` is letters only, `requestTarget` cannot contain
`|` (grammar), the UUID, `ts`, nonce and hash cannot contain `|`. So the
string splits into exactly one tuple.

**Not signed, on purpose:**

- `Host`: the bridge reaches one service under its custom hostname, Cloud
  Run routes on `Host`, and the token only exists in one environment's
  database, so a request cannot be replayed into another environment.
  Signing `Host` would only add a way to break (custom domain vs `run.app`
  URL).
- `Content-Type`, `Accept`, `If-None-Match` and other headers: the body
  hash covers the payload, and the headers that remain only change how the
  cloud answers the same bridge.
- The bearer token itself: the token and the signature are two independent
  factors; binding the signature to the bridge id (not the token) keeps
  signatures valid across a rotation, during the 24 h grace (§8).

### 4.4 Example

Vector `valid-get-no-body` (key seed `000102…1f`, public key
`A6EHv_POEL4dcN0Y50vAmWfk1jCbpQ1fHdyGZBJVMbg`):

```
GET /v1/edge/snapshot
Authorization: Bearer 6f1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d.<secret>
X-Colmena-Timestamp: 1765200000
X-Colmena-Nonce: AAECAwQFBgcICQoLDA0ODw
X-Colmena-Signature: yrOQ9x5PiwzFduvShc61bfJCdMJlX5RC2U9nLH-qQKyt0MhxKY1YouHqprPe-82an0MyCOAnGeRpksJWBUL0Cw

signingString:
colmena-edge-req|v1|GET|/v1/edge/snapshot|6f1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d|1765200000|AAECAwQFBgcICQoLDA0ODw|47DEQpj8HBSa-_TImW-5JCeuQeRkm5NMpJWZG3hSuFU
```

### 4.5 Clock window: ±90 seconds

The verifier accepts `|serverNow − ts| ≤ 90 s` (inclusive), whole seconds.

Why 90 s:

- **It is not the replay defence**; the nonce store is (§5.4). The window
  bounds how long a nonce must be remembered (`ts + 90 s`), so a smaller
  window means a smaller store and a shorter exposure if the store is ever
  lost (§5.4).
- A legitimate request is signed just before it is sent. edged's longest
  request-side budget is 30 s (the POST client's timeout and the SSE
  client's `ResponseHeaderTimeout`), so even a request queued behind a slow
  TLS handshake reaches the cloud less than 30 s after signing. The other
  60 s absorb clock drift between NTP syncs and between Cloud Run instances,
  which is normally well under a second.
- A bridge whose clock is really wrong (a CM4 without RTC before NTP)
  does not need a wide window: it gets `REQUEST_CLOCK_SKEW` with
  `serverTime` and corrects itself on the next attempt (§5.6), as claim-v1
  already does.
- claim-v1 and self-revoke keep 300 s: they have no nonce, so their window
  is their only freshness bound and they run in wizard mode, before NTP.

### 4.6 Long-lived streams

`GET /v1/edge/commands` is a server-sent-events stream. Only the **opening
request** is signed and verified. Keepalives and command frames are
cloud → bridge and are not signed by this design (TLS + endpoint pinning
cover them). Every reconnect is a new request with a new `ts` and nonce.
A stream accepted before `request_signing_since` was set may keep running;
the flag applies to the next request, **but it MUST NOT receive commands
once the flag is set**:

- The SSE registry records, per stream, whether its opening request was
  verified (signed) or token-only.
- Commands are delivered by whichever instance holds a stream for the
  bridge (`DurableEdgeCommandDispatcher` claims queued commands for every
  bridge connected to the instance), so a token-only stream on instance B
  and the genuine signed stream on instance A **compete** for the same
  queued commands: without a check, the token-only stream could take an
  `OPEN_AP` (the gate then does not open) or a `TOKEN_ROTATE`.
- Before claiming commands for a bridge whose local stream was opened
  token-only (fast path and poll), the delivering instance MUST read the
  row's `request_signing_since` (one indexed query per poll for the set of
  such bridges, only for rows with a `public_key`; the set is empty once
  the fleet signs). If it is set, the instance completes that emitter and
  claims nothing for it; the commands stay `PENDING` for the signed stream.
- The instance that sets the flag also completes any token-only emitter it
  holds for that bridge right away.

Streams of rows without a key (`public_key IS NULL`) are token-only by
definition and unaffected.

## 5. Server behaviour

### 5.1 Enforcement state per row

| `public_key` | `request_signing_since` | Request without the 3 headers | Request with the 3 headers |
|---|---|---|---|
| `NULL` (pre claim-v1 row) | — | accepted (token-only) | headers **ignored**, accepted token-only; flag never set (nothing to verify against). Logged at DEBUG |
| not `NULL` | `NULL` (not yet signing) | accepted (token-only, the legacy window) | **verified** (§5.2); on success the flag is set |
| not `NULL` | set | `403 SIGNATURE_REQUIRED` | verified (§5.2) |

Rules:

- **Present ⇒ verified.** If any of the three headers is present on a row
  with a key, the request is verified; a failure is never downgraded to a
  token-only success. Otherwise new firmware with a signing bug would
  silently run unprotected and never set the flag.
- **Partial set** (one or two of the three headers) →
  `403 INVALID_REQUEST_SIGNATURE`.
- **Setting the flag**: after the first fully verified request (all of
  §5.2 passed, nonce burned), run
  `UPDATE edge_bridge SET request_signing_since = :now WHERE id = :id AND request_signing_since IS NULL`;
  if one row changed, write audit `BRIDGE_REQUEST_SIGNING_ENABLED` (INFO,
  `actor(null)`, about the fraccionamiento, target `("EdgeBridge", id)`,
  metadata `actor: "EDGE_BRIDGE"`, `publicKeyFingerprint`). Only a signed
  request can set it, so a token-only attacker can neither set it nor
  prevent it.
- **The flag is never cleared by the system.** Rotate-token keeps it (the
  key does not change). A re-pair creates a new row (flag `NULL`, set again
  by the first signed request). Rolling a bridge back to firmware that
  cannot sign is the only reason to clear it; that is a manual, audited
  operator action (§11 follow-up R2).

### 5.2 Verification order

For every signed endpoint (§4.1), in this order:

1. **Body bound.** The raw body is read and cached before anything else
   (it must be hashed before Jackson consumes it). Larger than **1 MiB** →
   `413` (no problem code). This is a transport limit, not an oracle.
2. **Bearer**, exactly as today (`BridgeAuthenticator`, including
   `claimPending` and the 24 h grace) → empty `401` on failure, never
   saying which step failed. The endpoints that bind a JSON body before
   authenticating (`/events`, `/heartbeat`) keep doing so; their `400` for
   an invalid body is unchanged.
3. **Enforcement state** (§5.1): `public_key NULL` → skip to 8 (headers
   ignored); no headers and flag `NULL` → skip to 8; no headers and flag
   set → `403 SIGNATURE_REQUIRED`; partial set → `403 INVALID_REQUEST_SIGNATURE`.
4. **Shape**: each header present once and canonical (§4.2); the request
   target in the grammar (§4.3) → otherwise `403 INVALID_REQUEST_SIGNATURE`.
5. **Clock**: `|now − ts| ≤ 90 s` → otherwise `403 REQUEST_CLOCK_SKEW` with
   `serverTime`.
6. **Signature** over `requestSigningString` rebuilt from the request
   (method, raw target, **the row's id**, canonical `ts`, nonce, SHA-256 of
   the cached body) against the row's `public_key`, with the existing
   `BridgeSignatureVerifier` → otherwise `403 INVALID_REQUEST_SIGNATURE`.
7. **Nonce**: burn `(bridgeId, nonce)` in the nonce store (§5.4); already
   present → `403 REPLAYED_NONCE`. Then set the flag if it was `NULL`
   (§5.1).
8. **Then** what the endpoint did after authentication before this
   change: `admit()`'s `403 TENANT_ARCHIVED` check, stamping
   `first_authenticated_at` (moved here, after the signature, so a
   token-only caller of a signing row cannot close the claim-v1 re-delivery
   window), the self-revoke's body checks, the business logic.

The nonce is burned only after the signature verified, so unauthenticated
or forged traffic never writes to the store. A request that later fails in
the business logic (a `400`, a `500`) has still burned its nonce; the
bridge retries with a new one.

### 5.3 Problem responses

RFC 9457 problem details, `application/problem+json`, with the code in
`code`, same shape as claim-v1 (`ProblemDetailsFactory`):

| Status | `code` | When | Extra members |
|---|---|---|---|
| 403 | `SIGNATURE_REQUIRED` | The row signs (`request_signing_since` set) and the request has none of the three headers | — |
| 403 | `INVALID_REQUEST_SIGNATURE` | Partial header set, duplicate or malformed header, target outside the grammar, or the signature does not verify | — |
| 403 | `REQUEST_CLOCK_SKEW` | `\|now − ts\| > 90 s` | `serverTime`: the server clock, JSON integer, Unix seconds |
| 403 | `REPLAYED_NONCE` | `(bridgeId, nonce)` already burned | — |
| 401 | — (empty body, unchanged) | The bearer token is not accepted | — |
| 413 | — | Body over 1 MiB | — |

**Why 403 and not 401.** These failures happen after the token has been
accepted. Every edged version reads `401` as "the token is dead": the
command loop self-wipes after 5 of them (§2.4) and the self-revoke reports
`ALREADY_REVOKED` when its heartbeat probe gets one. Answering a signature
problem with `401` would let a clock problem, a signing bug, a key file
mismatch or a firmware rollback wipe a healthy bridge and leave its row
alive in the cloud. With `403`, **every firmware already in the field**
treats these as non-auth errors and retries; nothing has to parse a code to
stay safe. Same reasoning as `403 INVALID_SELF_REVOKE_SIGNATURE`
(bridge-self-revoke §4.3). The difference between `401` and these `403`s
tells a caller that the token is valid; whoever can see the difference
already holds the token, so this is not a new oracle.

`serverTime` is not secret and is only returned to a caller that holds a
valid token.

**SSE endpoint.** `GET /v1/edge/commands` is mapped with
`produces = text/event-stream`, and edged sends `Accept: text/event-stream`.
The `403` problem MUST still be returned as `application/problem+json`
(write it directly to the response, or relax the mapping), never turned
into a `406` or a `500` by content negotiation. Tested explicitly (§11).

Invalid signatures are not audited per request (same policy as claim-v1 and
self-revoke); log them at WARN with bridge id, endpoint and code, rate
limited per bridge. Never log the signature, the nonce, the body or the
token.

### 5.4 Nonce store: Postgres, `UNLOGGED`

**Decision.** One Postgres table shared by all Cloud Run instances:

```sql
CREATE UNLOGGED TABLE edge_request_nonce (
    bridge_id  UUID        NOT NULL,
    nonce      TEXT        NOT NULL,   -- canonical 22-char base64url
    expires_at TIMESTAMPTZ NOT NULL,   -- ts + 90 s (from the signed ts)
    PRIMARY KEY (bridge_id, nonce)
);
CREATE INDEX ix_edge_request_nonce_expires_at ON edge_request_nonce (expires_at);
```

- Burn: `INSERT INTO edge_request_nonce (bridge_id, nonce, expires_at) VALUES (?, ?, ?) ON CONFLICT DO NOTHING`;
  affected rows `0` → `REPLAYED_NONCE`. Autocommit, outside any business
  transaction, so it is never rolled back with one.
- `expires_at = ts + 90 s`, computed from the **signed** `ts`, not from the
  arrival time: a request is acceptable exactly while
  `now ≤ ts + 90 s`, so its nonce must be remembered exactly that long.
  After that the clock check rejects any replay.
- Cleanup: every 60 s, `DELETE FROM edge_request_nonce WHERE expires_at < now() - interval '30 seconds'`
  (the margin covers clock differences between instances). Idempotent, so
  it needs no ShedLock and is harmless on old revisions.
- No foreign key: rows of a deleted bridge expire on their own within
  3 minutes.

**Why shared and not per-instance.** The valuable replay is the opening of
the command stream: a replayed `GET /v1/edge/commands` receives the
bridge's commands, **including the next `TOKEN_ROTATE`**, and evicts the
genuine bridge's stream on the same instance (on another instance the two
streams compete for the queued commands, §4.6). Cloud Run runs more than one instance whenever it
scales, and a per-instance cache would let a replay sent to another
instance through. The scenario this design is about, a signed request
captured from a log, a proxy or a backup rather than a TLS break, is
exactly the one where the attacker can choose the moment and retry.

**Cost.** One primary-key insert per signed request, about 2 per minute per
bridge (§2.1), and a tiny table: at most ~3 minutes of requests (≈ 6 rows
per bridge). This is of the same order as the per-request
`findById` that every bridge call already does, and much cheaper than the
BCrypt compare every call already pays. `UNLOGGED` skips the WAL, which
makes the insert and the cleanup nearly free.

**Accepted loss.** An unlogged table is truncated after a Postgres crash
and is not replicated to an HA standby, so a crash or a failover forgets
the nonces of the last ≤ 3 minutes. Replaying one of those requests would
still need a captured signed request from those same minutes. Accepted.

Rejected alternatives: per-instance in-memory caches (above); a per-bridge
monotonic counter or "ts must increase" on the row (edged sends concurrent
requests — stream, health event, guest-pass pull — so ordering would
reject legitimate traffic, and it would be one contended row update per
request); Redis/Memorystore (new infrastructure and a monthly cost for a
table this small).

### 5.5 Request reconstruction behind Cloud Run

- Use `request.getRequestURI()` and `request.getQueryString()` of the
  request as the servlet container hands it over: raw, undecoded, and not
  affected by `X-Forwarded-Prefix` (dropped by `TrustedForwardedHeaderFilter`,
  §2.5). Never `getServletPath()`, `getPathInfo()`,
  `UrlPathHelper.getPathWithinApplication()` or a decoded `URI`.
- The method is `request.getMethod()`.
- The body is the cached raw bytes (§5.2 step 1); the caching wrapper MUST
  run for the signed paths only, on the `REQUEST` dispatch (not on the
  async re-dispatch of the SSE stream).
- The caching filter MUST select the signed paths with the same
  **normalised** path the dispatcher uses to pick the controller (the
  security chain's request matcher), never by comparing the raw URI: a
  raw `/v1/edge/%65vents` reaches `EdgeEventsController` (§2.5) and must
  not skip the filter and its 1 MiB cap. The authenticator MUST fail closed
  when a signed endpoint has no cached body: reject the request (`500`, or
  `403 INVALID_REQUEST_SIGNATURE` when the headers are present), never
  hash it as the empty body. Signature verification itself still uses the
  raw target, so such a target is rejected at step 4 whenever the headers
  are present.
- A STG smoke test with a real signed request through Cloud Run's front
  end, including one with a query string, is part of the backend rollout
  (§11).

### 5.6 What the bridge does with each answer

| Answer | edged MUST | Counts toward the self-wipe streak? |
|---|---|---|
| `2xx`, `304` | proceed | resets it (subscription success, as today) |
| `401` | as today (the token is dead; the command loop counts it) | yes, unchanged |
| `403 REQUEST_CLOCK_SKEW` | set the shared offset `offset = serverTime − localNow` (§6.2), re-sign with a **new nonce** and retry **once immediately**; if that fails too, fall back to the call's normal backoff. Without a valid `serverTime` (missing, not an integer, outside `[1, 2^53 − 1]`), keep the offset unchanged and use the normal backoff | no; resets it (the token was accepted) |
| `403 REPLAYED_NONCE` | retry once immediately with a new nonce (it can only come from a transport-level retry that re-sent the same headers, or a broken RNG); then normal backoff; log WARN | no; resets it |
| `403 INVALID_REQUEST_SIGNATURE` | normal backoff of that call (SSE: 1 s → 30 s); log ERROR at most once per 10 min ("signature rejected: key file does not match the paired key, or signing bug") | no; resets it |
| `403 SIGNATURE_REQUIRED` | same as `INVALID_REQUEST_SIGNATURE`; log ERROR ("this bridge must sign; signing key missing or unreadable") | no; resets it |
| `403` without one of these codes (e.g. `TENANT_ARCHIVED`) | as today | no |

**Never wipe on a signature answer.** None of the `403`s above may trigger
`decommission`, delete `identity.json` or the key, or be reported by the
self-revoke as `ALREADY_REVOKED`. A bridge that keeps getting
`INVALID_REQUEST_SIGNATURE` stays paired and offline, which is visible
(«Sin conexión») and recoverable: fix the key file, or the admin revokes
the row, the token dies, the next `401`s run the normal self-wipe and the
unit can be paired again. This is the opposite failure mode from a wipe
loop on purpose.

The "resets the streak" entries are a SHOULD: a `403` with one of the four
codes proves the token was accepted at step 2. A captive portal faking such
a body could at worst delay a self-wipe, never cause one.

### 5.7 Why the self-wipe cannot be triggered by signing

- The cloud answers `401` only in step 2 (bearer), which this design does
  not change. Every signature failure is a `403` (§5.3).
- edged's self-wipe counts only `401` (`core.ErrUnauthorized`), and only on
  the subscription. Old firmware therefore never wipes on a signature
  answer even though it cannot read the codes, and new firmware MUST keep
  mapping only `401` to `ErrUnauthorized`.
- The self-revoke liveness probe (`POST /v1/edge/heartbeat`) is signed by
  new firmware like any other call; if it gets one of the `403`s, the
  self-revoke outcome is `FAILED` (bridge-self-revoke §5.2: "anything else"),
  never `ALREADY_REVOKED`.

## 6. Bridge (edged) behaviour

### 6.1 Signing

- Normal mode loads the keypair read-only at start (it already does, for
  the self-revoke) and passes it to the cloud client as its request
  signer. With no usable key, edged sends unsigned requests (they work only
  on rows that never signed) and logs one ERROR at start
  ("request signing disabled: no bridge key").
- Every request of §4.1 is signed in one place in `internal/cloudclient`
  (the successor of `applyAuth`), per attempt:
  `ts = signingClock.Unix()`; 16 bytes from `crypto/rand` (a read error
  aborts the request; never fall back to a weaker source);
  `bodySha256` over the exact bytes handed to `http.NewRequest`;
  `requestTarget = req.URL.RequestURI()`; `bridgeId` from the token.
- The body is always held as a `[]byte` before the request is built (all
  bodies are small JSON), so the hash and the sent bytes are the same.
- No query parameter is used today; any future one MUST be built with
  `url.Values.Encode()` (sorted, uppercase percent-encoding, `|` → `%7C`)
  so it falls inside the grammar.
- The SSE subscription signs its opening `GET`; reconnects re-sign.
- Never log the signature, the nonce, the signing string, the body or the
  token.

### 6.2 One signing clock

Move `wizard.SigningClock` to a shared internal package and use **one
instance per process** for every signed call in normal mode: request
headers and the self-revoke body `ts`. It starts at offset 0 and is
corrected by `REQUEST_CLOCK_SKEW` (and `SELF_REVOKE_CLOCK_SKEW`) with
`offset = serverTime − localNow`. The `ts` stays clamped to
`[1, 2^53 − 1]`, so a board that boots at the epoch earns a correctable
`REQUEST_CLOCK_SKEW` and not a shape error. When NTP later steps the local
clock, the stale offset produces one more `REQUEST_CLOCK_SKEW`, which
corrects it again; nothing else is needed. The offset is not persisted.

### 6.3 Typed errors

`cloudclient` maps the four `403` codes (§5.3) to a new sentinel
`core.ErrRequestSignatureRejected` wrapping the code; only `401` stays
`core.ErrUnauthorized`. `SubscribeCommands` reads the problem body on a
non-`200` (today it does not) to tell them apart. The daemon's command loop
never counts `ErrRequestSignatureRejected` toward
`SelfHealAuthFailThreshold` and resets the streak on it. The skew and
replay retries of §5.6 live inside the client, so the daemon sees at most
one error per logical call.

## 7. Compatibility and rollout

| Firmware \ Backend | Old backend (today) | New backend |
|---|---|---|
| **Old firmware** (unsigned) | unchanged | row flag stays `NULL` → token-only, unchanged |
| **New firmware** (signs) | headers ignored (verified on STG, §2.5) → works token-only | first signed request sets the flag → token alone is useless from then on |
| **New firmware rolled back to old** after the flag was set | — | `403 SIGNATURE_REQUIRED` on every call, bridge offline, **not wiped** (old firmware does not count `403`); an operator clears the flag (§5.1) or the bridge is upgraded again |

- **Rollout order:** this protocol PR, then the backend (staging →
  validate with the STG smoke test → main), then edged in the next image.
  Firmware may also ship first; it then runs token-only until the backend
  arrives, and the first signed request after the backend deploy sets the
  flag.
- **Legacy rows** (`public_key IS NULL`, paired before claim-v1) stay
  token-only forever. They must be re-paired (revoke + new code with
  claim-v1 firmware) to get request signing. Listed in §12 (R1). A query
  for the inventory:
  `SELECT id, fraccionamiento_id, label FROM edge_bridge WHERE public_key IS NULL;`
- **Rows paired on the `ADMIT` path since claim-v1** have a key (the one
  the bridge sent with its code) and sign like claim-v1 rows.
- **Backend rollback** to a revision without this change silently returns
  every row to token-only (unknown headers are ignored again) while it
  runs; the column, the flags and the nonce table survive, and enforcement
  resumes on the next deploy. The migration is therefore additive only (a
  nullable column and a new table), so a rollback never needs a down
  migration.
- **Protocol version:** additive headers and response codes, nothing
  removed; `CHANGELOG.md` `[Unreleased]` → *Added*.

## 8. Security analysis

| Attacker holds | Before | After (row signing) |
|---|---|---|
| Current token only (log, backup, support bundle, cloud-side leak) | full bridge impersonation, including the command stream and the next `TOKEN_ROTATE` | nothing: `403 SIGNATURE_REQUIRED` on every endpoint |
| Previous token, inside the 24 h grace | same as above | nothing (same) |
| Token + one captured signed request (from a log or a proxy) | — | nothing beyond that one request, and only if the attacker delivers it before the bridge does and within 90 s (afterwards the nonce store, then the clock, reject it). If that request is the `/commands` opening, "one request" means one stream session (up to Cloud Run's request timeout), with the commands sent on it, including a `TOKEN_ROTATE`; a captured-after-delivery copy (a log line) is always refused |
| Token + key (full disk image) | full impersonation | same; cure: revoke the row (unchanged) |
| Key only | nothing | nothing (no bearer) |
| Active TLS man-in-the-middle with a trusted certificate | everything | can still relay and drop live traffic, but can no longer forge requests or keep using the token after the session; endpoint pinning remains the defence against this |

Residual risks:

- **Legacy window per row**: between the backend deploy and the first
  signed request of the upgraded firmware, a row is token-only, as today.
  For new pairings the window is the few seconds between `/claim` and the
  first call after the restart, while the token exists only on the bridge.
  Not worth a capability flag at `/codes` time (considered and rejected,
  §9).
- **Legacy rows without a key** stay token-only until re-paired (R1).
- **Streams opened before the flag**: a token-only `/commands` stream
  opened during the legacy window is not closed by every instance at the
  moment the flag is set, but it receives no command after that: the
  delivering instance checks the flag before claiming commands for a
  token-only stream and completes it instead (§4.6). Until then it only
  sees keepalives; every reconnect needs a signature.
- **Nonce table growth** is bounded by what verified signers send: only a
  request that passed the signature (step 6) inserts a row, and each row
  lives at most 180 s (`ts` up to 90 s in the future, plus 90 s). A
  bridge whose key is stolen with its token, or a firmware loop, can
  still insert at its request rate; the existing per-request cost (BCrypt)
  dominates, and a per-bridge request rate limit, if ever added, belongs
  before step 7.
- **Nonce store loss** on a Postgres crash/failover (§5.4).
- **Responses are not signed**: a tampered response needs a TLS break,
  which is out of scope.

## 9. Alternatives considered

- **`401` for signature failures** (the first draft). Rejected: it breaks
  the "`401` = token dead" invariant that the self-wipe and the self-revoke
  probe rely on (§5.3, §5.7) and would make old firmware wipe itself after a
  rollback.
- **Signing only the high-value endpoints** (command stream, snapshot).
  Rejected: forged events and heartbeats corrupt the audit trail and the
  ONLINE status, and one rule for every endpoint is simpler to test.
- **HTTP Message Signatures (RFC 9421).** Rejected for v1: more parsing
  surface (structured fields, component identifiers) for the same
  guarantees between two parties we write; the single-line string matches
  claim-v1 and self-revoke.
- **Signing the token instead of the bridge id.** Rejected: binding to the
  id keeps a signature valid across a rotation, and the token check is
  already a separate factor.
- **Capability advertised at `/codes` (`"request-signing-v1"`) so new rows
  start enforced.** Rejected for now: it closes only a seconds-long window
  in which the token exists nowhere but on the bridge, at the cost of a
  code-row column and propagation through pairing. Can be added later
  without changing this contract.
- **Per-instance nonce caches / monotonic counters / Redis**: §5.4.

## 10. Test vectors

File: [`conformance/test-vectors/common/request-signing-v1.json`](../conformance/test-vectors/common/request-signing-v1.json),
generated with Go `crypto/ed25519` and self-checked by an independent strict
verifier in the generator; the valid and invalid flags were also re-checked
with the JDK's `Ed25519` `Signature` (Java 26). Same seeds as the claim-v1
and self-revoke vectors (`000102…1f`; the second key is the RFC 8032 test-1
seed `9d61b1…7f60`), bridge ids as in the self-revoke vectors, nonce
`AAECAwQFBgcICQoLDA0ODw` (bytes `00…0f`) unless noted. `ts` is given as the
header string.

| name | request | valid | why |
|---|---|---|---|
| `valid-get-no-body` | `GET /v1/edge/snapshot`, empty body | true | — |
| `valid-post-json-body` | `POST /v1/edge/events`, `DEVICE_HEALTH` JSON | true | — |
| `valid-get-sse-open` | `GET /v1/edge/commands`, ts 1765200005, nonce `8PHy8_T19vf4-fr7_P3-_w` (bytes `f0…ff`) | true | stream opening request |
| `valid-get-with-query` | `GET /v1/edge/guest-passes?since=2026-12-09T18%3A30%3A00Z&limit=100` | true | query signed as sent |
| `valid-2-other-bridge` | seed 2, bridge `0b8e7c6d-…`, `POST /v1/edge/heartbeat` | true | — |
| `tampered-body` | body of `valid-post-json-body` with one byte changed | false | body hash |
| `tampered-path` | `valid-post-json-body`'s signature on `/v1/edge/heartbeat` | false | target |
| `tampered-method` | `valid-get-no-body`'s signature as `POST` | false | method |
| `tampered-ts` | `valid-get-no-body`'s signature with ts + 1 | false | ts |
| `tampered-nonce` | `valid-get-no-body`'s signature with another nonce | false | nonce |
| `other-bridge-id` | `valid-get-no-body`'s signature with another bridge id | false | id from the row |
| `query-reordered` | `valid-get-with-query`'s signature, parameters swapped | false | the query is never sorted |
| `query-dropped` | `valid-get-with-query`'s signature, no query | false | the query is signed |
| `query-percent-case` | `valid-get-with-query`'s signature with `%3a` | false | byte-exact, grammar |
| `signed-by-other-key` | signed with seed 2, row holds seed 1's key | false | key on the row |
| `cross-domain-claim-signature` | claim-v1 `valid-1` signature (same key and ts) | false | domain separation |

The `shape` array lists header and request-target spellings with their
expected validity (leading zeros, sign, fraction, padding, standard
alphabet, non-zero trailing bits, 15- and 32-byte nonces, `//`, `.`, `%`,
`;`, trailing `/`, empty query, `|` in the query, lowercase percent hex,
absolute-form).

The `clock` array lists window cases (`ts`, `serverNow`, `accept`): 90 s
in either direction is accepted, 91 s is `REQUEST_CLOCK_SKEW`, and a `ts`
clamped to `1` (a board at the epoch) is a skew answer, not a shape error.

Both sides MUST run these vectors in their test suites: edged's signer must
reproduce every valid signature byte for byte (Ed25519 is deterministic)
and its signing-string builder every `signingString`; the backend's
verifier and signing-string builder (fed with the vector's method, target,
body, headers and the row's id and key) must return each `valid` flag, and
its shape checks each `shape` entry and its clock check each `clock` entry.

## 11. Work per repository

### `colmena-edge-protocol` (main)

- This document; `conformance/test-vectors/common/request-signing-v1.json`.
- `schemas/edge/request-signing-problem.schema.json` (problem shape with
  `code` ∈ the four codes of §5.3, `serverTime` required for
  `REQUEST_CLOCK_SKEW`); `examples/payloads/request-signing-problem-clock-skew.json`
  and `request-signing-problem-signature-required.json`.
- `docs/wire-protocol.md` §1: a note under the endpoint table that every
  bearer call is signed per this document; fix the heartbeat row (it is a
  `POST`).
- `docs/pairing-claim-v1.md` §7: point the "Signing every steady-state
  request" follow-up to this document.
- `CHANGELOG.md` `[Unreleased]` → *Added*.

### `colmena-backend` (staging)

- Migration (next free number above `origin/staging`, today `V142`):
  `ALTER TABLE edge_bridge ADD COLUMN request_signing_since TIMESTAMPTZ NULL;`
  and the `UNLOGGED` `edge_request_nonce` table of §5.4.
- Domain: `EdgeBridge.requestSigningSince`; repository methods
  `markRequestSigning(id, now): Boolean` (conditional update, §5.1) and a
  `RequestNonceStore` port with `burn(bridgeId, nonce, expiresAt): Boolean`
  plus `deleteExpired(now)`; JDBC adapters (raw SQL → Testcontainers
  `*PersistenceIT`).
- `BridgeRequestSignature` domain object: header parsing and canonical
  checks (§4.2), target grammar (§4.3), signing-string builder, ±90 s
  window, using the existing `BridgeSignatureVerifier` and
  `BridgePublicKey`.
- `BridgeAuthenticator`: one entry point that takes the request facts
  (authorization header, method, raw target, the three headers with their
  multiplicity, body SHA-256) and returns
  `Authenticated(bridge) | Unauthenticated | SignatureRejected(code, serverTime?)`;
  `admit` on top of it. Steps of §5.2 in that order; stamping
  `first_authenticated_at` moves after the signature. **One** BCrypt per
  request: controllers call it once; no filter authenticates a second time.
- Inbound web: a body-caching filter for the signed paths of §4.1 only
  (`REQUEST` dispatch, 1 MiB cap → `413`), registered on
  `edgeBridgeSecurityChain`; a small adapter that extracts the request facts
  (§5.5). All six controllers switch to the new entry point and map
  `SignatureRejected` to the `403` problems of §5.3 (`/commands` writes the
  problem as `application/problem+json` despite `produces = text/event-stream`).
- `AuditAction.BRIDGE_REQUEST_SIGNING_ENABLED` (INFO).
- `@Scheduled` nonce cleanup every 60 s (§5.4).
- Native image: register any new reflective type; keep `ResponseEntity`
  bodies typed.
- Tests:
  - vectors (valid/invalid and `shape`), signing string byte-exact;
  - order: a body over 1 MiB → `413` before anything else; a bad token →
    `401` (empty body) even with garbage signature headers; flag set
    and no headers → `SIGNATURE_REQUIRED`; partial headers → `INVALID_REQUEST_SIGNATURE`;
    skew → `REQUEST_CLOCK_SKEW` with `serverTime`, in both directions,
    with `|now − ts|` = 90 s accepted and 91 s rejected; replay of the same
    request → `REPLAYED_NONCE`; the same nonce under another bridge id is
    not a replay; a request that fails the signature burns no nonce and
    never sets the flag; a raw non-canonical path to a signed endpoint
    (`/v1/edge/%65vents`) still goes through the body cap and, with
    headers, is rejected; `public_key NULL` + headers → accepted
    token-only, flag stays `NULL`; flag `NULL` + valid signature → accepted
    and flag set once (one audit row for two concurrent first requests);
    previous token inside the grace + valid signature → accepted, previous
    token without signature on a signing row → `SIGNATURE_REQUIRED`;
  - archived tenant: signature checked before `TENANT_ARCHIVED`;
  - `/commands` with `Accept: text/event-stream` → `403` with a
    `application/problem+json` body (not `406`/`500`);
  - a header present with an empty value on a signing row →
    `INVALID_REQUEST_SIGNATURE`, never `SIGNATURE_REQUIRED` or token-only;
  - token-only stream opened before the flag, then the flag set: a queued
    `OPEN_AP` is not delivered on it (it stays `PENDING` and goes to the
    signed stream), and the token-only emitter is completed (§4.6);
  - a request carrying `X-Forwarded-Prefix: /x` still verifies (the raw
    URI is untouched); a query string verifies byte-exact; non-canonical
    targets rejected;
  - `/events` and `/heartbeat` bodies: the hash covers exactly the bytes
    the controller then binds;
  - self-revoke: header signature and body signature both enforced;
  - `*PersistenceIT`: nonce burn conflict, cleanup, `UNLOGGED` table,
    conditional flag update;
  - a WebMvc slice on the edge chain: an old-style unsigned request on an
    unflagged row behaves exactly as before (status, body).
- Rollout check on STG: a signed `GET /v1/edge/snapshot?smoke=1` and a
  signed `POST /v1/edge/heartbeat` through Cloud Run with a real bridge
  (or the virtual bridge) verify; the row's flag is set; an unsigned call
  then gets `SIGNATURE_REQUIRED`.

### `colmena-edge` (main)

- Shared signing clock (§6.2) in a new internal package; the wizard and the
  normal-mode client both use it; the self-revoke uses the shared one.
- `cloudclient`: request signer (§6.1) applied to every call of §4.1
  (events, snapshot, guest-passes, commands opening request, heartbeat
  probe, self-revoke), per attempt; problem parsing for `403`; the
  in-client retries of §5.6; `core.ErrRequestSignatureRejected`.
- `cmd/edged`: pass the read-only key to the client as the request signer
  (today it is wired for the self-revoke only); ERROR at start when no key.
- `internal/core`: command loop never counts `ErrRequestSignatureRejected`
  and resets the streak on it; guest-pass sync and event publishing treat
  it as a transient failure (events stay buffered).
- Tests: vectors (signer byte-exact, signing strings); a `httptest` cloud
  that verifies with the vector algorithm; every answer of §5.6, including
  "skew then success with a new nonce", skew without a valid `serverTime`
  → offset unchanged and normal backoff, "replayed nonce then success",
  5 × `403 INVALID_REQUEST_SIGNATURE` on the subscription → **no
  decommission**, 5 × `401` → decommission (unchanged); self-revoke probe
  answered `403 SIGNATURE_REQUIRED` → `FAILED`, not `ALREADY_REVOKED`; no
  key → unsigned requests; body hash equals the bytes received by the
  test server; the SSE opening request signed, reconnect re-signed with a
  new nonce; no signature, nonce or token in logs.

### `colmena-platform` (staging)

- `TENANT_ACTION_LABELS.BRIDGE_REQUEST_SIGNING_ENABLED = 'Bridge firma sus peticiones'`
  in `src/presentation/audit/auditLabels.ts`, next to the other bridge
  labels. Unknown codes already render raw, so this is cosmetic and can
  ship any time.

### Not changed

- `colmena-admin`: nothing (no audit view; bridge status unchanged).
- `colmena-edge-image`: nothing required. A board without an RTC is
  handled by the skew correction (§6.2), so edged MUST NOT wait for
  `time-sync.target` (that would delay local gate operation when offline).

## 12. Follow-ups (out of scope)

- R1. Re-pair the legacy rows with `public_key IS NULL` (inventory query in
  §7); then consider refusing token-only requests for every row.
- R2. Ops-console action to clear `request_signing_since` for a firmware
  rollback (Superadmin + MFA, audited), instead of SQL.
- R3. Show the signing state per bridge in the ops console fleet view
  (`requestSigning: REQUIRED | NOT_YET | NO_KEY`).
- R4. Remove the self-revoke body signature in a v2 of that endpoint once
  every firmware signs requests (it is redundant then, but harmless).
- R5. Signed cloud → bridge command frames, if TLS + pinning is ever judged
  insufficient.
