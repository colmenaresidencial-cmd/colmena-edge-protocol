# Offline Semantics

Access control systems are safety-critical. Their behavior during cloud or
internet outages cannot be left to chance — every implementation of this
protocol MUST honor the contract below.

## 1. Failure-mode classification

The edge bridge designs around five degradation states. Each state has a
defined behavior that conforming implementations MUST exhibit.

| State                  | Local power | Local LAN | Cloud reachable | Edge behavior                            |
|------------------------|-------------|-----------|-----------------|------------------------------------------|
| Healthy                | ✅          | ✅        | ✅              | Full functionality                       |
| Internet outage        | ✅          | ✅        | ❌              | Local-first operation, buffer events     |
| LAN partition          | ✅          | ❌        | ❌              | Read-only — gates still open on cached creds, no audit |
| Power outage on UPS    | ✅ (UPS)   | depends   | depends         | Reduced power mode: same logic, no LED feedback |
| Hard outage            | ❌          | ❌        | ❌              | Mechanical override only (out of scope of this protocol) |

## 2. Local-first invariant

> The edge bridge MUST be able to validate a known credential and fire a
> relay without contacting the cloud.

This is the single most important property. Every other rule serves it.

**Implication for credential storage.** The edge MUST persist every
`CREDENTIAL_UPSERT` it receives to non-volatile storage (the reference
implementation uses SQLite). Credentials are valid until their `validUntil`
timestamp regardless of cloud reachability.

**Implication for relay firing.** Plugins driving relays MUST NOT depend on
cloud round-trips. A plugin that requires an internet-hosted SaaS to fire
its relay (some inferior IoT relays do this) is non-conformant.

## 3. Time-to-live (TTL) discipline

Credentials carry `validFrom` and `validUntil`. These act as a forced
expiration even when the cloud cannot push a `CREDENTIAL_REVOKE`. The
default TTL for active residents is 24 hours; the cloud refreshes them
on schedule.

```
                cloud issues credential
                      │
                      ▼
   ──────────────────[validFrom]────────[validUntil]──────────►
                      │                       │
                      │                       └─ edge stops honoring
                      │                          this credential at this
                      └─ edge starts             instant, regardless of
                         honoring it             cloud reachability
```

If the cloud has been unreachable for `validUntil` to pass, the credential
becomes invalid automatically. Operators get a warning in the admin SPA
when any bridge has not synced in >24h.

## 4. Event buffering and replay

> When the cloud is unreachable, the edge MUST buffer `ACCESS_RESULT` and
> `DEVICE_HEALTH` events locally and replay them in order once
> connectivity returns.

**Buffer storage.** Events are appended to a local SQLite table with their
generated `eventId`. The reference implementation uses a single table with
`(occurredAt, replayed)` index — replay is a streaming scan with batched
HTTPS POSTs.

**Idempotency.** The cloud MUST accept duplicate `eventId`s as no-ops.
This makes the replay safe even if the edge crashes mid-flush.

**Ordering.** Events are replayed in `occurredAt` order. The cloud MUST
NOT depend on receipt-time order — operations that need causality (e.g.
push notifications referencing an earlier event) MUST resolve causality
on the cloud side from the `occurredAt` timestamps.

