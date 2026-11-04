# HLD Prep — Session Trackes

Tracking file for system design interview prep. Covers what's been studied in depth, where the notes live, and what's still pending.

---

## Notes Files Map

### Concepts (`Concepts/`)

- `Concepts/numbers.txt` — Capacity estimation toolkit: scale ladder, data sizes, latency numbers, estimation recipe, base62 worked example.

- `Concepts/networking.txt` — Full networking stack: OSI, HTTP, REST/GraphQL/gRPC (Axis 1), SSE/WebSocket/long-polling (Axis 2), CDN, load balancers, caching strategies + eviction + invalidation (penetration/avalanche/stampede).

- `Concepts/TLS_JWT_Security.txt` — TLS (handshake, keys, certs, CAs, base64, FAQs: connection lifecycle, session keys, termination) and Authentication (Authorization header, JWT structure/issuing/payload, refresh tokens, validation at the API Gateway). Moved out of `networking.txt`.

- `Concepts/Amazon_SQS_SNS.txt` — AWS SQS: message lifecycle and the delete-as-commit model (vs Kafka offsets), visibility timeout, Standard vs FIFO, DLQ, concurrency and race conditions, failure scenarios, scaling, patterns, comparisons, practice questions, cheat sheet. SNS part to be added.

- `Concepts/Redis_Cache_Queue.txt` — Redis data types/ops, Redis Cluster (hash slots, sharding vs replication, gossip, failover), API Gateway, message queues (SQS/SNS/Kafka comparison).

- `Concepts/Kafka.txt` — Kafka deep dive: topics/partitions, producers, consumer groups, brokers/replication/leader election, offsets/delivery guarantees, retention, ordering, Zookeeper vs KRaft, Kafka vs SQS/RabbitMQ, failure modes.

- `Concepts/databases.txt` — Database notes with a recommended study order (relational vs NoSQL, when to use which).

- `Concepts/Cassandra.txt` — Cassandra / wide-column store: partition keys, where data lives, vs relational tables.

- `Concepts/HLD-Category.txt` — The 10 HLD problem categories, with cross-references to where each is covered.

---

## Topics Covered In Depth

### Foundations

- Capacity estimation methodology

- OSI layers, HTTP structure/headers, TCP vs UDP (why gaming uses UDP)

- Idempotency (POST vs PUT/DELETE) + idempotency-key pattern

- CDN mechanics — position in HLD, DNS routing, cache HIT/MISS at the edge

- Caching strategies (cache-aside/read-through/write-through/write-behind)

- Eviction policies (LRU/LFU/TTL) + real Redis defaults (noeviction, volatile-lru)

- Cache penetration / avalanche / stampede — full stampede deep-dive with numbers, distributed locks, fencing tokens, deadlock/premature-expiry edge cases

- TLS handshake, certs, chain of trust, base64 vs base62

### Axis 1 (API Shape) vs Axis 2 (Connection Persistence) — the core framing

Two orthogonal questions about any network call — don't treat them as 4 options to pick ONE from; a real system MIXES both axes.

**AXIS 1 — how is the request/response SHAPED?** (REST vs GraphQL vs gRPC)

- **REST**: nouns (resources) + HTTP verbs. Safe vs Idempotent table (GET/PUT/DELETE idempotent, POST is not — why retries are dangerous for POST specifically). Making POST idempotent in practice: the Idempotency-Key pattern (client-generated UUID header, server stores+returns result on retry) — real banking/payment systems use exactly this, layered ON TOP of DB transactions (idempotency key = retry-safety; DB transaction = concurrency-safety — two different problems).

- **GraphQL**: one endpoint, client shapes the query, solves over/under-fetching. Costs: no native HTTP/CDN caching (every request is a POST to one URL — no stable cache key), server-side N+1 still possible (fixed via dataloader/batching).

- **gRPC**: protobuf (binary tag+value, NOT key+value like JSON) + HTTP/2 (multiplexing, HPACK, bidirectional streaming). Tag & wire-type mechanics: tag byte = (field_number << 3) | wire_type; field NAMES never travel the wire, only numeric tags — this is WHY it's smaller than JSON. Best for internal microservice-to-microservice; poor browser support (needs gRPC-Web proxy).

- Real-world adoption: Meta/GitHub/Shopify/Netflix/Airbnb use GraphQL specifically when many DIFFERENT client types need different data shapes from the same backend.

