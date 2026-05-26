# System design: Rate limiter

## Scope (assumptions)

- Limit by API key: 1000 req/min per key
- Distributed: works across N app servers
- Fail-open or fail-closed: ask interviewer; default fail-open (a broken rate limiter shouldn't take the API down)
- Headers exposed to clients: standard `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After`

## Algorithm choice

| Algorithm | Pros | Cons |
|---|---|---|
| Fixed window | Simple, easy to understand | Edge bursts (2x at window boundary) |
| Sliding window log | Exact | Memory heavy at scale |
| Sliding window counter | Approximate, good middle ground | Slight smoothing inaccuracy |
| Token bucket | Allows burst + smooth average | More complex |
| Leaky bucket | Smooth rate, no burst | Stricter than usually needed |

I'd start with **sliding window counter** — good balance of accuracy and storage.

## Storage choice

Redis. INCR + EXPIRE is the canonical pattern:

```
INCR key
EXPIRE key 60 NX
GET key  # if > limit, reject
```

Single round trip per request via Lua script or MULTI/EXEC. Sub-ms.

## Distributed correctness

If the rate-limit check is "ask Redis", every API request adds a Redis round-trip on the hot path. To reduce:

1. **Local in-memory rate-limit pre-check** with a quota the local server "borrows" from the central limiter
2. Server requests N tokens at a time from Redis, decrements locally
3. When local pool exhausted, refresh from Redis

Tradeoff: slightly less accurate at exact threshold boundary, much less load on Redis.

## Failure modes

- Redis down → fail-open. Log + alert. Don't take the API down because the limiter is unreachable.
- Hot key on Redis (single big customer) → either shard by hash of key or move that one customer to a dedicated limiter instance.
- Clock skew between API servers → use Redis as the timestamp source.

## Scale-up

- 100K req/sec across the API → ~5 Redis nodes (shard by key hash)
- Token bucket for "API key + endpoint" composite limits — same algorithm, different keys

## Tradeoffs to discuss

- Where to enforce: at edge (API gateway) or per service? Edge is simpler; per-service can be more precise.
- Strict vs probabilistic: 100% accurate vs 99% accurate but cheaper. Most APIs choose the cheaper option for non-billing-affecting endpoints.
