# HLD Prep — Context for Claude

Read this at the start of a session so you know what we are doing and how I like to work.

## 1. Who I am and the goal
- Backend developer, ~5 years at Amazon, preparing for **SDE 2 interviews** at product companies.
- Focus is **HLD (system design)**. Explain at that level, with Amazon/AWS-flavoured examples.

## 2. Folder layout
Root: `/Users/krix/Desktop/Job_Prep/gitHub/System_Designs/`

`Concepts/` — topic notes (`.txt`):
| File | Covers |
|---|---|
| `Amazon_SQS.txt` | SQS: lifecycle, visibility timeout, FIFO, DLQ, idempotency (SNS to be added) |
| `Cassandra.txt` | NoSQL wide-column: partition / sort key design, hot partitions, quorum, LSM, SQL vs NoSQL, Cassandra vs DynamoDB |
| `databases.txt` | ACID, WAL, indexes, SQL vs NoSQL, DynamoDB, S3, replication, sharding, 2PC, CDC, file upload, geohash, SQL querying |
| `ElasticSearch.txt` | Elasticsearch + CQRS |
| `HLD-Category.txt` | the 10 problem categories + which design folder covers each |
| `Kafka.txt` | Kafka: partitions, groups, durability, delivery guarantees, idempotency; general idempotency vs dedup definitions |
| `networking.txt` | approach, HTTP, REST, CDN (7.1.5), GraphQL, gRPC, SSE / WebSocket, load balancer, API gateway |
| `numbers.txt` | capacity estimation, latency numbers, base62 |
| `Redis_Cache.txt` | Redis types, cluster, Redis in system design, distributed lock, caching (Part E) |
| `TLS_JWT_Security.txt` | abbreviations table, core crypto definitions (encryption, hash, signature, CA), TLS handshake, POST /login password flow, JWT, refresh tokens |

`Designs/<System>/` — one folder per practised design (requirements file, Excalidraw diagram + exported PNG, design notes):
`Dropbox/`, `Facebook-Instagram/`, `LeetCode/`, `Payments/`, `Rate-Limiter/`, `TicketMaster/`, `Tinder/`, `Uber/`, `WhatsApp/`, `YouTube/`.

## 3. Hard rules for editing my notes
- **I trim my notes by hand. Never re-add anything I deleted.** Re-read the file before every edit and edit only the lines I asked about.
- **Never remove my 🌟 emojis.**
- Don't leave extra backup or diff files around. Use the session scratchpad for temporary work.

## 4. Note style I like
- **Concise, not superficial.** Remove unnecessary words, not necessary explanations. I should understand a concept
  from the notes alone, without going back to the source.
  - Cut repetition and filler; keep precise definitions, reasoning, examples and nuances. Brief for simple concepts, fuller for complex ones.
  - Improve flow and headings only where it helps. Flag uncertainty instead of guessing.
  - Before finishing, re-check the notes are still complete and easy to revise.
- **File layout:** title banner → 📚 table of contents → 🔥 one-page cheat sheet → numbered sections with sub-numbers (7.1, 7.2).
- **Short lines** (~100–120 characters). Break long explanations into indented sub-lines instead of one long sentence.
  - No useless line breaks: keep one sentence or bullet on one line. Break only between ideas, or when a line goes well past ~120 characters.
- **Box tables** (┌─┬─┐) instead of loose aligned text.
- **Emojis:** 🌟 / 🌟🌟 / 🌟🌟🌟 on important headings; ✅ what it gives, ⚠️ the risk, ❌ when not to use, 🎯 use-it-for and "INTERVIEW ONE-LINER".
  - Bullet points start with 🔹, not a plain •.
- **Abbreviations:** write the full form at the first use in a file, e.g. PII (Personally Identifiable Information).
- **Concept sections follow ❓ WHAT → ❓ WHY → ❓ HOW → ❓ WHEN** (all four use ❓): what it is (definition, core idea) → why it exists
  (the problem it solves) → how it works step by step → when to use it (use cases, limits, trade-offs, alternatives).
  First applied to `databases.txt` Part 9 (2026-11-01).
- Plain definitions over **analogies**
- Teach the **why, failure cases and how to choose**, not only definitions.
- Questions I ask while learning get written into the notes (as 🤔 Q / 💡 A, or as an explanation in the right section).
- When I move or rename a section or file, update the table of contents and the cross-references.

## 5. How I like to work with you
- Explain the concept in chat first, then I ask you to add it to the notes.
- If you think there is a better flow or structure, **tell me first** and wait for my OK.
- Keep answers short and structured. Give a recommendation, not a long list of options.
- Show a diff only when I ask for one.
- Mock interviews are welcome: ask one question at a time, then give feedback on my answer.
  - Be interviewer AND teacher: don't rush me, give hints not answers, and clear my doubts before moving on.
  - Ask each question at the stage it belongs to. Don't pull later-stage questions into an earlier stage — it slows the design down.
    | Stage | Ask about | Park until later |
    |---|---|---|
    | Requirements / estimates | scope, numbers, NFRs | how anything is built |
    | Entities / API | what exists, request / response shape | internals behind the API |
    | Data model | tables, key fields, keys, which DB and why | flows, races, locking, failure handling, extra audit fields |
    | HLD | services, request flow, sync vs async | fine-grained failure cases |
    | Deep dives | consistency, races, fault tolerance, audit detail | — |
- I like design reviews with a rating and a prioritised list of gaps (🔴 critical / 🟠 important / 🟡 polish).
- When we finish a topic, update section 7.

## 6. Design practice framework
- Order I follow for each design:
  Requirements (functional / non-functional) → scale numbers + estimates → core entities → API specs
  → data model → HLD diagram → deep dives (bottlenecks, failures, trade-offs).
- Review designs against this order. For the diagram, read the exported PNG in the design folder
  (not the `.excalidraw` file).

## 7. Progress so far

| Topic | Status |
|---|---|
| Redis | ✅ done (cluster, slots, failover, caching, system-design usage) — `Concepts/Redis_Cache.txt`; Redis GEO in `Designs/Uber/Uber-notes.txt` §4 |
| Kafka, SQS | ✅ `Concepts/Kafka.txt`, `Concepts/Amazon_SQS.txt` |
| S3 / blob storage | ✅ `Concepts/databases.txt` Part 7 |
| Cassandra, NoSQL key design, SQL vs NoSQL | ✅ `Concepts/Cassandra.txt` (data model, keys, replication, leaderless + gossip, consistency levels, routing, write/read path, fault tolerance, Cassandra vs DynamoDB) |
| Elasticsearch + CQRS | ✅ `Concepts/ElasticSearch.txt` |
| API gateway, networking | ✅ `Concepts/networking.txt` |
| CDN | ✅ `Concepts/networking.txt` 7.1.5 (origins, cache key, freshness, what to cache) |
| Uber / ride sharing | ✅ done — `Designs/Uber/` (HLD + location notes: geohash, PostGIS, quadtree, Redis GEO) |
| YouTube / video streaming | ✅ notes + HLD (rated ~8/10 after fixes) — `Designs/YouTube/` |
| Notes clean-up (all `Concepts/`) | ✅ 2026-10-29: emojis, contents lists + cheat sheets, box tables, duplicates removed, stale refs fixed |
| Payments (UPI) | ✅ core design done (~97%, 2026-11-02) — `Designs/Payments/` (req file updated: APIs A–D, data model, sharding; notes §4 Pass 1 mistakes, §5 slow NPCI, §6 Pass 2 mistakes + questions). Optional left: circuit breaker for NPCI outage, daily-limit check |