**AXIS 2 — does the connection stay open, and who can push, and when?** (SSE vs WebSocket vs long polling)

- **Long polling**: repeated normal HTTP request/response, server holds the request open briefly, closes and reopens every cycle. Fallback for infra that blocks the other two (Socket.IO bootstraps with this before upgrading).

- **SSE**: one-way server->client ONLY, one long-lived chunked HTTP response (never finishes), plain HTTP throughout (no Upgrade handshake), AUTO-RECONNECT built into the browser's EventSource for FREE. Real use: AI chat token streaming (ChatGPT/Claude-style), notifications, live tickers.

- **WebSocket**: full-duplex, starts as HTTP, Upgrade handshake -> 101 Switching Protocols -> abandons HTTP entirely for RFC 6455 framing on the SAME TCP connection. NO auto-reconnect (must build it yourself — a real disadvantage vs SSE).

- **WebSocket's real costs** (why NOT default to it just because it's "more powerful"): (1) resource cost — held open for the WHOLE session, not freed like stateless HTTP; (2) STATEFUL = hard to load balance — connection pinned to one server, needs sticky sessions + a shared pub/sub layer for cross-server routing; (3) no native HTTP/CDN caching; (4) Upgrade handshake can be blocked by strict proxies/firewalls; (5) harder to debug (no curl-and-inspect). Principle: pay for the capability WHETHER you use it or not — choose the cheapest mechanism that satisfies the actual requirement.

- BOTH REST and WebSocket ride on the SAME transport (TCP) — WebSocket isn't a different transport, it's the SAME TCP connection repurposed after the handshake, used for an ongoing bidirectional stream instead of many short independent exchanges.

- Real device contrast: fast-twitch games (BGMI) skip TCP ENTIRELY and use raw UDP — TCP's guaranteed/ordered delivery becomes a LIABILITY for a shooter (head-of-line blocking forces processing a stale retransmitted packet before a fresher one already received) — a deeper-level swap than REST vs WebSocket, which are BOTH still TCP-based.

**Decision rule (Section 8.5, networking.txt)**: rare/simple updates -> polling. One-way server push sufficient -> SSE. True two-way, high-frequency -> WebSocket.

### Redis / Redis Cluster

- Core data types (string/hash/set/list/zset) and when to use each

