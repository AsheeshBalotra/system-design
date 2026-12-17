# System Design Notes

My HLD (system design) notes for SDE 2 interviews. This file gives every new session the context: who I am, how the repo is laid out, how to write and edit notes, how I like to work, and where my prep stands.

## Formatting

[`Notes-Formatting.md`](../Notes-Formatting.md) is the main source for how notes are written, structured and formatted. Section 11 covers system design notes. Follow it for every change in `Concepts/`. The next line loads it into every Claude Code session started here:

@../Notes-Formatting.md

## Who I am and the goal

- Backend developer, ~5 years at Amazon, preparing for **SDE 2 interviews** at product companies.
- Focus is **HLD**. Explain at that level, with Amazon / AWS-flavoured examples.

## Repo layout

`Concepts/`: one Markdown file per topic, in the `Notes-Formatting.md` style.

| File                         | Covers                                                                                                              |
|------------------------------|---------------------------------------------------------------------------------------------------------------------|
| `HLD-Category.md`            | the 10 problem categories, the techniques for each, and which design folder covers each                             |
| `numbers.md`                 | capacity estimation, latency numbers, per-resource capacity, base62, throughput / bandwidth / Little's Law          |
| `networking.md`              | approach, HTTP, REST / GraphQL / gRPC, CDN (section 9), SSE / WebSocket / WebRTC, load balancer, API gateway        |
| `databases.md`               | ACID, WAL, indexes, SQL vs NoSQL, DynamoDB, S3, replication, sharding, IDs, 2PC, CDC, geohash, SQL querying         |
| `Cassandra.md`               | wide-column stores: partition / sort keys, replication, consistency, Cassandra vs DynamoDB                          |
| `Redis_Cache.md`             | Redis types, cluster, Redis in system design, distributed locks, caching (section 9)                                |
| `Kafka.md`                   | partitions, consumer groups, durability, delivery guarantees, idempotency, Kafka vs SQS / SNS                       |
| `AWS_SQS.md`                 | SQS lifecycle, visibility timeout, Standard vs FIFO, DLQ, idempotency (SNS still to be added)                       |
| `ElasticSearch.md`           | inverted index, analysis, relevance, vector search, keeping search in sync, CQRS                                    |
| `TLS_JWT_Security.md`        | crypto definitions, TLS handshake, login flow, JWT, refresh tokens                                                  |
| `AWS_Basics.md`              | AZs, ECS, ALB, Lambda, API Gateway, RDS / DynamoDB, SNS / EventBridge / Kinesis, idempotency, VPC / IAM, OpenSearch |
| `AI_Integration.md`          | LLM calls, RAG, vector search, hybrid search (AI integration prep)                                                  |
| `AI_Integration_Progress.md` | module and lesson progress for the AI integration notes                                                             |
| `Servers_Connections.md`     | ports, sockets, threads, blocking vs event loop, Tomcat / Spring / Node, pools, SSE, chat server sizing             |

`Designs/<System>/`: one folder per practised design, with a requirements file, notes, and an Excalidraw diagram plus its exported PNG. `README.md` lists every design with its main focus.

`AWS-local.md`: roadmap for learning the AWS stack on localhost with Floci, through one order-processing project (code lives in its own repo).

## Rules for editing my notes

- **I trim my notes by hand. Never re-add anything I deleted.** Re-read the file before every edit, and edit only the lines I asked about.
- **Section numbers are linked:** `Concepts/` files link to each other by section number, and the `Designs/` notes link into `Concepts/` (for example `Concepts/networking.md §10.5`). If you renumber or rename a section or file, update the contents and every cross-reference.
- **`Designs/`:** files stay `.txt`, and change them as little as possible. Only the per-design notes files (e.g. `whatsapp-notes`, `youtube-concepts`) may be `.md` in the `Notes-Formatting.md` style; requirement files (e.g. `whatsapp.txt`, `Payments-req.txt`) stay `.txt`.
- Don't leave backup or diff files around. Use the session scratchpad for temporary work.
- Commit only when I ask.

## How I write notes

These are on top of `Notes-Formatting.md`:
- **Concise, not superficial.** Remove unnecessary words, not necessary explanations. I should understand a concept from the notes alone, without going back to the source. Brief for simple concepts, fuller for complex ones.
- **Concept sections follow What → Why → How → When:** what it is → the problem it solves → how it works, step by step → when to use it (use cases, limits, trade-offs, alternatives).
- Teach the **why, the failure cases and how to choose**, not only definitions.
- Flag uncertainty instead of guessing. Before finishing, re-check that the notes are still complete and easy to revise.

## How I like to work with you

