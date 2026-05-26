# Caching — interview-relevant notes

## Where to cache (top to bottom)

| Layer | Examples | Use when |
|---|---|---|
| CDN | CloudFront, Cloudflare | Public, immutable or rarely-changing assets |
| Reverse-proxy | Varnish, Nginx | Public + slowly changing |
| App-level | Redis, Memcached | Computed results, user-specific data |
| In-process | LRU cache, Caffeine | Hot data, single-process |
| DB | Postgres `pg_buffercache`, MySQL InnoDB pool | Always on, mostly transparent |

## Patterns

### Cache-aside (lazy loading)

```
GET → check cache → miss → query DB → write to cache → return
```

Pros: simple, only caches what's read.
Cons: cold cache after restart. Thundering herd risk.

### Write-through

```
WRITE → DB + cache (synchronous)
```

Pros: cache stays warm.
Cons: writes slower. Caches data nobody reads.

### Write-behind (write-back)

```
WRITE → cache only → async writer → DB
```

Pros: fastest writes.
Cons: data loss risk on cache failure. Operational complexity.

### Refresh-ahead

```
On cache hit, if entry is ≥ 80% of TTL: kick off async refresh + return current value
```

Pros: no cold misses, no thundering herd.
Cons: more complex, requires tracking entry age.

## Invalidation

Two hard problems in computer science: naming things, cache invalidation, and off-by-one errors.

Strategies:
- TTL only (simple, accept stale data window)
- Event-driven invalidation (write to DB → publish event → caches subscribe)
- Versioned keys (write to DB increments a version; key is `data:{id}:v{version}` — old versions just expire)

For most cases: TTL is enough. Event-driven is what you reach for when the staleness budget is < the TTL you can tolerate.

## Eviction policies

- LRU (Least Recently Used) — most common, good default
- LFU (Least Frequently Used) — protects "hot" items from being evicted by a one-shot scan
- FIFO — simple, rarely best
- Random — surprisingly OK for cache sizes well below working set

Redis default is `volatile-lru` (LRU among keys with TTL). Change with `maxmemory-policy`.

## Cache stampedes

When a popular key expires, many concurrent requests rebuild it simultaneously.

Mitigations:
- Add jitter to TTLs
- Refresh-ahead pattern
- "Probabilistic early expiration": each reader has a small chance to consider the entry expired before TTL
- Lock-on-rebuild: first miss takes a lock; others wait

## Hot keys

Single key that gets enough QPS to saturate a Redis instance. Mitigations:
- Replicate the key (read from any of N copies)
- In-process cache layer between app and Redis
- Splitting the key (if it's a list/counter, by suffix)