- Redis Cluster: 16,384 hash slots, consistent hashing mechanics, slot-to-node lookup table (and why it's NOT a second hash), resharding, gossip protocol, quorum-based failover, client-side MOVED routing

- Sharding vs replication as independent, layered concerns

- Redis Pub/Sub mechanics (persistent subscribe connection, broker pushes)

- Redis's durability gap — why it's wrong as source of truth for critical data

### Kafka

- Topics/partitions, producers, consumer groups (partition = parallelism ceiling)
- One consumer group subscribing to multiple topics
- Fewer partitions than consumers (idle workers as failover standbys)
- How real systems size partition count (throughput-driven, over-provisioned upfront)
- Brokers, leader/follower per-partition, automatic failover, ISR
- Offsets — what they are, 3 purposes (progress tracking, replay, delivery guarantee mechanics)
- At-most/at-least/exactly-once — the exact commit-timing mechanic behind each
- Retention, log compaction, ordering (within-partition only)
- Zookeeper vs KRaft
- Kafka vs SQS/RabbitMQ/Pub-Sub — when to choose which
- Pull-based consumption (poll loop) vs push-based (Redis Pub/Sub, SNS) — contrasted directly
- Why "one topic per offline user" doesn't scale (partition/topic explosion)

### System Designs Done

1. **Instagram Feed** (Category 1: Feed/Timeline)
   - Push (fan-out-on-write) vs pull (fan-out-on-read), celebrity threshold
   - Fan-out worker internals: pagination, Redis pipelining, thread-pool parallelism
   - Kafka partition/consumer-group parallelism (2 independent layers of parallelism)
   - DB sharding keys per table, replica strategy per table
   - Full numbers pass: Redis storage/throughput, DB sizing, read/write QPS

2. **WhatsApp Chat** (Category 2: Real-time Messaging) — practiced by user, 2 iterations

   - Load balancing stateful WebSocket connections (LB scope = handshake only)

   - Cross-server delivery: Redis registry + pub/sub, full mechanics

   - Why gRPC doesn't fit this specific job (no discovery/broadcast)

   - Offline message delivery: durability gap in naive Redis-only design, industry-standard fix (Cassandra/DynamoDB per-user inbox, partition key = receiver_id)

   - Real WhatsApp's actual behavior (bounded retention, drops messages — not indefinite storage) — a real, documented tradeoff

   - FCM/APNs — trigger-only mechanism, NOT a delivery path, the 3 connection states

   - Kafka vs direct-write for CRUD persistence — decoupling delivery from persistence

   - Cassandra vs PostgreSQL — structural differences, when to use which, real company examples (Netflix/Instagram/Apple/Discord on Cassandra)

3. **Rate Limiter** (Category 6: Rate Limiting/Traffic Control) — practiced by user, 2 iterations

   - Problem statement: controlling per-client request volume, why it exists (abuse/DoS protection, quota enforcement, protecting downstream deps, cost control)

   - Key scoping: clientID+endpoint (not clientID alone) — matches "don't hit AN ENDPOINT more than X/min" requirement wording precisely; real systems often layer per-endpoint + per-client-global + per-IP limits simultaneously

   - Why multiple Rate Limiter Service instances are the default assumption, not an edge case — the naive local-counter design (each instance counts independently) silently lets a client 3x their limit across 3 instances

   - Redis atomic INCR as the coordination mechanism — single-threaded Redis means no distributed LOCK is needed here (unlike cache stampede), but ONLY if it's truly one atomic command, not a read-then-write pair

   - Fail-open vs fail-closed tension when Redis is fully down — "prefer consistency over availability" NFR implies fail-closed, but most real systems fail-open on rate limiters specifically (blocking all traffic for an outage is often worse than temporarily under-enforcing) — a decision that should be stated explicitly, not left implicit

   - Full numbers pass: RPM -> requests/sec -> Redis THROUGHPUT-driven node count (not memory-driven) — the key lesson: always check storage AND throughput independently, take whichever is larger; corrected the "requests/sec x bytes/request" memory-sizing mistake (wrong quantity — memory needs DISTINCT ALIVE KEYS at once, not raw throughput)

   - All 5 named algorithms: Fixed Window (boundary-burst flaw), Sliding Window Log (perfect but memory-heavy, stores every timestamp), Sliding Window Counter (2-counter weighted-blend approximation of the log), Token Bucket (deliberately allows bursts up to capacity), Leaky Bucket (strictly smooths to a constant rate, no bursts)

   - Decision: stuck with Fixed Window, consciously accepting the boundary- burst tradeoff for simplicity — a legitimate, defensible choice when named explicitly rather than left as an oversight

---

## Corrections / Lessons Learned Along the Way

(worth re-reading before an interview — these were real mistakes caught and fixed)

- Million/billion/trillion zero-count mix-up (10^6/10^9/10^12)

- Default DB row size is 0.5-1KB, not 12KB

- Peak vs average base-number confusion: using peak-concurrent (150M) instead of DAU (500M) for daily-volume calculations — corrupted write/sec and RPM figures

- A blanket 1-second TTL doesn't just reduce cache hit rate — it manufactures a stampede once per second on every hot key, permanently

- Consistent hashing produces ONE hash (key -> slot); slot -> node is a stored LOOKUP TABLE, never a second hash or `slot % node_count` (that would force a full reshuffle on every scale event)

- Celebrity accounts do NOT all land on one Redis node — different keys hash to different, unrelated slots/nodes; the real fix is reactive monitoring or a dedicated hot-key tier, not predicting which node in advance

- "One Kafka topic per offline user" mirrors the same over-granularity mistake as "one Redis node per celebrity key" — fixed number of partitions, hash-routed

- Kafka partitions have NO built-in per-key index — finding "all messages for user X" in a shared partition means full scan; wrong tool for that specific sub-problem

- Redis Pub/Sub is fire-and-forget — acceptable for live-delivery-to-online-user (no meaningful loss if the target server is unreachable anyway) but NOT acceptable as the only mechanism carrying anything durability-sensitive

- FCM/APNs is for "app not running but device online" — NOT "no internet" (a common misconception); it never carries the actual message content

- "Requests/sec x bytes/request" is the WRONG formula for Redis memory sizing — it measures throughput/data-flow, not what's actually stored at rest. Memory needs DISTINCT ALIVE KEYS at a given moment (bounded by TTL), which can be far smaller than raw request volume since many requests share the same key

- For a given workload, storage and throughput can have COMPLETELY different binding constraints — Instagram's feed cache was storage-bound (12TB -> ~60 nodes), Rate Limiter's Redis usage is throughput-bound (700MB is trivial, but 233K ops/sec peak needs ~3-4 nodes) — always calculate BOTH independently, never assume one dominates by pattern-matching to a previous design

- "Prefer consistency over availability" as a stated NFR can conflict with the PRACTICAL choice to fail-open during total Redis failure — naming this tension explicitly is a stronger interview answer than either ignoring it or blindly following the NFR into a design that takes down the whole API for an unrelated component's outage

---

## PENDING — Not Yet Covered

### Real interview-frequency data (verified, prachub.com ranking — mention count across 11 prep sources, methodology disclosed; treat as a proxy for prep-world consensus, not verified actual ask-frequency)

Tier 1 (top 10 by mention count):

1. URL shortener (11/11) — Amazon

2. Chat app (10/11) — Meta/OpenAI/Anthropic — **DONE** (WhatsApp)

3. News feed (10/11) — Meta/Google — **DONE** (Instagram, though Instagram's media/CDN pipeline specifically is kept as a SEPARATE question by this methodology's own rules — not yet covered)

4. Video streaming (10/11) — Google/Apple

5. Ride sharing (9/11) — Uber/Microsoft

6. Typeahead/autocomplete (9/11) — Meta/Google

7. Rate limiter (9/11) — OpenAI — **DONE**

8. File sync (8/11) — Microsoft (Dropbox/iCloud)

9. Web crawler (8/11) — Google

10. Notification system (7/11) — Amazon

### High priority — items NOT yet done, in recommended order

1. **URL shortener** — #1 most-mentioned overall. Groundwork already exists (base62 in numbers.txt, CDN caching, cache stampede) — should be a fast, consolidating pass, not fresh material. RECOMMENDED NEXT.

2. **Video streaming** (YouTube/Netflix) — #4. New territory: media/blob storage, transcoding, adaptive bitrate, CDN for large binary content (vs. just cache-control redirects, which is what's been covered so far).

3. **Ride sharing** (Uber-style) — #5. New territory: geospatial indexing (geohashing/quad-trees), proximity matching — a category not touched at all.

4. **Typeahead / autocomplete** — #6. New territory: inverted indexes, prefix trees (tries), ranking under latency constraints.

5. **File sync** (Dropbox/iCloud) — #8. New territory: conflict resolution, chunking/deduplication, sync protocols.

6. **Web crawler** — #9. New territory: politeness/rate-limiting per domain, dedup at scale, BFS/priority queue frontier management.

7. **Notification system** — #10. Partially adjacent to WhatsApp's FCM/APNs section, but as its OWN design question (multi-channel: push+email+SMS, user preferences, batching) — not yet done as a standalone problem.

### Categories from HLD-Category.txt not yet touched at all

- Category 5: Search/Indexing (search autocomplete, full-text search)

- Category 7: Ride-sharing/Location-based

- Category 9: Payments/Transactional (only touched idempotency-key piece so far, not a full payment system design — double-entry ledgers, distributed transactions not yet covered)

### Known gaps flagged during WhatsApp practice, not yet resolved

- Group chat fan-out mechanism (removed from scope per user's own descope decision — worth revisiting if group chat comes up in an actual interview)

- Message ordering guarantee — named as a requirement, no concrete mechanism designed yet (would reuse Kafka's per-partition-ordering concept, applied to per-conversation sequence numbers — discussed conceptually, not diagrammed)

- Delivery/read receipts — named as an extra requirement, no schema/mechanism designed yet

### Known gaps flagged during Rate Limiter practice, not yet resolved

- Redis-down fail-open/fail-closed — not yet explicitly decided/documented

- IP address field in the Redis schema — not yet removed or justified against the stated requirements (currently unresolved, marked "??" in the diagram)

---

## Suggested Next Session

Start with **URL shortener** (fast win, high-frequency, most groundwork already laid) → then pick one of Video Streaming / Ride Sharing / Typeahead to open new architectural territory (media pipelines / geospatial / search-indexing respectively — three genuinely different skill areas from what's been covered).