**Backpressure.** If the buffer grows past a configured threshold (default:
100k events, ~2 MB on disk), the edge MUST drop the OLDEST events and
emit a `DEVICE_HEALTH` event with `buffer.dropped: <n>`. The cloud
surfaces this in the admin SPA as a hard warning. Granted local guest-pass
and resident decisions (`method: GUEST_QR` or `RESIDENT_QR`, `decisionSource:
EDGE_LOCAL`, `granted: true`) are never dropped: they record a physical entry
the cloud must learn about, and the bridge also re-emits them from its pass-use
outbox until the cloud acknowledges them ([wire-protocol.md §7.4](wire-protocol.md#74-bridge-cache-and-sync)).

## 5. Cloud-side decisions

Some credentials cannot be resolved by the edge alone — typically guest
QRs minted after the last sync. In this case the edge MUST emit an
`ACCESS_REQUEST` and wait up to 5 seconds for an `ACCESS_DECISION`.

> If no decision arrives within the timeout AND the credential is unknown
> locally, the edge MUST fail-closed (deny). Fail-open is never acceptable.

The 5-second deadline is a UX tradeoff: long enough for normal cloud
round-trips; short enough that a resident at the gate doesn't lose
patience and back out.

If the cloud is fully unreachable, the edge SHOULD NOT emit
`ACCESS_REQUEST` (it can't get an answer) — instead it fails-closed
immediately with `reason: "UNKNOWN_CREDENTIAL"` and notes the cloud
outage in the next `DEVICE_HEALTH` event.

Guest-pass readers are the exception: they never emit `ACCESS_REQUEST`.
The bridge holds the full list of admissible passes and decides locally,
online or not (§5.1 below, and [wire-protocol.md §7](wire-protocol.md#7-guest-passes-011-alpha)).

### 5.1 Guest passes at unattended readers (0.1.1-alpha)

A guest-pass reader (a totem at an entrance or at an exit) has nobody watching
it, so two rules differ from the rest of this document.

**Bounded freshness, then fail-closed.** The bridge cannot learn about a
cancelled pass while it is offline. It therefore trusts its pass list for
at most `staleAfterSec` (default 24 h) after its last successful sync, and
denies every guest pass after that (`reason: "CACHE_STALE"`). It also denies
every guest pass when its clock reads more than `clockSkewToleranceSec`
(default 5 minutes) earlier than the last sync (a CM4-class board without an
RTC boots with a wrong clock). A smaller difference is tolerated, so a bridge
whose clock lags the cloud's by a few seconds keeps admitting. This is a deliberate
exception to "operations must not fail closed": the operations that must
keep working (resident credentials, the guard's open button) are unaffected,
and the guest can still be admitted by a guard.

**Single use is enforced locally.** A `ONE_TIME` pass opens once per bridge
and a replay is denied (`ALREADY_USED`); a `FREQUENT` pass is subject to an
anti-passback window. Each admission is written to durable storage before
the relay fires, so a power cut right after a grant cannot re-enable the
code. That record doubles as the outbox of the grant's `ACCESS_RESULT`: it is
re-sent until the cloud acknowledges it, even if the daemon stopped before
queuing the event.

**Residual risk, bounded and audited.** With the cloud reachable, a
`ONE_TIME` pass spent at one bridge disappears from the others within
seconds. Without it, two bridges of the same community could each admit the
same `ONE_TIME` pass once; the cloud records the earliest entry and audits
the other as a duplicate use when the events replay. Likewise a pass
cancelled while the bridge was offline can still be admitted within the
freshness bound; the cloud records that entry as admitted after revocation
and alerts the inviter and the administrators.

| Situation | Guest-pass reader |
|---|---|
| Cloud reachable | Local decision; cancellations reach the bridge in seconds |
| Cloud unreachable, cache younger than `staleAfterSec` | Local decision on the cached list; events buffered |
| Cloud unreachable longer than `staleAfterSec` | Denies every guest pass |
| Bridge never synced, or clock more than `clockSkewToleranceSec` earlier than last sync | Denies every guest pass |

**Leaving must not depend on the internet.** At an exit reader the bridge
opens for every guest it admitted itself, for as long as it holds that entry
use, with the cloud unreachable and past `staleAfterSec`. A guest it did not
admit (they came in through another bridge, a plate or a guard) leaves on the
cached `exits`, which does go stale. A guest whose entry use was already
pruned is in that second group: after a sync that reflects the entry, `exits`
is what lets them out. A pass that expired while the guest was inside never
keeps them in
([wire-protocol.md §7.5.1](wire-protocol.md#751-decision-at-an-exit-reader)).

| Situation | Exit reader |
|---|---|
| Entry use held by this bridge | Opens, whatever the state of the cloud and of the cache |
| Guest in the cached `exits`, cache fresh | Opens |
| Guest in the cached `exits`, cache stale | Denies (`CACHE_STALE`): a guard opens |
| Open failed | The guest may present the code again at once |

## 6. Guard override during outage

> The caseta tablet's "Abrir pluma" button MUST work during a cloud outage
> if the tablet and the edge bridge are on the same LAN.

The cloud-mediated path:

```
tablet  ──HTTPS──►  cloud  ──SSE──►  edge  ──plugin──►  relay
```

becomes, during cloud outage, the local fallback path:

```
tablet  ──HTTP / mDNS──►  edge  ──plugin──►  relay
```

The edge bridge exposes a local HTTP endpoint (`http://edge.colmena.local:8080/open`)
that the tablet falls back to.

> **Not available yet (pairing claim-v1).** This path assumed the tablet
> held the bridge's bearer token, handed out during pairing. Under
> [claim-v1](pairing-claim-v1.md) that token is delivered over TLS only to
> the bridge that holds the private key; it MUST NOT be copied to a tablet,
> accepted by the bridge's LAN API or sent over the LAN, where plain HTTP
> would expose it. The local fallback therefore needs its own per-tablet
> credential, which is a follow-up
> ([pairing-claim-v1.md §7](pairing-claim-v1.md#7-out-of-scope-follow-ups)).
> Until then bridges do not expose `/open` and the guard override needs the
> cloud.

Once it exists, this local fallback emits `ACCESS_RESULT` with
`decisionSource: GUARD_OVERRIDE` so when the cloud reconnects the audit
trail reflects what actually happened.

## 7. Recovery behavior

When the cloud becomes reachable again, the edge MUST:

1. Send a `DEVICE_HEALTH` event reporting `lastCloudReachableAt`.
2. Begin replay of buffered events, oldest first, in batches of up to 100.
3. Resume the SSE command stream.
4. Process any `CREDENTIAL_REVOKE` commands FIRST (before any other
   commands buffered on the cloud side).

The cloud, on its side, MUST:

1. Accept the replay without de-duplicating beyond the standard
   `eventId` idempotency.
2. Drain any commands queued during the outage onto the SSE stream.
3. NOT emit notifications for events that occurred more than 1 hour ago
   (avoids spam after long outages — the admin SPA still shows them in
   the access history, just without push).

## 8. Implementation checklist

Conforming implementations of either side of the protocol verify these
properties against the test vectors in `/conformance/test-vectors/`:

- [ ] Credential cached on `CREDENTIAL_UPSERT`, persists across daemon restart
- [ ] Credential validated locally on next presentation
- [ ] Cloud outage: cached credential continues to work
- [ ] Cloud outage: unknown credential fails-closed (not fails-open)
- [ ] Cloud outage: events buffered to SQLite, not dropped
- [ ] Reconnect: events replayed in `occurredAt` order
- [ ] Reconnect: revocations processed before upserts
- [ ] `validUntil`: credential stops working at the deadline, no cloud round-trip needed
- [ ] Local HTTP fallback for guard tablet (once specified): per-tablet credential, never the bridge bearer token; same audit shape
- [ ] Guest passes (if supported): decided locally, never via `ACCESS_REQUEST`
- [ ] Guest passes: every pass denied once the cache is older than `staleAfterSec`, or the clock reads more than `clockSkewToleranceSec` earlier than the last sync
- [ ] Guest passes: a `ONE_TIME` pass admitted once per bridge; the admission survives a power cut
- [ ] Guest passes: every unacknowledged pass use is re-emitted as an `ACCESS_RESULT` (`eventId = useId`) after a restart, and granted guest-pass events are never dropped by backpressure
- [ ] Guest passes (cloud): a local decision is answered `202` only after it was applied or definitively ignored; transient failures answer `5xx`
- [ ] Guest passes: a code matching no cached pass emits no event and is only counted
- [ ] Exit readers (if supported): a guest this bridge admitted can leave offline and with a stale cache, also after the pass expired
- [ ] Exit readers: an exit never spends the pass nor blocks an entry, and a failed exit never blocks the next attempt
