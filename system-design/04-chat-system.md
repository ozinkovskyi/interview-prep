# System design: Real-time chat (WhatsApp / Slack 1-on-1)

## Scope

- 1B users globally
- p2p messaging (no group chat for v1)
- Online presence
- Delivered + read receipts
- Messages stored encrypted at rest
- Mobile clients (lossy network)

## High-level

```
Mobile → Long-poll/WebSocket → Gateway (sticky) → Message queue → Persistence → fan-out to recipient's gateway
```

## Connection management

- Each user connects to ONE gateway server at a time (sticky session via consistent hash)
- 1B users × 30% concurrent = 300M concurrent connections
- 50K connections per gateway (modern Linux can do this with tuning) → 6K gateway boxes

## Message flow (sender → recipient)

1. Sender's client → WebSocket → sender's gateway
2. Gateway writes message to Kafka topic partitioned by recipient
3. Recipient's gateway consumes its partition, looks up local socket for that user
4. If recipient online: deliver immediately + ack to sender
5. If recipient offline: persist to "undelivered" store, push notification via APNS/FCM, ack to sender as "queued"

## Schema (per user inbox)

```
User inbox (DynamoDB/Cassandra):
  Partition key: user_id
  Sort key: message_id (ULID — sortable by time)
  Attributes: from, body (encrypted), sent_at, delivered_at, read_at
```

Reads from "give me last 50 messages" = single partition query, sub-100ms.

## Deep dive: read receipts

Two-write problem:
1. Recipient reads message → updates own inbox (`read_at`)
2. Sender needs to be told

For (2):
- Add an event to sender's update stream
- Sender's gateway streams it via WebSocket

Optimization: batch read receipts. If user reads 20 messages in 2 seconds, send one "read up to message_id X" notification, not 20.

## Encryption

- E2E encryption: client-side. Server stores ciphertext only.
- Signal protocol or similar (key exchange, forward secrecy)
- Server never sees plaintext

The "stored encrypted at rest" requirement is server-side encryption AS WELL — defense in depth. Don't conflate them.

## Failure modes

- Gateway crash → client reconnects to a different gateway, sticky-session reassigns
- Kafka partition stuck → recipient sees delayed messages; alert on partition lag
- Recipient offline > 30 days → push to "cold" store (S3); user opens app, we restore on-demand

## Scale tradeoffs

- One gateway per user vs multi-gateway: single is simpler. Multi enables higher concurrent device counts (laptop + phone + desktop = 3 connections, all need the message).
- Multi-region: messages must reach the correct region. Add a "user-to-region" routing table; ~1 hr eventual consistency on user moving regions.
