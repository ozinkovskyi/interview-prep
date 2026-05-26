# Distributed systems — interview-relevant notes

## Consistency models (strongest → weakest)

1. **Linearizability** — single global ordering, atomic operations
2. **Sequential consistency** — global ordering exists but may not match real-time
3. **Causal consistency** — operations that depend on each other are seen in order
4. **Eventual consistency** — all replicas eventually converge

Most "consistent" systems are sequentially consistent, not truly linearizable.

## Consensus protocols

- **Paxos** — historical, hard to implement correctly
- **Raft** — leader-based, designed to be understandable
- **Multi-Paxos** — Paxos variant in actual use (Spanner, etc.)

When you need consensus:
- Leader election
- Distributed locks
- Strongly consistent reads across replicas

When you DON'T:
- Most application-level state (eventual consistency is fine)
- Caches
- Telemetry

## Idempotency

Critical for retries to be safe.

- Idempotency keys at API level: client generates UUID, server dedupes
- "At-least-once" delivery means consumers must be idempotent
- "Exactly-once" usually means "at-least-once + idempotent consumer"

Real exactly-once delivery is hard. Most claims of it are at-least-once + idempotent at a different layer.

## Distributed transactions

- **2PC** (2-phase commit) — coordinator blocks on participant failure, slow, mostly avoided in modern systems
- **Sagas** — break a transaction into steps with compensating actions for each
- **TCC** (Try-Confirm-Cancel) — reservation pattern; explicit reserve, then confirm or cancel

Most modern systems use sagas + outbox pattern + idempotency keys to approximate distributed transactions.

## CRDTs

Conflict-free Replicated Data Types — data structures that merge concurrent updates without conflicts.

Use cases:
- Collaborative editing (Yjs, Automerge)
- Counters (G-Counter, PN-Counter)
- Sets (G-Set, OR-Set)

Tradeoff: usually larger metadata than naive structures. Worth it when conflicts are common.

## Failure modes worth memorizing

- **Network partition** — cluster splits in half; each side might think the other is down
- **Slow node** ("gray failure") — node responds but slowly; often worse than a clean failure because timeouts mask it
- **Cascading failure** — one slow service overloads its callers, which overload theirs
- **Thundering herd** — many clients retry at the same time after recovery; can cause re-failure

Mitigations:
- Circuit breakers
- Exponential backoff + jitter
- Bulkheads (resource isolation between callers)
- Backpressure (reject when overloaded vs queue)

## Service discovery

- DNS-based (Consul, k8s built-in)
- Service mesh (Istio, Linkerd)
- Client-side (Eureka, ZK)

Tradeoff: DNS is simple but TTL-bounded refresh; service mesh is more complex but immediate.