- Explain a concept in chat first; I then ask you to add it to the notes.
- If you see a better flow or structure, **tell me first** and wait for my OK.
- Keep answers short and structured. Give a recommendation, not a long list of options. Show a diff only when I ask.
- **Mock interviews** are welcome: ask one question at a time, then give feedback on my answer. Be interviewer **and** teacher: don't rush me, give hints rather than answers, and clear my doubts before moving on. Ask each question at the stage it belongs to:

  | Stage                    | Ask about                                  | Park until later                                            |
  |--------------------------|--------------------------------------------|-------------------------------------------------------------|
  | Requirements / estimates | scope, numbers, NFRs                       | how anything is built                                       |
  | Entities / API           | what exists, request / response shape      | internals behind the API                                    |
  | Data model               | tables, key fields, keys, which DB and why | flows, races, locking, failure handling, extra audit fields |
  | HLD                      | services, request flow, sync vs async      | fine-grained failure cases                                  |
  | Deep dives               | consistency, races, fault tolerance, audit | —                                                           |

- **Design reviews:** give a rating and a list of gaps, grouped as critical, important and polish.
- When we finish a topic, update "Progress" below.

## Design practice order

Requirements (functional / non-functional) → scale numbers + estimates → core entities → API specs → data model → HLD diagram → deep dives (bottlenecks, failures, trade-offs).

- Review my designs against this order.
- For the diagram, read the exported PNG in the design folder, not the `.excalidraw` file.

## Progress

Last updated 2026-12-13.

- **Concepts done:** everything in the table above except `AI_Integration.md`. `AWS_Basics.md` was finished on 2026-12-13. `Concepts/` was converted to Markdown on 2026-11-14.
- **Concepts in progress:** `AI_Integration.md`. Leave it out of formatting passes until it is finished.
- **Designs done in depth:** Payments (UPI; ~97% done, optional: a circuit breaker for an NPCI outage and the daily-limit check), WhatsApp, Instagram feed, Rate Limiter, Uber, YouTube.
- **Designs at first pass:** TicketMaster, Dropbox, Tinder, LeetCode.
- **Next up**, by interview frequency (mentions across 11 prep sources, prachub.com):
  1. URL shortener (11/11): the recommended next design. base62, CDN caching and cache stampede are already in the notes.
  2. Typeahead / autocomplete (9/11): tries, inverted index, ranking under latency limits.
  3. File sync, full design (8/11): conflict resolution, chunking / dedup, sync protocol. Dropbox is only at first pass.
  4. Web crawler (8/11): per-domain politeness, dedup at scale, frontier queue.
  5. Notification system (7/11): multi-channel (push, email, SMS), preferences, batching.

Open gaps:
- **WhatsApp:** group chat fan-out (descoped), the message-ordering mechanism (per-conversation sequence numbers, discussed but not designed), delivery / read receipts.
- **Rate Limiter:** the Redis-down fail-open vs fail-closed decision is still open; the IP address field in the Redis schema is unjustified (marked "??" in the diagram).
- **Missing from the notes, though discussed before:** ZooKeeper vs KRaft (Kafka); why fast games use UDP instead of TCP (head-of-line blocking); the GraphQL dataloader fix for N+1; SNS in `AWS_SQS.md`.

## Mistakes I made in practice

Re-read these before an interview:
- **Number scale:** million / billion / trillion = 10^6 / 10^9 / 10^12. A default DB row is 0.5–1 KB, not 12 KB.
- **Base numbers:** use DAU for daily volumes, not peak concurrent users.
- **Size storage and throughput separately**, and take whichever needs more nodes. The feed cache was storage-bound (12 TB → ~60 nodes); the rate limiter was throughput-bound (700 MB, but 233K ops/sec → ~3–4 nodes).
- **Redis memory = distinct live keys at once** (bounded by TTL), not requests/sec × bytes per request.
- A blanket 1-second TTL creates a stampede on every hot key, once per second.
- **Consistent hashing / Redis slots:** one hash (key → slot); slot → node is a stored lookup table, never a second hash or `slot % node_count`.
- **Hot keys:** celebrity keys hash to unrelated nodes. The fix is monitoring or a hot-key tier, not predicting the node. Likewise, "one Kafka topic per user" or "one Redis node per celebrity" is over-granular: use a fixed set of partitions, hash-routed.
- Kafka partitions have no per-key index: "all messages for user X" in a shared partition means a full scan.
- Redis Pub/Sub is fire-and-forget: fine for live delivery to online users, never the only path for anything durable.
- FCM / APNs is for "app not running but device online", not "no internet", and it never carries the message content.
- Name the tension when an NFR ("prefer consistency") conflicts with a practical choice (fail open when Redis is down), instead of ignoring it.
