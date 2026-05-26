# System design: News feed (Facebook/Twitter timeline)

## Scope

- 100M DAU
- Each user has ~200 follows on average; some celebrities have 100M+
- Read:write = 100:1
- p95 feed load < 500ms

## Capacity

- 100M × 5 posts/day each posted = 500M posts/day = ~5800 posts/sec
- 100M × 10 feed loads/day = 1B reads/day = ~11K reads/sec
- Storage: 500M posts × 200 bytes × 365 = ~36 TB/year — sharded definitely

## Approach 1: Pull (fan-out on read)

When user opens feed:
1. Get list of users they follow
2. Fetch latest N posts from each
3. Merge + sort by timestamp

Pros: writes are O(1), no precomputation.
Cons: reads are expensive (200 queries per feed load), bad at p99.

## Approach 2: Push (fan-out on write)

When user posts:
1. Look up everyone who follows them
2. For each follower, append the post to their feed cache (Redis sorted set)

When feed loads: read from Redis. O(1).

Pros: feed loads are blazing fast.
Cons: writes are O(followers). For a celebrity with 100M followers, single post = 100M Redis ops.

## Hybrid (industry standard)

- **Push for normal users** (< 10K followers)
- **Pull for celebrities**
- When loading feed, merge:
  - Pre-computed feed from Redis (push fanout)
  - Live query for celebrities the user follows (pull)
  - Sort merged result by timestamp

## Key data structures

```
Redis sorted set per user:
  Key: feed:{user_id}
  Score: post timestamp
  Member: post_id
  ZADD on push fanout. ZREVRANGE on feed load.

Cassandra/HBase for posts themselves:
  Partition key: post_id
  Reason: posts are append-only, immutable; columnar store is overkill
```

## Deep dive: celebrity threshold

- Threshold: 10K followers. Anyone with more is "celebrity".
- Tune based on observation: too low and we lose push benefit; too high and a single post causes a 10M-row write.

## Tradeoffs

- Push fanout is O(followers). Some teams use 100K threshold to keep this bounded; others use throttled batched fanout.
- Read freshness for celebrity posts: pull means posts appear immediately for celebs; push delay (~minutes) for normal users. Users mostly don't notice.

## What I'd ask

- Real-time requirement? (changes everything — pull is much closer to real-time)
- Ad insertion / sponsored posts? (adds a separate query path — usually handled by a "blender" service after the merge)
- Personalization / ranking? (out of scope for "timeline order" — ranked feed is a separate problem class involving an ML service)

## Tradeoffs you should be ready to defend (added 2026-04)

Interviewers often probe one specific tradeoff for 10+ minutes. Common ones in 2026:

- SQL vs NoSQL for the main store
- Sync vs async fanout for celebrity posts
- Cache invalidation strategy (TTL vs event-driven)
- Push vs pull notification delivery

Have a 2-sentence default position for each, plus an exception case where you would flip.
