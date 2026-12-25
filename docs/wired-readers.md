# Wired readers v1: tags at the vehicle lanes, QR over RS-485

A bridge reads up to 8 readers that are wired to it: RFID readers (Wiegand
through an RS-485 converter, or RS-485 of their own) and QR readers (RS-485 or
USB). The cloud configures them; the bridge **always decides locally** and opens
with its own relay. A reader never opens anything by itself.

```
reader ── RS-485 ── serial module ── TCP, own channel ──▶ bridge ──▶ relay
cloud ── snapshot `readers` ─────────────────────────────▶ bridge
cloud ── vehicle tags in GET /v1/edge/resident-credentials ▶ bridge
cloud ◀── ACCESS_RESULT, DEVICE_HEALTH.readers, READER_HEARD ─ bridge
```

Status: additive. Nothing here was tested with a real reader yet; §7 says what
is still only expected.

## 1. Configuration: `readers` in the snapshot

Top-level member of the signed `GET /v1/edge/snapshot`. A change is announced
with `IO_CONFIG_SYNC` (wire-protocol.md §3.8). Schema:
[`snapshot-readers.schema.json`](../schemas/http/snapshot-readers.schema.json).

- **absent**: old cloud. The bridge keeps what it has.
- **`null`**: never configured. The bridge deletes a persisted config and runs
  the readers of its local `hardware.env`.
- **object**: this list, also when it is empty. It replaces `hardware.env`.

```json
"readers": {
  "schemaVersion": 1,
  "revision": 3,
  "items": [
    {
      "id": "6f1d6c1e-0c0e-4b43-9a53-0a6f7a0f5b11",
      "accessPointId": "<accessPointId>",
      "direction": "ENTRY",
      "gate": "BARRIER",
      "decoder": "wiegand",
      "transport": { "kind": "tcp", "host": "192.168.50.3", "port": 4196 },
      "expect": "WG26",
      "readTwice": true,
      "carInput": 5,
      "carInputNormallyClosed": false
    }
  ]
}
```

| Member | Meaning |
|---|---|
| `id` | The reader, a uuid. At most 8 items, ids unique. |
| `accessPointId` | The only access point this reader may open. |
| `direction` | `ENTRY` or `EXIT`. |
| `gate` | `BARRIER` (vehicles) or `DOOR` (pedestrian). A tag reader is always `BARRIER`: **a tag never opens a door**. |
| `decoder` | `wiegand`, `accesspro` (tags), `textline`, `hid` (QR). `hid` goes with `usb`, the others with `tcp`. |
| `transport` | `{"kind":"tcp","host","port"}`: an IPv4 literal of a private range, bound to the module interface like the relay module; two items never share host and port. `{"kind":"usb","device":"ENTRY"\|"EXIT"}`: one of the two names the host gives to a scanner (`/dev/colmena-qr-reader`, `/dev/colmena-qr-exit-reader`). |
| `expect` | Optional, tag decoders: the only format accepted (`WG26`, `WG34`, `EPC96`). Absent: any the decoder knows. |
| `readTwice` | Optional, `wiegand` only, default `true`: a tag counts after two equal reads within 1.5 s. `false` for a reader that sends each tag once. |
| `carInput` | Optional, `BARRIER` only: digital input (1 to 8) that says a car is in the lane. |
| `carInputNormallyClosed` | Optional, default `false`: the contact opens when there is a car. |

**Bridge rules**

1. An object that is not this shape, or a higher `schemaVersion`, is rejected
   whole: the running config stays and the heartbeat says why.
2. An **item** that is wrong is not run and is reported `MISCONFIGURED` with a
   code; the others run. Codes: `UNKNOWN_DECODER`, `INVALID_ADDRESS`,
   `INVALID_PORT`, `INVALID_TRANSPORT`, `DUPLICATE_TRANSPORT`,
   `IFACE_UNBOUND` (the host has no module interface), `INVALID_CAR_INPUT`,
   `TAG_AT_DOOR`, `INVALID_ITEM`.
3. A new config is persisted and edged restarts onto it, as for `ioController`.
4. **One input, one use.** An input used as `carInput` never works as the button
   of an access point, whatever the access point says. Cloud and admin refuse
   the pair too.
5. A wipe, and a new pairing, delete the config, the tags and the key.
6. The address of the relay module is refused as a reader (`INVALID_ADDRESS`):
   it accepts few connections and the relays need theirs.

