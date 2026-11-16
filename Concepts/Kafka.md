# Kafka Notes (System Design interviews)

**Abbreviations**
- **DLQ:** dead-letter queue
- **DLT:** dead-letter topic
- **FIFO:** first in, first out
- **ISR:** in-sync replicas
- **MSK:** Amazon Managed Streaming for Apache Kafka
- **PID:** producer ID
- **RF:** replication factor
- **SNS:** Simple Notification Service
- **SQS:** Simple Queue Service

Kafka: a retained, partitioned, append-only log. Related: `Amazon_SQS.md` (managed queues), `databases.md` (replication and quorums, section 8).

## Contents

1. What Kafka is and why it exists
2. Topics, partitions and offsets (the data model)
3. Producers
4. Consumers and consumer groups
   - 4.1 Rebalancing: how it works, its types, and why progress is not lost
5. Brokers, replication and leader failover
6. Durability: acks, ISR and min.insync.replicas (important)
   - 6.1 When the producer gets its ack
   - 6.2 Why acks=all + ISR election prevents loss
   - 6.3 The standard production setting, and how to choose
7. Commits and delivery guarantees (important)
8. Idempotency: idempotent producer and idempotent consumer (important)
   - 8.1 Idempotent producer (important)
   - 8.2 Idempotent consumer (important)
9. Ordering rules
10. Retention and log compaction
11. Common failure modes
12. Mistakes card (important)
13. Applying Kafka: reasoning frameworks
    - 13.1 Designing a topic
    - 13.2 Choosing a delivery guarantee
    - 13.3 Kafka vs SQS
    - 13.4 Diagnosing a problem
    - 13.5 Practice scenarios
14. Comparison with other services: SQS, SNS, Kafka
15. FAQs: quick recall

## Cheat sheet

The model (sections 1–2):
- Kafka = a retained, partitioned, append-only log. Consuming does **not** delete → many consumer groups + replay.
- Topic = a named channel → partitions (ordered lanes that hold the messages) → offset = a message's position in **one** partition.
- A message's address = topic + partition + offset.

Producer (section 3):
- The **producer** picks the partition: key → hash(key) % N (same key = same partition = ordered per key); no key → round-robin / sticky batching (no ordering).
- A busy key = a hot partition. Adding partitions remaps keys (order can break; partitions can never be reduced).

Consumers and groups (section 4):
- Within a group, each partition has exactly **one** consumer. Parallelism ceiling = partition count; extra consumers sit idle (standbys).
- Same group = share the work. A new group = gets every message again, with its own offsets.
- Committed offset = the **next** message to read, kept in `__consumer_offsets` (not in the consumer, not in the partition).
- **Rebalance** = reassign who reads which partition. No data lost, no message remapped (4.1).
  - Triggers: join / leave / crash / missed heartbeat / slow poll / deploy. Cost: a pause (eager) + duplicates.
  - Reduce: cooperative rebalancing, static membership, tuned timeouts, commit before partitions are revoked.

Durability, the safe setup: RF = 3, min.insync.replicas = 2, acks = all (section 6):
- ISR = replicas caught up with the leader; only ISR members can become leader.
- acks=all = wait for every ISR member. min.insync.replicas = the smallest ISR allowed to accept a write (otherwise NotEnoughReplicas).
- 1 broker down: fine. 2 down: writes refused, nothing acknowledged is lost.
- min.insync=1 → acks=all degrades to "leader only". acks=1 / 0 only for loss-tolerant data.

Delivery guarantees, three layers, the weakest wins (section 7):
- Producer (acks / retries / idempotence) → broker (RF / ISR) → consumer (when the offset is committed).
- Commit **before** processing = at-most-once (may lose, never duplicates). Commit **after** = at-least-once (never loses, may duplicate).
- Exactly-once = idempotent producer + transactions + read_committed, inside Kafka only.
- Default recipe: acks=all + idempotent producer, commit after processing, idempotent consumer.

Idempotency (section 8):
- **Idempotent producer:** PID (from the broker) + epoch + a per-partition sequence number kept in memory; the broker drops sequence numbers it has already accepted. It covers retries within **one** producer session only (restart → new PID). It is **not** a business id.
- **Idempotent consumer:** record a unique business event id in the **same** transaction as the side effect (unique constraint), so a replay is skipped; or use upserts / SET operations; pass an idempotency key to external APIs. The "seen" record must be durable.

Ordering and retention (sections 9–10):
- Order exists only inside a partition → use the entity id as the key.
- Retention (default 7 days) enables replay; log compaction keeps only the latest value per key.

Failures (section 11):
- Lag on **all** partitions → slow or too few consumers, slow downstream, rebalances, a producer spike. Lag on **one** partition → a hot key or a poison message.
- Poison message (Kafka has no per-message ack / skip): classify → limited retries (retry topics) → dead-letter topic + commit → alert → fix + replay.

Sizing, rules of thumb (13.1):
- Partitions = the **larger** of (MB/s ÷ ~10 MB/s per partition) and (events/s ÷ events/s one consumer handles); add headroom.
- Storage = MB/s × seconds kept × RF.

Kafka vs SQS / SNS (section 14):
- SQS = a managed job queue (per-message ack, retry, DLQ; no replay). SNS = push fan-out, stores nothing. SNS + SQS = fan-out with durable buffers.
- Kafka = replay, very high throughput, many independent consumer groups, per-key ordering.

Top mistakes to avoid (section 12):
- Ordering is per partition only · partitions ≠ fault tolerance (replication is) · the **producer** picks the partition · a rebalance loses no data · at-most-once never duplicates · acks=all = all **in-sync** replicas · exactly-once stops at Kafka's edge.

## General definitions: idempotency vs deduplication

Remember these throughout the notes:
- **Idempotency:** an operation is idempotent if doing it once or many times has the **same** effect as doing it once (e.g. `SET status = 'SHIPPED'`).
- **Deduplication:** detecting that an item was already seen (usually by its unique id) and **skipping** the repeat, so it is processed only once.
- Idempotency is the **goal**, and deduplication is **one way** to reach it.

|                                    | Idempotency                                              | Deduplication                                                 |
|------------------------------------|----------------------------------------------------------|---------------------------------------------------------------|
| What it is                         | A **property** of an operation or system                 | A **technique** you apply                                     |
| How it works                       | The operation is safe to repeat, so repeats are harmless | Remember the ids you have handled and **skip** repeats        |
| Needs a stored record of seen ids? | Not necessarily                                          | Yes: it must remember what it has seen                        |
| Example                            | `SET status = 'SHIPPED'`                                 | A processed_events table with a unique constraint on event_id |

- The question each one answers: idempotency, "If this runs twice, is the end result the same as running it once?"; deduplication, "Have I already seen this message or request?".

---

## 1. What Kafka is and why it exists

**Kafka:** a distributed, durable, append-only **log**. Many producers write to it; many consumers read from it independently.

