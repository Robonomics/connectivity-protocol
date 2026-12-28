# Backlog delivery v1

Status: draft for discussion.

A device that could not deliver its readings, because it was offline for a few hours or its connectivity path was down, keeps them and sends them later. This document defines how the late readings are carried. The envelope stays fresh, so the receiver's freshness and replay checks do not change.

## 1. Problem

The receiver accepts a `SignedEnvelope` only if `Message.metadata.timestamp` is within ±300 s of its own clock (`ENDPOINT_TIMESTAMP_SKEW_SECONDS`), and only if its `nonce` has not been seen. A reading sent an hour late fails the first check.

Widening the window to hours would weaken both checks. The nonce store would have to remember every nonce for the whole window. Any captured envelope could also be replayed at any point in that window.

## 2. Design

A late reading travels inside a new message that the device signs at send time:

```
Message {                               // signed now, checked as today
  metadata.timestamp = send time
  backlog = Backlog {
    items = [ Message { metadata.timestamp = measured time, urban | insight }, ... ]
  }
}
```

- The outer `Message` is an ordinary message: the receiver checks its timestamp against ±300 s, its nonce for uniqueness and its signature, exactly as today.
- Each item is a complete `Message` with its own `metadata.timestamp`, which is the time it was measured, and its own `urban` or `insight` payload, including encrypted sections.
- One signature covers all items.

Schema change: a new payload `backlog = 4` in `core.v1.Message` (see `message.proto`). This is an added field, so `v1` decoders that do not know it read an empty payload.

## 3. Receiver rules

An envelope whose payload is `backlog` is valid only if all of these hold:

1. The outer message passes the checks it passes today: signature, ±300 s, nonce.
2. `items` has 1 to `MAX_BACKLOG_ITEMS` entries.
3. No item has `backlog` as its payload, so backlogs do not nest.
4. Item timestamps strictly increase. The newest one is at most the outer timestamp, and the oldest is at least the outer timestamp minus `MAX_BACKLOG_AGE`.
5. Every item has the same device payload type (`urban` or `insight`).

If any rule fails, the receiver rejects the whole envelope with a distinct reason (`backlog_invalid`), so that a firmware bug shows up in the rejection counters and is not lost item by item.

Proposed values: `MAX_BACKLOG_AGE = 24 h` and `MAX_BACKLOG_ITEMS = 256`. `MAX_BACKLOG_AGE` limits only how old a reading may be. It does not change how long an envelope stays acceptable, which is still ±300 s.

## 4. Storage and deduplication

The receiver stores each item as a separate reading of `sensor_id` at its own timestamp. A device may send the same item twice, when its acknowledgement was lost or it switched paths, so storage MUST be idempotent on `(sensor_id, item timestamp)` and keep the first copy.

Anchoring does not change: the envelope goes into `SignedEnvelopeBatch` as it is. Consumers that read anchored batches (the map backend, dataset tools) MUST expand `backlog` items. Until they do, they see an empty payload and drop the readings.

## 5. Size

Measured on CPS node 3 on 2026-12-25: an envelope adds about 120 bytes to its message (sensor_id, nonce, signature, tags). An Urban `Message` is 70–152 bytes. An item costs the same as a live message, minus the outer envelope, so these are the approximate items per envelope:

- [MeshCore v1](../../transport/meshcore/v1.md): largest payload 628 bytes. About 3–5 items.
- [Meshtastic v1](../../transport/meshtastic/v1.md): largest payload 3376 bytes. About 20–30 items.
- HTTP: limited by `MAX_BACKLOG_ITEMS` and the receiver's body limit.

A sender splits its backlog into consecutive envelopes, oldest first. Each envelope stands alone, with its own nonce and signature, so losing one loses only its own items.

## 6. Device behaviour (informative)

- Queue a reading only after the clock is synchronised, because a reading stamped 1970 falls outside `MAX_BACKLOG_AGE`.
- Remove items from the queue only after the receiver acknowledges them. Over HTTP that is a 2xx response from the receiver, not from a relay.
- Send live readings first and the backlog in the remaining capacity, oldest first. Over LoRa, keep within the duty-cycle budget of the band.
- If the queue is full, drop the oldest items and count the drops.

## 7. Rollout

1. Receivers and consumers learn `backlog`.
2. Firmware sends it only when it is enabled in its configuration. The flag is set when step 1 is live, so no device sends backlogs to a receiver that would drop them.

## 8. Security

- Replay: unchanged. An envelope is fresh (±300 s) and its nonce is unique.
- Back-dated readings: only the device key can sign them. A device that holds its own key can already fabricate live readings, so backlogs add no new power. `MAX_BACKLOG_AGE` limits how far back it reaches.
- Resource use: `MAX_BACKLOG_ITEMS` and the body limit bound the work per envelope.

## 9. Alternatives considered

- Widening the timestamp window: rejected for the reasons in §1.
- Signing each late reading separately: the cost is 64 bytes of signature and 16 bytes of nonce per reading, which is most of a MeshCore fragment, and the receiver would need a nonce store spanning the whole window.
- A `measured_at` field signed in place of the send time, as the old sensors-connectivity path does in its PR #136: that brings back the wide replay window.

## 10. Open questions

1. `MAX_BACKLOG_AGE` and `MAX_BACKLOG_ITEMS`: are 24 h and 256 right for ingest?
2. Should a bad item reject the whole envelope (proposed), or be dropped on its own?
3. LoRa has no end-to-end acknowledgement from the receiver: MeshCore group datagrams have none, and a Meshtastic routing ack is hop by hop. Do we accept best-effort delivery for LoRa backlogs, or add a downlink acknowledgement?
4. For stationary devices most of an item is repeated GPS. Should an item be allowed to omit GPS and take the location of the nearest earlier item that has one, or is that a v2 optimisation?