## 2. Tags in `GET /v1/edge/resident-credentials`

Same endpoint, `ETag` and freshness rules as wire-protocol.md §8.2, with two
optional top-level members and one more `kind`. They are present only for a
bridge that has a tag reader configured, so nothing changes for the others.

```json
"tagKey": "<43 characters, base64url of 32 bytes>",
"lanes": ["<accessPointId>"],
"credentials": [
  { "credentialId": "<uuid of the tag>", "kind": "VEHICLE_TAG",
    "vehicleId": "<uuid>", "format": "WG26", "tagMac": "<64 hex>" }
]
```

- `lanes`: access points of this bridge a tag opens, ascending: those with a tag
  reader. `doors` keeps its meaning and never has them.
- `format`: `WG26` (3 bytes), `WG34` (4), `EPC96` (12), `TID96` (12).
- `tagMac = HMAC-SHA256(tagKey, format || 0x0A || value)`, lowercase hex, over the
  ASCII format and the bytes in the order the reader sends them, parity bits
  removed. Vectors: [`vehicle-tag-mac.json`](../conformance/test-vectors/common/vehicle-tag-mac.json).
- The number of a tag never travels to a bridge. `tagKey` is different for every
  bridge. A plain hash would not do: WG26 has 16.7 million values. **Limit**: who
  steals a bridge has its key and can work the numbers out.
- `vehicleId` is opaque: no plates, no names. Two tags of one car share it.
- A `VEHICLE_TAG` without `tagKey` in the body is skipped and counted.
- With `RESIDENT_DOOR_QR` off, `doors` and the `PHONE_KEY`s are empty and the tags
  stay: each has its own switch.

## 3. Local decision at a tag reader

First match wins. Times are read from the monotonic clock of the bridge.

| # | Condition | Result |
|---|---|---|
| 1 | Hardware frozen, or the access point is unknown or not wired | DENY `PLUGIN_ERROR` |
| 2 | The lane has a `carInput` and it says no car, or it cannot be read | ignored |
| 3 | The read is more than 2 s old | ignored: **nothing opens late** |
| 4 | The list is not fresh (§8.4 row 2) | DENY `CACHE_STALE` |
| 5 | `tagMac` not listed | DENY `UNKNOWN_CREDENTIAL` |
| 6 | The access point is not in `lanes` | DENY `WRONG_AP_SCOPE` |
| 7 | This vehicle already opened this lane and did not leave: the same arrival at the `carInput`, or its last read here is at most 10 s old | ignored |
| 8 | This vehicle opened **another** lane and was read there at most 3 s ago | DENY `ANTI_PASSBACK` |
| 9 | Otherwise | GRANT |

- Row 2 holds for a QR reader with a `carInput` too; the rest of a code's
  decision is wire-protocol.md §7.5 and §8.4.
- A restart of the bridge does not make row 7 forget: a car that opened a lane and is read
  there again within 20 s of the start is the one that still waits, if its last read
  before is at most 4 minutes old. Read there later than that, it left and came back, and
  it may open. A reboot forgets, and so does a bridge without the updater.
- Rows 7 and 8 count **openings**, not reads. A car that waits for two minutes in
  front of the reader opens once.
- A grant is a pass use (§7.4): durable before the relay, sent until the cloud
  acknowledges it. `ACCESS_RESULT` has `method: "RFID_CARD"`, `credentialId` the
  tag, `decisionSource: "EDGE_LOCAL"` and the `direction` of the reader.
- A denial sends no event. Row 5 counts in `unknown`.

### 3.1 The barrier guard

Every open a wired reader decides at a `BARRIER`, by tag or by QR:

- fires only if this process did not move that relay in the last **5 s** and no
  pulse is running, so a plate camera, a guard or a second reader cannot make one
  car get two pulses;
- is checked for age again right before the pulse (2 s for a tag, 10 s for a QR).

When it is refused the relay certainly did not move: the bridge **removes the
use**, sends no event, and the pass or the tag is as if it had not been read.

## 4. `READER_LISTEN` and `READER_HEARD`

To test a reader from the admin, and to enrol a tag by reading it.

Command ([schema](../schemas/commands/reader-listen.schema.json)):