The key difference from a queue: **consuming does not delete**. Messages stay until the retention period ends, so:
- many independent consumer **groups** can read the same data at their own pace,
- you can **replay** history by moving a consumer's offset back.

Built for high-throughput, replayable event pipelines, not simple one-off job queues.

|                    | Traditional queue (SQS, RabbitMQ) | Kafka                                               |
|--------------------|-----------------------------------|-----------------------------------------------------|
| After consuming    | Message deleted                   | Message kept until retention expires                |
| Who gets a message | **One** consumer                  | **Every** consumer group (one consumer within each) |
| Replay             | No                                | Yes (reset the offset)                              |
| Per-message ack    | Yes (retry + DLQ built in)        | No: progress is one offset per partition            |
| Ordering           | FIFO queues only                  | Per partition                                       |

**Why Kafka is fast** even though it writes to disk: sequential appends (disk is fast when written in order), the OS page cache, zero-copy sends to consumers, batching + compression, and partitions spreading the load.

---

## 2. Topics, partitions and offsets (the data model)

**Topic:** a named channel for one kind of message (e.g. "new_post_events"). Producers write **to** it; consumers read **from** it.

**Partition:** one ordered, append-only lane inside a topic. The messages actually **live** in the partitions; the topic is just the name.

**Offset:** a message's position number inside **its** partition (0, 1, 2, ...). It never changes, and it is per partition (each lane counts from 0).

Example, one topic with three partitions:
```
Topic: new_post_events
  Partition 0:  [0] [1] [2] [3] ...          ← numbers = offsets
  Partition 1:  [0] [1] [2] ...
  Partition 2:  [0] [1] [2] [3] [4] ...
```

- Every message goes into exactly **one** partition. To point at one message you need topic + partition + offset.

Why split into partitions:
1. **Parallelism:** different partitions are written and read by different machines at the same time.
2. **Scale:** a topic can outgrow one machine, because partitions sit on different brokers.
3. (Side effect) **Order** exists only inside a partition: see section 9.

**Risk:** partitions do **not** give fault tolerance. Copies of each partition on other brokers do (section 5).

---

## 3. Producers

**Producer:** anything that publishes messages (app server, service, script). It, never the consumer, decides which partition each message goes to.

| Key given?      | Partition chosen by           | Ordering                                                       |
|-----------------|-------------------------------|----------------------------------------------------------------|
| Yes (usual)     | hash(key) % partition count   | Guaranteed **per key** (same key → same partition)             |
| No              | Round-robin / sticky batching | None across messages                                           |
| Explicit number | The producer's own choice     | Within that partition only (rarely used: loses auto-balancing) |

**With a key:** key = author_id → all of one author's posts land in one partition, in send order. Use it when related messages must stay in order (one user, one order, one driver).
- **Risk:** a very busy key (a celebrity account) sends everything to **one** partition → a hot partition.

**Without a key:** Kafka just balances load.
- **Round-robin:** message 1 → P0, 2 → P1, 3 → P2, 4 → P0 ...
- **Sticky batching** (the modern default): stay on **one** partition until the batch is full (`batch.size`) or `linger.ms` expires, send the batch in one request, then switch partition. Bigger batches = fewer requests, better compression, more throughput, and the load still evens out over time.
- Use it when the order between messages doesn't matter (logs, metrics, independent events).

**Risk:** adding partitions later changes hash(key) % N → existing keys can move to another partition and lose their order (section 4, "Sizing partitions").

Durability of a send is controlled by acks (section 6).

---

## 4. Consumers and consumer groups

