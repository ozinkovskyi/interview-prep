# System design: URL shortener (TinyURL/bit.ly)

## Scope (assumptions)

- 100M new URLs/month → ~38 URLs/sec average
- Read:write 100:1 → ~3800 reads/sec average
- Latency p99 < 200ms for redirects
- URL lifetime: indefinite (configurable per user)
- Custom slugs supported

## Capacity math

- 100M URLs × 12 months = ~1.2B URLs/year
- 1.2B × 500 bytes/row (URL + metadata) = ~600 GB/year
- 5 years: ~3 TB. Single Postgres can handle this; sharding optional.

## High-level

```
Client → API → write to DB → return short URL
Client → CDN → cache miss → API → read from DB → return 301
```

CDN cache cuts >90% of reads. Backend DB only sees uncached + cache-busts.

## Key choice: ID generation

Three options:

| Option | Pro | Con |
|---|---|---|
| Auto-increment + base62 encode | Simple, sequential IDs | Enumeration vulnerability (scraping) |
| MD5/SHA hash of URL + suffix on collision | No coordination needed | Hash collisions, hard to dedupe |
| Pre-generated ID pool (TicketServer pattern) | Fast, decentralized | Operational complexity |

I'd start with **option 1** (auto-increment) for simplicity. Mitigate enumeration with rate limiting on the GET path.

## Schema

```sql
CREATE TABLE urls (
  id          BIGSERIAL PRIMARY KEY,
  short_code  TEXT UNIQUE NOT NULL,
  long_url    TEXT NOT NULL,
  user_id     BIGINT REFERENCES users(id),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  expires_at  TIMESTAMPTZ
);
CREATE INDEX urls_short_code_idx ON urls(short_code);
```

`short_code` is base62 of `id`. We expose `short_code` only; never the integer ID.

## Deep dive: scale to 10x

100x writes = ~3800 URLs/sec. Postgres can handle this with proper indexing + connection pooling, but it's where I'd consider sharding by hash of `short_code`.

100x reads = 380K reads/sec. Now the CDN absolutely matters. Add Redis cache layer in front of DB for cache misses to absorb traffic the CDN doesn't catch.

## Tradeoffs

- Auto-increment IDs vs UUIDs: chose readability + space efficiency (base62 is ~6-7 chars) over UUIDs (24+ chars). Tradeoff is enumeration risk.
- One global DB vs sharded: chose simple. At 10x I'd shard.
- CDN edge: chose Cloudflare-style edge cache for redirects. Cheap and effective.

## What I'd ask the interviewer

- Does the shortened URL need to be stable across server failures? (yes → eventual consistency on writes is fine, strong consistency on reads from same writer)
- Are there security requirements (no malware, phishing detection)? (changes the design significantly — adds a queue + scanner)
- Custom domain support? (changes routing significantly)
