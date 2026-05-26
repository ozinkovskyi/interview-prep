# Databases — interview-relevant notes

## Postgres vs MySQL

- Postgres: stronger type system, JSONB excellent, MVCC overhead, harder ops
- MySQL: simpler, faster point reads, weaker on JSON, ubiquitous tooling
- Default: Postgres unless someone has a specific reason

## Read replicas

- Async replication (most common): replica lag possible, eventually consistent
- Sync replication: low replica lag, primary takes a write hit
- Cascading replicas: replica-of-a-replica reduces primary load at cost of more lag

When to add a replica:
- Read load > 70% utilization on primary
- Want read scaling without sharding complexity

When NOT to add a replica:
- Replica lag would break the user experience (e.g. "user posts a comment, refreshes, doesn't see it")

## Sharding

Strategies:
- Range (by date, alphabetical) → hot shard for current data
- Hash (by user_id) → balanced load, harder cross-shard queries
- Directory (lookup service maps key→shard) → flexible, adds latency

When to shard:
- Single primary CPU or disk hits ceiling
- DB size > ~1 TB and queries slow down

When NOT to shard:
- Before you've added read replicas
- Before you've optimized your queries
- "Just in case" — sharding adds 10x operational complexity

## Indexes

- B-tree: default, good for equality and range
- Hash: equality only, faster than B-tree for that case
- GIN: for arrays, JSON, full-text
- BRIN: for very large append-only tables (time-series)

Common mistakes:
- Index on every column → write amplification, large storage
- No composite indexes when query has multi-column WHERE → individual indexes don't compose
- Forgetting that `ORDER BY` + `LIMIT` can use indexes too

## ACID across distributed systems

- 2PC: blocks on coordinator failure, slow
- Sagas: compensation-based, eventual consistency, more code
- Outbox pattern: write to DB + outbox table in one transaction, separate worker delivers
- Most systems use sagas + outbox + idempotency keys

## CAP theorem

- CP (Consistency + Partition tolerance, sacrifice Availability): traditional RDBMS, Spanner, etcd
- AP (Availability + Partition tolerance, sacrifice strong Consistency): DynamoDB, Cassandra, Riak
- CA: only possible without network partitions — i.e. a single node

PACELC is the more honest framing: even without partitions, you trade Latency vs Consistency.