```json
{ "commandType": "READER_LISTEN", "expiresAt": "now + 60 s",
  "payload": { "listenId": "<uuid>", "readerId": "<uuid>", "purpose": "TEST | ENROLL" } }
```

The bridge listens to that reader until `expiresAt` (at most 120 s) while it keeps
opening as always. One window per reader: a new one replaces the old. It answers
**once** ([schema](../schemas/events/reader-heard.schema.json)):

```json
{ "eventType": "READER_HEARD",
  "payload": { "listenId": "<uuid>", "readerId": "<uuid>", "outcome": "READ",
               "format": "WG26", "value": "7bb26e" } }
```

| `outcome` | When |
|---|---|
| `READ` | `TEST`: the first valid read. `ENROLL`: 3 s after the first unknown tag, if it was the only one. |
| `KNOWN` | `ENROLL`: only listed tags were read; `credentialId` says which. |
| `SEVERAL` | `ENROLL`: two or more different unknown tags. Nothing is enrolled. |
| `NONE` | The window ended without a read. |
| `UNAVAILABLE` | There is no such reader, it is not connected, or it cannot do what was asked (`ENROLL` at a QR reader). |

- `value` (lowercase hex) is sent **only** for `ENROLL` with `READ`. It is the only
  time a number leaves the bridge: never logged, never buffered on disk. If the
  event cannot be delivered the window is lost and a person starts another.
- A `TEST` says the format (`QR` for a QR reader), never what was read.
- An old bridge ignores the command: the cloud lets the window expire.
- A person confirms before the tag opens anything.

## 5. Heartbeat: `DEVICE_HEALTH.readers`

Absent on a bridge without wired readers.

```json
"readers": {
  "configSource": "CLOUD", "appliedRevision": 3,
  "rejectedRevision": null, "rejectedCode": null,
  "items": [
    { "id": "<uuid>", "state": "CONNECTED", "lastContactAt": "ISO-8601 or null",
      "lastReadAt": "ISO-8601 or null", "reads": 128, "badFrames": 0,
      "unknown": 3, "reconnects": 1, "errorCode": null }
  ]
}
```

| `state` | Meaning |
|---|---|
| `CONNECTED` | The channel is open and, for a decoder that asks, the reader answers. |
| `NO_ANSWER` | The channel is open; the reader did not answer three questions in a row. |
| `DISCONNECTED` | No connection to the channel, or the USB scanner is not there. |
| `MISCONFIGURED` | The item is not run; `errorCode` says why. |

Counters start at zero with the process. A change of `state` sends a heartbeat at
once. With a decoder that only listens (`wiegand`, `textline`, `hid`) a dead reader
and an empty lane look the same: the cloud can only tell from `lastReadAt`.

## 6. Decoders

A read of the socket is not a message: it may hold half of one or two of them.

| Decoder | Frame | Asked? |
|---|---|---|
| `wiegand` | 3 bytes (`WG26`) or 4 (`WG34`) followed by 50 ms of silence, high byte first. No header, length or checksum, so any other length is dropped **whole**. All bytes `00` or all `FF` is noise. | **Never written to**: the converter would turn the bytes into pulses towards the reader. |
| `accesspro` | request `0A addr len …sum`, answer `0B addr len …sum`; the sum of the frame is 0 modulo 256. Clear (`44`), inventory (`80`), get (`41`). | Yes. The reader keeps tags until asked, so it is cleared on connect, after any cut round and after every get. |
| `textline` | text ended by CR or LF, at most 4 096 bytes, dropped after 1 s of silence. | No. |
| `hid` | keyboard events ended by Enter. | No. |

What arrives in the first second after a connection is thrown away, and a silent
peer is dropped within 3 s (TCP keepalive), so a read kept by the serial module
during a cable fault never opens a gate late.

## 7. Not verified with a real reader

- The byte order of the Wiegand converter. A tag enrolled by reading it does not
  depend on it; a number typed by hand does.
- Whether a given reader repeats a tag held in front of it (`readTwice`). One that
  sends each tag only once has a cost: a car that arrives inside the 5 s of §3.1
  must show its tag again, because nothing is kept to open later.
- The `accesspro` frames beyond the samples of its manual.

## 8. Compatibility

An old bridge ignores `readers`, `tagKey` and `lanes`, skips `VEHICLE_TAG`, and
drops `READER_LISTEN`. An old cloud never sends them. Deploy the cloud first.
