# System design — the framework

Re-read this before every interview. The other pages are just applications of it.

## 5 steps, 45 minutes

### 1. Clarify (5 min)

Drive the scope. Interviewer is intentionally vague — your job is to define the problem.

Ask:
- **Users**: who, how many, what's the access pattern?
- **Reads vs writes**: is this read-heavy or write-heavy? By how much?
- **Latency**: what response time do users expect?
- **Consistency**: can it be eventually consistent?
- **Scope**: are we building this from scratch or extending? Do we care about cost?

Write down what you hear. Do NOT assume.

### 2. Estimate (5 min)

Capacity math. Even rough numbers ground the design.

- Users / day → QPS → peak QPS (3-5x average for B2C, 2x for B2B)
- Storage / day → storage / year
- Bandwidth

If the interviewer doesn't care, move on fast. Most do — it shows whether you've actually run a system.

### 3. High-level design (10 min)

Boxes and arrows. Client → load balancer → app servers → cache → database. Add async work (queue → workers) if needed. Add specialized stores (search, blob, CDN) if needed.

Keep it shallow. Don't go deep on any one component yet.

### 4. Deep dive (15 min)

Pick the 1-2 most interesting components and detail them. The interviewer usually steers you here — follow their lead.

For each:
- Data model (schemas, indexes)
- API contract (HTTP/gRPC/etc, key endpoints)
- Algorithms / data structures
- Failure modes + how you'd handle them

### 5. Tradeoffs + scale (10 min)

Where does this break? At 10x scale, what changes?

Discuss:
- Single point of failure → how to add redundancy
- Hot keys / hot partitions → how to shard
- Cache invalidation strategy
- Read replicas vs write fanout

## Red flags to avoid

- **Premature optimization** — don't propose sharding before you've shown a single DB approach
- **Buzzword soup** — don't say "Kafka" if you can't explain why over a simple queue
- **Avoiding tradeoffs** — every design has them; state them explicitly
- **Refusing to make a call** — interviewer will respect "I'd start with X and pivot to Y if I see Z" more than "depends"

## What interviewers actually score

Not whether you got the "right" answer (there usually isn't one). They score:

1. Did you understand the problem before designing?
2. Did you make decisions and justify them?
3. Do you know what breaks at scale, even if your answer is small-scale?
4. Could the other engineers on this team work with you?
