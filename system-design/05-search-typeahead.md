# System design: Search typeahead (Google search box autocomplete)

## Scope

- Global, sub-100ms p99 response
- Suggestions ranked by popularity
- Updated frequently (trending queries within hours)
- Per-user personalization optional (v2)

## Capacity

- 10B queries / day → ~115K QPS average, ~500K QPS peak
- Each request has multiple prefixes typed (user types "g-o-o-g") → 4 typeahead requests per query → 2M typeahead RPS peak

## Data structure

Trie. Each node maps a character to children, with leaf-attached "top 5 completions" cached.

```
"go" → ["google.com", "go programming", "google maps", ...]
```

Trie + cached top-N is THE textbook answer here. The interviewer expects you to know it.

## Storage

- Trie in memory per server (~GBs at scale; fits)
- Persistent backing in Cassandra/etc for cold reloads

## Update flow

1. Logs of completed queries → daily batch job (or real-time streaming)
2. Aggregator counts query frequency per prefix
3. Pushes updates to trie servers

Real-time updates: only for the top ~1% of queries (the "long tail" can update daily).

## Architecture

```
Client (browser) ──fetch on keystroke──► CDN cache ──miss──► API
                                                              │
                                                  trie service (in-memory)
                                                              │
                                              backing store (rebuild on cold start)
```

The CDN matters because the SAME prefixes get typed millions of times — "h", "ha", "har" — they should never even hit the trie service.

## Deep dive: ranking

Top-N completions per prefix are pre-computed. Ranking signals:

- Frequency (most common)
- Recency (boost rising queries)
- User personalization (last v2 feature — bias toward their history)

For 1B users, personal trie per user doesn't fit. Use a hybrid: global trie + per-user "favorites" merged at request time.

## Tradeoffs

- Trie vs ngram index: trie is faster for prefix lookups; ngram is more flexible (fuzzy matches). Most typeahead systems use trie + a fuzzy fallback for "did you mean".
- Real-time vs batch: real-time is expensive. Many systems update daily; that's fine for non-trending queries.
- Top-5 vs Top-10 completions: more = more memory. Most products show 5.

## What I'd ask

- Languages / character sets? (changes the trie size significantly — Chinese is character-based, not Latin)
- Adult content filter? (separate layer; usually a blocklist applied at result time)
- Click-through measurement? (additional logging surface)