**Consumer group:** a set of consumers that share the work of reading a topic.
- **The rule:** within one group, each partition is read by **exactly one** consumer (so a partition can't be split between two readers: that would break its order).

Committed offset (progress marker) vs message offset (position):
- Each group stores, per partition, the offset of the **next** message to read (= last processed + 1) in the internal topic `__consumer_offsets`.
- After a crash / restart, a consumer asks Kafka where it left off and resumes there: no memory of its own is needed. (How it survives a rebalance: 4.1.)

Partition count = the parallelism ceiling:
- 3 partitions, 5 workers → P0→A, P1→B, P2→C; D and E sit **idle** (connected, zero messages). More workers can't raise the ceiling; more partitions can.
- Idle consumers are **hot standbys**: if A crashes, P0 moves to idle D automatically. A **small** buffer of extras = failover readiness; beyond that it's waste.
- A standby shortens recovery but does **not** prevent the rebalance (4.1).

One group, multiple topics:
- Group "fanout-workers" (A, B, C) subscribes to new_post_events (3 partitions) and new_comment_events (2 partitions).
- The same rule applies over the **combined** partition pool: P0→A, P1→B, P2→C for posts; P0→A, P1→B for comments. So one worker may serve several topics, and its code must branch on the message's topic.
- Use it when one pipeline reacts to several related event types.

Sizing partitions (e.g. Instagram-scale fan-out):
- Set the partition count **up front** from the required throughput: ~1,900 posts/sec ÷ ~10 posts/sec per consumer ≈ 190 consumers → at least ~190 partitions.
- Teams over-provision, because changing it later is risky:
  - partitions can only be **increased**, never decreased;
  - hash(key) % N changes → existing keys may move → per-key order can break during the switch;
  - old messages are **not** redistributed (they stay where they were).
- But more partitions also cost more: file handles, replication state, slower rebalances. Not "just pick a huge number".
- Before adding partitions, check that the consumers are really the bottleneck (slow processing, a slow downstream DB, small batches).

### 4.1 Rebalancing: how it works, its types, and why progress is not lost

**What:** the group reassigns partitions among its consumers (rule: each partition has exactly **one** consumer in the group).
- **Risk:** it changes **who reads which partition** (the consumer side). It does **not** change which partition a message is in (the producer's hash), and it loses **no** data.

When it happens (triggers):
- a consumer joins or leaves the group, or crashes;
- a consumer stops sending heartbeats (`session.timeout.ms`);
- a consumer takes too long between polls (`max.poll.interval.ms`): slow processing looks like a crash;
- rolling deployments; partition-count or subscription changes.

How it works, who is involved:
- **Group coordinator:** one broker that manages the group (the broker leading the `__consumer_offsets` partition that the group id hashes to). Consumers send it heartbeats; it detects failures.
- **Group leader:** one consumer in the group that computes the new assignment using a partition assignor (range, round-robin, sticky, cooperative-sticky). Newer Kafka versions can do this on the broker side instead.

How it works, step by step (6 partitions; A has P0–P1, B has P2–P3, C has P4–P5; C crashes):
1. **Detect:** C stops sending heartbeats; after `session.timeout.ms` the coordinator declares it dead.
2. **Re-join:** the coordinator tells the remaining members to re-join the group (JoinGroup / SyncGroup).
3. **Reassign:** the assignor splits the 6 partitions among the live consumers, e.g. A: P0, P1, P4; B: P2, P3, P5 (an idle standby D would take C's partitions instead).
4. **Fetch:** for each newly assigned partition, the new owner asks Kafka for the group's last **committed offset**.
5. **Resume:** it continues reading from that offset.

**Where the committed offset lives, and why it is not lost:** it is **not** stored in the consumer and **not** inside the data partition. Kafka stores it in an internal topic, `__consumer_offsets`:
```
key   = (group id, topic, partition)        value = the committed offset
P4 (data partition):   [0][1][2][3][4][5][6][7] ...        ← the messages stay here
__consumer_offsets:    (group, topic, P4) → 5              ← the group's progress, stored separately
```

- The topic is replicated (RF 3 in production) and compacted, so only the latest value per key is kept.
- A crashed consumer takes nothing with it: progress sits in Kafka, so whoever gets P4 starts at 5.
- **Limits:** a brand-new group with no committed offset starts from `auto.offset.reset` (earliest or latest); the committed offsets of a group that stays inactive are eventually expired (`offsets.retention.minutes`, default 7 days).

What can go wrong: duplicates, not loss:
- The new owner resumes at the last **committed** offset, so messages the dead consumer processed **after** its last commit are processed again (at-least-once).
- How many repeat depends on how often it commits (`enable.auto.commit` + `auto.commit.interval.ms`, or a manual commitSync / commitAsync).
- An idempotent consumer makes the repeats harmless.

Is the failed consumer "replaced"? Not one-to-one:
- Kafka does not create a replacement; it **redistributes** the partitions among the remaining consumers.
- A restarted instance simply **joins** the group, which triggers another rebalance, then gets partitions.
- Idle standbys shorten recovery but do **not** prevent the rebalance.

Types of rebalancing:
- **Eager (classic):** every consumer stops and gives up **all** its partitions while the group re-forms, then everything is reassigned → the whole group pauses (a lag spike).
- **Cooperative (incremental):** only the partitions that must **move** are revoked and reassigned (done in more than one round); the others keep processing → a much smaller pause. Use the cooperative-sticky assignor.
- **Static membership:** give each consumer a fixed `group.instance.id`; a quick restart that returns within the session timeout does **not** trigger a rebalance at all.

**Costs:** the group pauses (eager); uncommitted messages are re-read (duplicates); stateful consumers lose their in-memory state or cache.

**Reduce it:** cooperative rebalancing; static membership; tune `session.timeout.ms` / `max.poll.interval.ms` / `heartbeat.interval.ms`; commit offsets before partitions are revoked; shut down gracefully; keep per-poll processing short.

**Interview one-liner:** "When a consumer dies, the group coordinator notices the missed heartbeats and triggers a rebalance that reassigns its partitions to the remaining consumers. Progress isn't lost: committed offsets live in Kafka's `__consumer_offsets` topic, so the new owner resumes from the last committed offset. Messages processed after that commit are re-read, which is why consumers must be idempotent."

---

## 5. Brokers, replication and leader failover

**Broker:** one Kafka server. A **cluster** = many brokers.
- Kafka is its own separate cluster, not embedded in app servers. It is separate because of independent scaling, different durability needs (Kafka persists to disk + replicates; app servers are often disposable), and failure isolation.
- Run it yourself or use a managed service (AWS MSK, Confluent Cloud).

**Replication factor (RF):** the total copies of each partition (leader + followers), each on a **different** broker.
- RF=3 → 1 leader + 2 followers, needs ≥3 brokers. RF=1 = no backup.
- More copies = safer, but more disk, network and write cost. 3 is the usual production choice.
- **Risk:** the partition count **splits** data for parallelism; RF **copies** each partition for safety. They are independent numbers.

Leader / followers, per **partition** (not per topic or broker):
- **Leader:** the one broker that handles **all** reads and writes for that partition.
- **Followers:** continuously copy the leader; a durability backup, not a read replica by default.
- Leadership is spread across brokers, so each broker leads some partitions and follows others (the load spreads evenly):
```
Partition 0: Leader = Broker 1, Followers = Broker 2, 3
Partition 1: Leader = Broker 2, Followers = Broker 1, 3
Partition 2: Leader = Broker 3, Followers = Broker 1, 2
→ 3 leaders + 6 follower copies in total
```

Leader failure → automatic failover:
- The cluster controller picks a new leader from the ISR (followers that are caught up), always on a **different** broker; clients are redirected automatically.
- RF=1: losing the leader = that partition is unavailable until the broker returns.
- RF=3: data survives up to 2 broker failures, but **writes** may be refused earlier, depending on min.insync.replicas (section 6).

---

## 6. Durability: acks, ISR and min.insync.replicas (important)

These three settings decide **when** a write counts as safe and **who** may become the new leader. Example: RF=3 → leader (L) + followers F1, F2.

Why these settings exist: followers copy the leader asynchronously, so at any moment a follower may be **behind**. That raises two questions:
1. When may the leader tell the producer "your message is safe"? → answered by acks + min.insync.replicas.
2. If the leader dies, which follower may take over without losing acknowledged messages? → answered by the ISR.

**ISR (in-sync replicas):** the replicas (leader included) that are fully caught up right now.
- A follower that falls too far behind (`replica.lag.time.max.ms`) is removed from the ISR, and added back when it catches up. Normally ISR = {L, F1, F2}; if F2 lags → {L, F1}.
- **Only** ISR members may become leader: a lagging replica would silently lose messages it hadn't copied.
- Electing a non-ISR replica ("unclean leader election") is **off** by default: it trades data safety for availability.

**acks:** how many acknowledgements the **producer** waits for:
```
acks=0     none (fire-and-forget)                   fastest; can lose messages silently
acks=1     the leader only                          fast; lost if the leader dies before followers copied it
acks=all   every replica CURRENTLY IN THE ISR       safest, slowest   (acks=-1 is the same)
```

- **Risk:** "all" = all **in-sync** replicas, not all replicas. Use acks=all for payments / orders; 0 or 1 for loss-tolerant, high-volume data (metrics, logs).

**min.insync.replicas:** the minimum ISR size required to accept a write when acks=all.
- **Why:** if followers drop out, the ISR can shrink to {L}; then acks=all would only mean "the leader has it": no protection.
- With min.insync.replicas=2 and ISR < 2, the producer gets NotEnoughReplicas and the write is **refused**, instead of becoming silently less durable (durability over availability).

### 6.1 When the producer gets its ack

Every send is answered by the partition **leader**: either an ack carrying the partition and offset where the message was stored, or an error. The acks setting decides **when** the leader replies; RF, ISR and min.insync.replicas decide how **safe** that reply is:
```
Producer ──send──▶ Leader ──copy──▶ Follower 1
                     │      └─copy──▶ Follower 2      (acks=all waits for the in-sync followers)
Producer ◀── ack (partition, offset) ── Leader
```

Worked example, RF=3 (1 leader L + 2 followers F1, F2), min.insync.replicas=1:
```
acks=0     no ack at all.
acks=1     ack as soon as L has written it; followers are not waited for.
acks=all   ack after L and EVERY replica currently in the ISR have it:
             ISR = {L, F1, F2}  → waits for all three (min.insync=1 does NOT make this faster)
             ISR = {L, F1}      → waits for L and F1
             ISR = {L}          → acks after L alone — still ACCEPTED because min.insync=1 allows it,
                                   so redundancy is silently gone; if L dies now the message can be lost
```

- **Risk:** min.insync.replicas only matters with acks=all. A value of 1 lets acks=all quietly degrade to "leader only". With min.insync=2, the same write would be **refused** (NotEnoughReplicas) instead.
- A slow follower stays in the ISR until `replica.lag.time.max.ms` expires, so acks=all keeps waiting for it → a latency spike, then the follower is dropped.

What the producer does with the result:
- **Success** → it receives the partition + offset.
- **Error or timeout** → it **retries**. A retry can duplicate a message whose first attempt actually succeeded but whose ack was lost → enable the idempotent producer (producer id + sequence numbers), so duplicates are dropped.
- **NotEnoughReplicas** (ISR below min.insync.replicas) → the send fails; your code must retry later or surface the error.

### 6.2 Why acks=all + ISR election prevents loss

Case A, acks=1:
1. The producer sends message M. The leader L writes M and acks **immediately**.
2. The followers have not copied M yet. L crashes.
3. F1 (a follower that doesn't have M) becomes leader. M now exists nowhere → **lost**, even though the producer was told "success".

Case B, acks=all, RF=3, min.insync.replicas=2:
1. The producer sends M. L writes M but does **not** ack yet.
2. L waits until every replica in the ISR has M. (ISR={L,F1,F2} → waits for F1 and F2; if F2 lagged and was dropped, ISR={L,F1} → size 2 is still ≥ min.insync, so L waits for F1 only.)
3. Only now does L ack. Every ISR member holds M.
4. L crashes → the new leader is chosen from the ISR → it **has** M → nothing acknowledged is lost.
5. If L crashes **before** acking, the producer never got an ack → it retries (the idempotent producer prevents duplicates). M was never promised, so nothing broke.

**Rule:** any message the producer was told succeeded exists on every ISR member, and only ISR members may become leader. Unacknowledged messages can vanish, but the producer knows and re-sends them.

### 6.3 The standard production setting, and how to choose

The common production setting (the standard safe setup) is RF=3, min.insync.replicas=2, acks=all:
- 1 broker dies → a caught-up follower is promoted → no acknowledged message is lost, and writes continue.
- 2 brokers die → ISR < 2 → writes are rejected (existing data can still be read); nothing acknowledged is lost, but write availability is gone until a broker returns.

How to choose the settings, asking these in order:
1. **Can I lose a message?** No (payments, orders) → acks=all. Yes (metrics, GPS pings) → acks=1 (or 0) for speed.
2. **How many broker failures must I survive while still accepting writes?** Surviving f failures needs min.insync.replicas ≤ RF − f.
3. **Is the data important?** Then min.insync.replicas ≥ 2: with 1, acks=all quietly shrinks to "leader only" (see the worked example in 6.1).
4. **Is min.insync.replicas ≤ RF − 1?** If it equals RF, **one** broker down blocks all writes.
5. **Cost check:** acks=all waits for the **slowest** in-sync follower (latency); each extra copy costs disk and network.

| RF | min.insync | Writes still accepted with...         | Typical use                                                         |
|----|------------|---------------------------------------|---------------------------------------------------------------------|
| 3  | 2          | 1 broker down                         | Important data: the usual choice (spread over 3 availability zones) |
| 3  | 1          | 2 brokers down (but acks=all is weak) | Rare / a mistake                                                    |
| 2  | 1          | 1 broker down (no real protection)    | Cheap, non-critical data (logs, metrics)                            |
| 1  | 1          | Nothing down                          | Dev / test only                                                     |
| 5  | 3          | 2 brokers down                        | Very critical data, or clusters stretched across regions            |
| 3  | 3          | Nothing down                          | Almost never (any failure blocks writes)                            |

- **Risk:** plain Kafka defaults are RF=1 and min.insync=1 (no redundancy). Managed services such as Confluent Cloud or MSK usually default to RF=3 and min.insync=2, but check your provider.

---

## 7. Commits and delivery guarantees (important)

A delivery guarantee is **not** one setting. It is decided at **three** layers, and the end-to-end result is the **weakest** link:
```
PRODUCER ──(1) send + retry──▶ BROKER ──(2) store + replicate──▶ CONSUMER ──(3) read, process, commit offset

(1) PRODUCER  getting the message INTO Kafka   → acks, retries, idempotent producer, transactions   (section 3)
(2) BROKER    not losing it once stored         → replication factor, ISR, min.insync.replicas       (section 6)
(3) CONSUMER  reading and processing it         → WHEN the offset is committed, and how failures are retried   (this section)
```

Layer 1, the producer (does the message get written, and how often?):
- **acks=0 or acks=1, no retries** → an at-most-once write: the send fails, or the leader dies before copying the message → the message is lost.
- **acks=all + retries** → at-least-once (duplicates): the write succeeds but the ack is lost → the producer retries → the message is written twice.
- **acks=all + retries + idempotent producer** → an exactly-once write (per partition): retries carry a producer id + sequence number, so the broker drops the repeat.

Layer 2, the broker (does an acknowledged message survive a broker failure?): replication factor, ISR and min.insync.replicas (section 6). This layer affects **loss**, not duplicates.

Layer 3, the consumer: the guarantee comes from **when** the consumer commits its offset, relative to processing.

| Guarantee                   | What the consumer does                          | Result after a crash                                            |
|-----------------------------|-------------------------------------------------|-----------------------------------------------------------------|
| At-most-once                | Commit the offset **first**, then process.      | Crash in between → message **lost**, never duplicated.          |
| At-least-once (most common) | Process **first**, then commit the offset.      | Crash in between → message **re-read** (duplicate), never lost. |
| Exactly-once                | Idempotent producer + transactions (see below). | No loss, no duplicates: inside Kafka only.                      |

End-to-end result, the weakest layer wins:
- Producer acks=1, no retries; consumer commits after processing → **may lose** on the write side (the send fails, or the leader dies before copying).
- Producer acks=all + retries; consumer commits after processing → at-least-once: duplicates from producer retries **and** from consumer reprocessing.
- Producer acks=all + idempotent producer; consumer commits after processing → no producer duplicates, but consumer reprocessing duplicates remain → make the consumer idempotent.
- Producer acks=all + idempotent producer; consumer commits **before** processing → **may lose**: a crash after the commit but before processing → at-most-once.
- Transactional producer; consumer uses read_committed, with offsets committed in the same transaction → exactly-once inside Kafka (consume → process → produce).

- **Risk:** a perfect producer plus a consumer that commits **before** processing still loses messages.
- **Risk:** Kafka's transactions do **not** cover outside systems (a DB write, an email, a payment API). There, the reliable answer is at-least-once + an idempotent consumer.

**Where do you "decide"?** At design time: "What is worse for this data, loss or duplicates, and can the destination de-duplicate?" Then set it in the producer config (acks / retries / idempotence), the broker config (RF / min.insync.replicas) and the consumer code (commit timing + retry logic). Default recipe: acks=all + idempotent producer, commit after processing, idempotent consumer.

---

## 8. Idempotency: idempotent producer and idempotent consumer (important)

What "idempotent" means: see "General definitions" at the top. Retries and re-deliveries are normal in distributed systems, so a duplicate must be harmless. Kafka needs it in two places, which fix two **different** duplicate problems:
- **Idempotent producer:** stops a producer's **retries** from writing the same message into Kafka twice (8.1).
- **Idempotent consumer:** stops **reprocessing** a message from repeating its side effect (8.2).

### 8.1 Idempotent producer (important)

**The problem it solves:** the producer sends a message and waits for the ack.
- If the ack is **lost** (network blip, timeout), the producer cannot tell whether the write happened, so it **retries**.
- If the first attempt actually succeeded, the message is now in the partition **twice**.
- Retries are needed for reliability (acks=all + retries), so without help they create duplicates.

The three pieces:
1. **Producer ID (PID):** assigned by a broker when the producer starts (an InitProducerId request). Unique per producer session.
2. **Epoch:** a version number attached to the PID; a newer epoch fences off an older producer with the same identity.
3. **Sequence number:** a counter the **producer** keeps **in memory**, one separate counter **per topic-partition**, starting at 0 and growing by 1 for every record it sends to that partition. A batch carries its first (base) sequence number; each record in it takes the next numbers.

Every send therefore carries (PID, partition, sequence number):
```
Producer (PID = 42)
  → partition 0:  seq 0, 1, 2, 3 ...
  → partition 1:  seq 0, 1, 2 ...          ← separate counter per partition
```

- **Risk:** this is **not** a message id. It is a per-partition counter owned by one producer session; consumers never see it.

What the broker does: it remembers the last sequence numbers it accepted for each (PID, partition), and compares:

| Incoming sequence number     | What the broker does                                                    | Meaning                                              |
|------------------------------|-------------------------------------------------------------------------|------------------------------------------------------|
| Next expected (last + 1)     | Accept and write it.                                                    | Normal case.                                         |
| Already seen (≤ last)        | Do **not** write it again; just acknowledge (with the original offset). | A retry after a lost ack: duplicate dropped.         |
| A gap (higher than expected) | Reject with an out-of-order error (OutOfOrderSequenceException).        | Something earlier was lost; the producer must react. |

The flow, a retry after a lost ack:
```
Producer (PID 42)                                       Broker (partition 0, last accepted seq = 2)
  1. send records seq 3–4 ───────────────────────────▶  expected 3 → write them, last seq = 4
  2.        ◀──────── ack LOST (network / timeout)
  3. no ack → RETRY the same records, seq 3–4 ────────▶  seq 3–4 already seen → do NOT write; reply with an ack
  4.        ◀──────── ack
  5. send records seq 5–6 ───────────────────────────▶  expected 5 → write them
Result: every record exists in the partition exactly ONCE.
```

Where each side keeps its state:
- **Producer:** the sequence counters live **in memory** only (not saved to disk).
- **Broker:** tracks, per (PID, partition), the most recent accepted batches. The PID and sequence number are stored with each written batch, so followers have them too, and after a leader failover the new leader can still detect duplicates.

**Ordering bonus:** with idempotence on, up to 5 requests can be in flight on one connection and order is still preserved on retries: the sequence numbers let the broker spot and refuse a reordered or missing batch.

**Risk, the limits:** what it does **not** protect against:
- It covers retries within **one** producer **session**. If the producer **restarts**, it gets a **new** PID and starts again from sequence 0, so the broker cannot link its messages to the old session.
- It works **per partition**, not across partitions or topics (atomic writes across partitions need transactions).

**Interview one-liner:** "The idempotent producer gets a producer id from the broker and keeps an in-memory sequence counter per partition. The broker drops any sequence number it has already accepted, so a retry after a lost ack doesn't create a duplicate. It only covers one producer session, so I still de-duplicate on a business id in the consumer."

### 8.2 Idempotent consumer (important)

**Idempotent consumer:** processing the same message twice leaves the system in the same state as processing it once.

Why it is needed, the process / commit gap. With "process first, then commit" (section 7), a crash between the two steps means the message is redelivered:
1. The consumer reads message M (offset 5).
2. The consumer processes M ← the side effect happens (DB write, email, payment).
3. The consumer crashes **before** committing the offset.
4. Restart or rebalance → the new owner resumes at the last committed offset → reads M again.
5. M is processed a second time.

- The gap can't be removed. Committing **before** processing swaps duplicates for **loss**, which is usually worse. So we don't change the commit order: we make step 5 **harmless**.
- **Risk:** the duplicate comes **from** the process / commit gap; the idempotent consumer is the **fix**, not a change to the gap. Always commit **after** processing.

How to make a consumer idempotent:

**Way 1, de-duplicate on a unique id, atomically with the work (most common).** Each message carries a unique **business event id**, added by the producer (Kafka adds none: section 8.1). The consumer records the ids it has handled:
```sql
BEGIN;
  INSERT INTO processed_events(event_id) VALUES ('evt-9001');   -- unique constraint
  UPDATE accounts SET balance = balance + 100 WHERE id = 'A';
COMMIT;
-- then commit the Kafka offset
```

- First time: both statements succeed together.
- Replay: the INSERT violates the unique constraint → the transaction rolls back → the consumer treats it as "already done", skips the work, and commits the offset.
- The check and the side effect **must** be in **one** transaction. Record the id first and crash before the work → the message is **lost**. Do the work first and crash before recording → it runs **twice**.

**Way 2, store the offset with the result.** Keep (topic, partition, offset) in the **same** database transaction as the output. On startup or after a rebalance, read the position from the database and seek to it, ignoring Kafka's committed offset. Effectively exactly-once into that database; it needs a transactional store and works per partition.

**Way 3, use naturally idempotent operations.** `SET status = 'SHIPPED'` instead of `counter += 1`; an upsert (`INSERT ... ON CONFLICT UPDATE`) instead of a blind insert.

**Way 4, pass an idempotency key to external APIs.** For payment / email services, send the event id as the idempotency key (e.g. Stripe's Idempotency-Key header); the provider ignores a repeat.

The flow with a crash:
```
read M (id = evt-9001)
  → BEGIN; record evt-9001; do the work; COMMIT          ← atomic
  → commit the Kafka offset
        (crash here → M is redelivered)
  → BEGIN; evt-9001 already recorded → skip the work     ← harmless
  → commit the Kafka offset
```

**Common mistake:** keeping the "already seen" record in memory or a non-durable cache. After a restart it is gone, and the duplicate gets through. The record must be as **durable** as the side effect.

**Interview one-liner:** "A crash between processing and committing the offset means the message is redelivered, so I commit after processing and make the consumer idempotent: I record a unique event id in the same transaction as the side effect, so a replay hits the unique constraint and is skipped. For external APIs, I pass the event id as an idempotency key."

---

## 9. Ordering rules

- Order holds **only** within a single partition, never across a topic. (SQS FIFO and RabbitMQ also preserve order, so ordering alone isn't Kafka's differentiator.)
- Need all events for one entity (a user, an order) in order? Use that entity's ID as the key → the same partition.
- Order can break when: you send without a key; you add partitions (keys remap); or a producer retries a failed send with several requests in flight, unless the idempotent producer is on.
- Inside a group, one partition has one consumer, so the processing order inside it is preserved.

---

## 10. Retention and log compaction

**Retention:** how long Kafka keeps messages (time limit `retention.ms`, default 7 days, and / or size limit `retention.bytes`), regardless of whether they were consumed. This is what makes replay possible.

**Replay:** because offsets are permanent and messages are retained, you can reset a group's offset backward (reprocess after a bug fix, or backfill a new service from old data).

**Log compaction:** an alternative mode (`cleanup.policy=compact`) that keeps only the **latest** value per key: a "current state" changelog instead of the full history. A message with a key and a null value (a tombstone) deletes that key.

Use retention for event streams; use compaction for "latest state per key" (user profile, config).

---

## 11. Common failure modes

**Consumer lag:** the gap between a partition's latest offset and the group's committed offset (consumers falling behind producers).
- **Diagnose:** lag on **all** partitions → consumers too slow or too few, a slow downstream (DB), frequent rebalances, a producer spike. Lag on **one** partition → a hot key, or a stuck consumer / poison message.
- **Fix:** speed up processing or fix the slow dependency; add consumers up to the partition count; add partitions (with the section 4 caveats); fix the hot key; let retention buffer short bursts.

**Poison message:** one message that always fails. Kafka has no per-message ack or skip, so a consumer failing on one offset never moves on → the partition stalls and lag grows. Handle it in five steps:
1. **Classify:** transient (DB timeout: a retry helps) vs permanent (bad payload: a retry never helps).
2. **Retry** with a limit and backoff; use **retry topics** for slow retries, so the main partition isn't blocked.
3. After max retries, publish it + error info (exception, topic, partition, offset) to a **dead-letter topic**, **commit** the offset and move on.
4. **Alert** on DLT size; fix the bug or data; replay from the DLT.
5. **Prevent:** schema validation (Schema Registry); catch deserialization errors, so they can't crash the consumer loop.

Rebalancing pauses and duplicates → section 4.1. A hot partition from a busy key → section 3.

**Backpressure:** consumers can't keep up. Scale consumers, add partitions, or let Kafka's retention absorb bursts, so downstream systems aren't overwhelmed.

---

## 12. Mistakes card: from practice tests, re-read before interviews (important)

| Wrong                                           | Right                                                                                          |
|-------------------------------------------------|------------------------------------------------------------------------------------------------|
| "Kafka guarantees ordering"                     | Per partition only; use a key to group related messages                                        |
| "Partitions give fault tolerance"               | Partitions = parallelism / scale; **replication** = fault tolerance                            |
| "The consumer picks the partition"              | The **producer** picks it; the group assigns partitions to consumers                           |
| "A rebalance remaps messages / loses data"      | It only reassigns readers; messages stay, and reading resumes from committed offsets           |
| "The failed consumer's offset is lost"          | Committed offsets live in Kafka's `__consumer_offsets` topic, not in the consumer or partition |
| "At-most-once can lose AND duplicate"           | May lose, **never** duplicates                                                                 |
| "Idle consumers prevent a rebalance"            | They only make recovery faster                                                                 |
| "More consumers = more speed"                   | Capped by the partition count                                                                  |
| "Adding partitions is free"                     | Keys remap, it can't be undone, more overhead                                                  |
| "acks=all means every replica"                  | Every replica in the ISR: it needs min.insync.replicas to mean something                       |
| "Exactly-once covers my DB / email"             | Only inside Kafka; elsewhere, be idempotent                                                    |
| "Just retry the poison message"                 | Retry limit → dead-letter topic → commit and move on                                           |
| "Offset = consumer's progress"                  | Offset = message position; the committed offset = progress                                     |
| "Partition count = number of users / area"      | Size from throughput **and** consumer count; take the larger, add headroom                     |
| Picked retention (24h) without a reason         | Derive it: MB/s × seconds × RF, and what consumers actually need                               |
| Couldn't diagnose growing consumer lag          | Section 11: all partitions vs one partition → find the cause → fix                             |
| Couldn't explain ISR, acks, min.insync.replicas | Section 6: re-learn until you can explain the RF=3 setup                                       |

---

## 13. Applying Kafka: reasoning frameworks

Interviewers rarely ask "what is X". They give a situation and want your **reasoning**. Use these step lists, and justify every choice with one sentence:
- Template: "Because [requirement], I choose [mechanism]. The trade-off is [cost], which is acceptable because [reason]."
- Example: "Because all of a driver's updates must be ordered, I key by driver_id. The trade-off is a hot partition if one key is very busy, which is acceptable because there are millions of drivers with similar activity."

### 13.1 Designing a topic: six questions, in order

1. **What must stay in order?** → the key = that entity's ID (driver, order, user). Nothing needs order → no key.
2. **How big is the load?** → events/s × average size = MB/s.
3. **How many partitions?** → the **larger** of (MB/s ÷ ~10 MB/s per partition) and (events/s ÷ events/s one consumer can handle). Add headroom: it is hard to change later. (Not tied to users or areas.)
4. **How safe must a write be?** → acks, RF, min.insync.replicas (section 6).
5. **How long to keep data?** → MB/s × seconds kept × RF = storage. What do consumers actually need: only the latest (compaction / a short window) or a replay window?
6. **What happens on failure?** → idempotent producer, idempotent consumer, retries with a dead-letter topic, lag alerts.

Worked examples:
- **Driver locations, 1M events/s, ~200 B each (see Q10):** key = driver_id | 200 MB/s → ~20 partitions by throughput; ~100 consumers at 10K events/s each → ≥100 partitions; choose ~200 | acks=1 (small loss ok), lz4 | 17 TB/day ×3 ≈ 50 TB → keep 1–3 hours or compact by driver.
- **Payment events:** key = account_id (per-account order) | partitions from volume | RF=3, min.insync=2, acks=all, idempotent producer | retention ≥ 7 days (replay / audit) | idempotent consumer (unique transaction id) + dead-letter topic.

### 13.2 Choosing a delivery guarantee

Ask: "What is worse, losing a message or processing it twice? Can the destination de-duplicate?"

| Use case                             | Choice                                                    | Why                                                        |
|--------------------------------------|-----------------------------------------------------------|------------------------------------------------------------|
| Metrics, log lines                   | At-most-once or at-least-once, loss tolerated             | A lost point doesn't matter; cheapest                      |
| Emails / notifications               | At-least-once + dedup key                                 | Losing one is bad; a duplicate is mild and can be filtered |
| Payments, ledger updates             | At-least-once + idempotent writes (unique transaction id) | Must not lose; the same id makes a repeat harmless         |
| Kafka → process → Kafka (aggregates) | Exactly-once (idempotent producer + transactions)         | Both the output and the offset commit happen atomically    |

- **Risk:** exactly-once never reaches an outside database or API; there you rely on idempotent writes.

### 13.3 Kafka vs SQS

Ask these questions (the full comparison is in section 14):
```
Need replay or re-processing of history?                    → Kafka
Several independent services need the same events?          → Kafka (or SNS + SQS)
Per-key ordering at very high volume?                       → Kafka
Need per-message retry + dead-letter queue + no servers?    → SQS
Plain job queue, modest volume, small team?                 → SQS
```

Say the trade-off aloud: Kafka = power, replay, throughput, but you operate partitions and build retries; SQS = simple and managed, but no replay and weaker ordering / throughput options.

### 13.4 Diagnosing a problem

Template: symptom → measure → locate → cause → fix → verify.
- **Lag growing:** measure lag per partition → all partitions or one? → (all) slow consumers / slow downstream / rebalances / a producer spike; (one) a hot key or a poison message → apply the fix from section 11 → confirm the lag drains.

### 13.5 Practice scenarios

Cover the answer, and reason first.

**Q (S1):** You add 10 partitions to a keyed topic and customers see events out of order. Why?

**A:** hash(key) % N changed, so keys now map to different partitions; a key's old messages sit in the old partition and new ones in the new one, so consumers see them interleaved. Fix: create a new topic with the right count and migrate, or avoid resizing ordered topics.

**Q (S2):** Each message takes a consumer 2 s; 10 partitions, 10 consumers; lag keeps growing. What do you do?

**A:** Each consumer handles only 0.5 msg/s. Speed up processing (batch DB writes, parallelise inside the consumer while committing offsets safely), fix the slow dependency, or add partitions + consumers. Also watch `max.poll.interval.ms`: slow processing can trigger rebalances.

**Q (S3):** RF=3, min.insync=2, acks=all, and two brokers die. What do producers and consumers see?

**A:** The ISR falls below 2: producers get NotEnoughReplicas (writes refused); consumers can still read data already committed; no acknowledged message is lost.

**Q (S4):** A consumer crashes after processing a message but before committing. What happens, and what protects you?

**A:** On restart it re-reads from the last committed offset, so the message is processed again (at-least-once). An idempotent consumer makes the repeat harmless.

**Q (S5):** A team wants one topic per user so each user's messages stay ordered. Good idea?

**A:** No: millions of topics means millions of partitions (huge broker overhead). Use key = user_id on a fixed set of partitions instead.

---

## 14. Comparison with other services: SQS, SNS, Kafka

Queue and pub/sub are **patterns**; these products implement them.

**Amazon SQS (Simple Queue Service):** a managed message **queue**.
- Consumers **pull**; each message goes to **one** consumer; a received message is hidden for a **visibility timeout** and must be **deleted** (the ack), or it reappears.
- Retries + a **dead-letter queue** built in. Retention up to 14 days, **no** replay. Fully managed: nothing to size.
- Standard = nearly unlimited throughput, at-least-once, best-effort order. FIFO = strict order per message group, 5-min dedup.
- See also: `Amazon_SQS.md` (the full SQS notes).

**Amazon SNS (Simple Notification Service):** managed **pub/sub** fan-out.
- One message published to a **topic** is **pushed** as a copy to every **subscriber**: SQS queues, Lambda, HTTP endpoints, email, SMS, mobile push (FCM / APNs: Firebase Cloud Messaging / Apple Push Notification service).
- Filter policies let each subscriber receive only the messages it wants.
- SNS stores **nothing**. It retries delivery (failed ones can go to a DLQ), but a subscriber that is down long enough can miss messages.
- Standard topics: best-effort ordering. FIFO topics: ordered, but only to SQS FIFO queues.

SNS + SQS together, the classic AWS fan-out (each covers the other's gap):
```
Publisher ──▶ SNS topic ──▶ SQS queue A ──▶ Email workers
                        ├──▶ SQS queue B ──▶ Push workers
                        └──▶ SQS queue C ──▶ Analytics workers
```

- SNS gives the fan-out (one message to many); each SQS queue gives its consumer a durable buffer with retries and a DLQ.

Other options:
- **RabbitMQ:** a broker-based queue with flexible routing; like SQS, messages are consumed and removed; no replay.
- **Redis Pub/Sub:** fire-and-forget: no storage, at-most-once; only for best-effort live delivery (never for anything that must arrive).

Side by side:

|                     | SQS                   | SNS                          | Kafka                                                     |
|---------------------|-----------------------|------------------------------|-----------------------------------------------------------|
| Model               | Queue                 | Pub/sub push                 | Retained log                                              |
| Delivery            | Consumers pull        | Pushed to subscribers        | Consumers pull                                            |
| After consuming     | Deleted               | Not stored                   | **Kept** until retention ends                             |
| Replay              | No                    | No                           | **Yes** (reset the offset)                                |
| Independent readers | No (put SNS in front) | Yes: that is its job         | **Yes** (consumer groups)                                 |
| Ack / retry / DLQ   | Built in              | Retry + DLQ per subscription | Not built in (offsets; build retry topics + DLQ yourself) |
| Ordering            | FIFO queue only       | FIFO topic only              | Per partition                                             |
| Scaling             | Automatic             | Automatic                    | You size partitions and brokers                           |
| Operations          | None                  | None                         | Run the cluster (or pay for MSK / Confluent)              |

When to use which:
- **SQS:** a job queue (emails, image processing, order tasks); you want per-message retry + a DLQ out of the box; no replay needed; moderate volume; a small team and zero operations.
- **SNS:** one event must reach **several** services, or SMS / email / mobile push; AWS-native serverless fan-out with no cluster (usually combined with SQS).
- **Kafka:** you need **replay** or reprocessing; several systems read the **same** stream independently, and volume is very high; per-key ordering at high throughput; event streaming, stream processing, event sourcing.

Quick decision rule:
```
"Do this job once, reliably"                                       → SQS
"Tell many services (some are SMS / email / push)"                 → SNS (+ SQS)
"A stream many consumers read, and I may need to replay it"        → Kafka
```

- Kafka alone can do the fan-out too (one consumer group per consumer), plus replay, but you build retries and DLQs yourself and run the cluster.

**Interview one-liner:** "SQS is a managed work queue with built-in retries and a DLQ, SNS is push fan-out, and I combine them to fan one event out to several durable queues. I'd pick Kafka when I need replay, very high throughput, or several consumers reading the same stream independently."

---

## 15. FAQs: quick recall

**Q1:** What does Kafka solve that a traditional queue (SQS, RabbitMQ) doesn't? Name two things you can do with Kafka but not with a queue.

**A:** Kafka is a retained, partitioned log, while a queue deletes a message as soon as it is acknowledged. Because Kafka keeps messages until the retention period ends, you can do two things a queue can't:
- **Replay** history: reset a consumer's offset and re-read old messages, for example to reprocess data after a bug fix or to backfill a new service.
- **Many independent consumer groups** can read the same stream, each at its own pace and with its own offsets.

Kafka also handles very high throughput. Ordering is not the answer here: Kafka orders only within a partition, and SQS FIFO and RabbitMQ preserve order too. (Sections 1, 9)

**Q2:** Explain topic, partition and offset to someone new. How are they related?

**A:** A topic is a named channel for one kind of message, split into partitions: ordered, append-only lanes that hold the messages. An offset is a message's position inside its partition, so a message's address is topic + partition + offset. (Section 2)

**Q3:** How does a producer pick a partition? What happens to ordering with a key versus no key?

**A:** The producer decides. With a key, hash(key) % partitions sends the same key to the same partition, so its messages stay in order. With no key, round-robin or sticky batching spreads them, so there is no ordering across messages. (Section 3)

**Q4:** A topic has 6 partitions and the consumer group has 10 consumers. What happens? How would you scale, and what are the risks?

**A:** Each partition is read by exactly one consumer in a group, so 6 consumers get one partition each and the other 4 sit idle as hot standbys. The partition count is the ceiling on parallelism, so to process faster you need more partitions, but first check that the consumers really are the bottleneck (slow processing, a slow downstream database, small batches).

Adding partitions has risks: the key-to-partition mapping changes, so existing keys can move and lose their ordering; partitions can be increased but never decreased; old messages are not redistributed; and more partitions add broker overhead and slower rebalances. That is why teams over-provision partitions up front. (Section 4)

**Q5:** Two services must each process every message. How do you set that up, and how is it different from adding a consumer to the same group?

**A:** Give each service its own consumer group: every group gets every message and keeps its own offsets, so each reads at its own pace. Adding a consumer to the same group doesn't duplicate messages; it only shares the partitions. (Sections 1, 4)

**Q6:** What triggers a consumer-group rebalance, what does it cost, and how do you reduce its impact?

**A:** A rebalance is triggered when a consumer joins, leaves or crashes, stops sending heartbeats, or takes too long between polls, or when a deployment or a partition change happens.
- **Cost:** the classic "eager" protocol pauses every consumer in the group while it runs, which causes a lag spike; messages processed but not yet committed are read again by the new owner, causing duplicates; and stateful consumers lose their in-memory state.
- **Reduce it:** cooperative rebalancing (only the affected partitions move), static group membership so a restart does not trigger one, tuned timeouts, committing offsets before partitions are revoked, and graceful shutdown.

A rebalance only changes which consumer reads which partition; it never remaps messages or loses data. (Section 4)

**Q7:** A partition's leader broker dies. What happens? Explain replication factor, ISR, min.insync.replicas and acks=all.

**A:** The controller promotes an in-sync follower to leader on another broker; clients are redirected, and acknowledged data is safe. RF = total copies. ISR = replicas caught up with the leader. acks=all waits for the whole ISR; below min.insync.replicas, writes are refused. Safe setup: RF=3, min.insync.replicas=2, acks=all. (Sections 5, 6)

**Q8:** Explain at-most-once, at-least-once and exactly-once delivery. What changes in consumer code, and how do you stay safe against duplicates?

**A:** Commit then process = at-most-once (a crash loses the message). Process then commit = at-least-once (a crash duplicates it). Exactly-once = idempotent producer + transactions, and it only holds inside Kafka. In practice: at-least-once with an idempotent consumer (dedup on a message id, or upsert). (Section 7)

**Q9:** One "poison" message keeps crashing the consumer and the partition is stuck. How do you handle it?

**A:** Kafka has no per-message skip, so the partition stalls. Retry transient failures with a limit and backoff, using retry topics. After the retries, publish it to a dead-letter topic, commit the offset and move on; alert, fix, then replay from that topic. Schema validation and catching deserialization errors prevent it. (Section 11)

**Q10:** Uber-style driver locations arrive at about 1 million events per second and need per-driver ordering. Design the topic: partitions, key, retention. What worries you about the key choice?

**A:** Use driver_id as the key, so all of one driver's updates go to the same partition, in order, and the load spreads evenly because there are millions of drivers. The partition count is **not** tied to the number of users or the area; one partition holds many drivers. Size it from throughput and consumer parallelism, and take the larger number:
- **Throughput:** 1M events/s × ~200 bytes ≈ 200 MB/s. With a rough rule of thumb of ~10 MB/s per partition, that is ~20 partitions.
- **Consumers:** if one consumer handles ~10K events/s, you need ~100 consumers, so at least 100 partitions.
- → Choose ~200 partitions to leave headroom, because the count is hard to change later.

Retention comes from what consumers need and what storage costs: 200 MB/s ≈ 17 TB/day, or ~50 TB with replication factor 3. Consumers mostly want the latest position, so keep a short window (1–3 hours) or use log compaction keyed by driver to keep only the newest location. Location updates tolerate small losses, so acks=1 with batching and compression (e.g. lz4) favours throughput.

Key worries: a city or region key would create hot partitions at rush hour (driver_id avoids that); even driver_id can skew if a few drivers send far more updates; and you cannot change the partition count later without remapping keys. (Sections 3, 4, 6, 10)

**Q11:** Consumer lag is growing steadily in production. How do you diagnose it step by step, and what do you do for each likely cause?

**A:** Lag is the latest offset minus the group's committed offset, per partition. First confirm it is really growing, then look at its shape:
- High on **all** partitions → the consumers are too slow or too few, the downstream system is slow, the group is rebalancing constantly, or producers spiked.
- High on **one** partition → suspect a hot key, or a stuck consumer with a poison message.

Then check consumer health (processing time per message, errors and retries, garbage-collection pauses, frequent rebalances) and the downstream database or API, which is often the real bottleneck. Fix by cause:
- slow processing → optimize, batch, or parallelize inside the consumer;
- slow downstream → fix or scale it, add caching or batching;
- too few consumers → add consumers up to the partition count; beyond that, add partitions (with the key-remapping caveat);
- poison message → dead-letter topic;
- hot key → re-key, split or salt the key;
- rebalance storms → tune timeouts, use static membership;
- a short spike → retention buffers it, so just watch it. (Section 11)

**Q12:** Should the team use Kafka or SQS for an email notification queue?

**A:** SQS is the better fit. Emails need no ordering, and SQS gives exactly what the job needs: per-message acknowledgement, automatic retries, a dead-letter queue, no partitions to size, and no servers to run. Kafka's strengths (replay, very high throughput, many independent consumers of one stream) are not needed for a plain email queue.
- **Trade-off to mention:** standard SQS is at-least-once, so the same email can be sent twice; use an idempotency or dedup key.
- **When the answer changes to Kafka:** the same events also feed other consumers (analytics, audit, fraud), replay or per-user ordering is needed, volume is extreme, or Kafka is already the company's event backbone and the notification service simply consumes from it.

(Sections 1, 14)
