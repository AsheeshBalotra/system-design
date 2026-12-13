# NoSQL Wide-Column Database Notes: Cassandra and DynamoDB (System Design interviews)

## Table of contents

- [Cheat sheet](#cheat-sheet)

Cassandra basics:
- [1. Data model: wide-column store vs relational table](#1-data-model-wide-column-store-vs-relational-table)
- [2. Partition key: what it is ⭐](#2-partition-key-what-it-is-)
- [3. Sort key / clustering key: order inside a partition, the "wide row" ⭐](#3-sort-key--clustering-key-order-inside-a-partition-the-wide-row-)
	- [3.1 Primary key in SQL vs primary key in NoSQL, and how writes are done ⭐](#31-primary-key-in-sql-vs-primary-key-in-nosql-and-how-writes-are-done-)
	- [3.2 TIMEUUID: a sort key that is unique and time-ordered ⭐](#32-timeuuid-a-sort-key-that-is-unique-and-time-ordered-)

Key concepts (how it works inside):
- [4. Partitioning: which node stores a partition ⭐](#4-partitioning-which-node-stores-a-partition-)
- [5. Replication: how many copies and where they live ⭐](#5-replication-how-many-copies-and-where-they-live-)
- [6. Consistency: how fresh a read is and how safe a write is ⭐](#6-consistency-how-fresh-a-read-is-and-how-safe-a-write-is-)
- [7. Query routing: who handles my request? ⭐](#7-query-routing-who-handles-my-request-)
- [8. Write model: commit log → memtable → SSTable ⭐](#8-write-model-commit-log--memtable--sstable-)
- [9. Read model: how a read finds the data ⭐](#9-read-model-how-a-read-finds-the-data-)
- [10. Gossip: how nodes know who is alive, with no central server ⭐](#10-gossip-how-nodes-know-who-is-alive-with-no-central-server-)
- [11. Fault tolerance: a node fails, the cluster keeps working ⭐](#11-fault-tolerance-a-node-fails-the-cluster-keeps-working-)

Data modeling, designing keys:
- [12. Query-first design: start from access patterns](#12-query-first-design-start-from-access-patterns)
- [13. Picking a good partition key (cardinality, hot partitions, size)](#13-picking-a-good-partition-key-cardinality-hot-partitions-size)
- [14. Querying by another field (secondary access)](#14-querying-by-another-field-secondary-access)

Choosing:
- [15. SQL vs NoSQL: how to choose](#15-sql-vs-nosql-how-to-choose)
- [16. Cassandra vs DynamoDB: when to pick which](#16-cassandra-vs-dynamodb-when-to-pick-which)

Worked example:
- [17. Offline message delivery (WhatsApp-style inbox)](#17-offline-message-delivery-whatsapp-style-inbox)

- [18. Related notes](#18-related-notes)

---

**Abbreviations**
- **AZ:** Availability Zone = an isolated datacenter inside one AWS region
- **CL:** Consistency Level = how many replicas must reply before "success"
- **CQL:** Cassandra Query Language = Cassandra's SQL-like query language
- **CQRS:** Command Query Responsibility Segregation (a separate store just for searching)
- **DC:** DataCenter = a group of nodes, usually one region
- **GPS:** Global Positioning System
- **GSI / LSI:** Global / Local Secondary Index (DynamoDB)
- **IAM:** Identity and Access Management (AWS permissions)
- **JVM:** Java Virtual Machine (Cassandra runs on Java)
- **LWT:** Lightweight Transaction = Cassandra's "write only if …"
- **LWW:** Last-Write-Wins = on a conflict, the newest timestamp wins
- **PK / SK:** Partition Key / Sort Key
- **RCU / WCU:** Read / Write Capacity Unit (DynamoDB throughput unit)
- **RF:** Replication Factor = how many copies of each partition
- **SAI:** Storage-Attached Index (Cassandra's newer secondary index)
- **SSTable:** Sorted String Table = an immutable, sorted file on disk
- **UUID:** Universally Unique Identifier = a 128-bit ID that is unique without any coordination
- **vnode:** virtual node = one of the many small token ranges a physical node owns
- **W / R:** number of replicas that confirm a Write / answer a Read

---

## Cheat sheet

- Wide-column store (Cassandra, DynamoDB, HBase / Bigtable) = data grouped by **partition key**, sorted inside by **sort key** (sections 1–3).
- Partition key → hash → which node stores it. Sort key → order inside the partition → range queries (sections 3, 4).
- Fast queries **only** by partition key (+ a sort-key range). Anything else = full scan, another table, or a GSI (section 14).
- Design **query-first**: list the access patterns → one table / key per pattern → denormalise (duplicate data) (section 12).
- Good partition key: high cardinality, even traffic, bounded size. Hot key → write sharding (key#0 … key#N) (section 13).
- Sort key tricks: timestamp → "latest N"; composite "2026-10#trip_789" + begins_with → "all of October" (section 3).
- Replication: RF = 3 copies, placed clockwise on the ring. Leaderless → every replica accepts writes, no failover (section 5).
- Consistency level (CL) = how many replica ACKs the coordinator **waits** for (it always sends to all RF replicas). W + R > RF → strong. Recipe: QUORUM (or LOCAL_QUORUM) writes + reads. ALL → one dead node blocks writes. DynamoDB: ConsistentRead (section 6).
- Conflicts → LWW by timestamp. "Write only if …" → DynamoDB ConditionExpression, Cassandra LWT (IF …, Paxos → slower) (section 6.3).
- Routing: any node can coordinate a request; a token-aware driver sends it straight to a replica (section 7).
- Writes are cheap: commit log (disk) + memtable (RAM) → ACK; memtable flushed to immutable SSTables; compaction merges them (section 8).
- Reads: memtable + SSTables (bloom filters skip files) → newest version wins; digest reads + read repair across replicas (section 9).
- Gossip + phi accrual → node marked DOWN, **not** removed from the ring; hints + repair catch it up (sections 10, 11).
- SQL → transactions, joins, ad-hoc queries. NoSQL → huge volume + known, key-based access. Unsure → Postgres (section 15).
- DynamoDB = zero ops, AWS only. Cassandra = runs anywhere, cheaper at huge steady writes, needs an ops team (section 16).

---

## 1. Data model: wide-column store vs relational table

A wide-column store (Cassandra, DynamoDB, HBase / Bigtable) is a NoSQL model where data is organised around a **partition key**. Each partition can hold any number of entries, unlike a relational table, where every row has the same fixed columns.

**Relational table** (fixed schema, every row looks the same):

| message_id | receiver_id | sender_id | text  | timestamp |           |
|------------|-------------|-----------|-------|-----------|-----------|
| 1          | user_42     | user_7    | "hi"  | 100       | ← user_42 |
| 2          | user_99     | user_3    | "yo"  | 101       |           |
| 3          | user_42     | user_8    | "sup" | 102       | ← user_42 |
| 4          | user_15     | user_5    | "ok"  | 120       |           |
| 5          | user_42     | user_2    | "hey" | 150       | ← user_42 |

- More data means more rows (the table grows downward). Every row has exactly the same columns.
- user_42's messages are rows 1, 3, 5, mixed in with other users' rows.
- "All messages for user_42" → a **secondary index** on receiver_id finds the rows, then the DB jumps to each row, which can be anywhere on disk. Two hops.

**Wide-column store**, the same 5 messages, grouped by partition. Key: `PRIMARY KEY ((receiver_id), timestamp)`:
- receiver_id = partition key → keeps one user's messages together.
- timestamp = sort key → one entry per message, kept in time order.

How Cassandra stores it **internally**: each partition is **one** row of cells that grows sideways (its "width"):
```
user_42 │ (100,sender)=user_7 │ (100,text)="hi" │ (102,sender)=user_8 │ (102,text)="sup" │ (150,sender)=user_2 │ (150,text)="hey" │ → keeps growing
user_99 │ (101,sender)=user_3 │ (101,text)="yo" │
user_15 │ (120,sender)=user_5 │ (120,text)="ok" │
```

- Cell name = (sortKey's **value**, column **name**) → (100,sender) = sender of the message at timestamp 100.
- Each message has a **different** (receiver_id, timestamp) → its cells sit side by side, nothing is overwritten.
- user_42 has 3 messages → **wide** row (6 cells). user_99 and user_15 have 1 each → **narrow** rows (2 cells).
- New message for user_42 → its row gets wider. No new row is created.
- **Risk of confusion:** "one row" = Cassandra's **internal** view. In queries (CQL) you see 3 separate rows for user_42 (see 3.1).
- Everything with the same partition key is stored **physically together**; the partition key decides **where** (section 2). "All messages for user_42" = read that one partition. One hop.

Core difference:
- Relational = fixed columns per row, any query later via indexes.
- Wide-column = flexible columns per partition, **one** fast access pattern (fetch by partition key) built in.

---

## 2. Partition key: what it is ⭐

A partition key is **not** a special format: it's just a **value** from your own data (e.g. receiver_id). You choose it as "this decides where the row lives".
```
Partition key: receiver_id      Sort key (optional): timestamp
{ receiver_id: "user_42", timestamp: 100, sender: "user_7", text: "hi"  }
{ receiver_id: "user_42", timestamp: 150, sender: "user_2", text: "hey" }
{ receiver_id: "user_99", timestamp: 101, sender: "user_3", text: "yo"  }
```

- **The one rule that drives everything:** you can only read **efficiently** by partition key. A query without it = full scan.

---

## 3. Sort key / clustering key: order inside a partition, the "wide row" ⭐

Inside one partition, rows are stored contiguously and **pre-sorted** by the sort key (Cassandra: clustering key). On node C, one contiguous block on disk:
```
┌──────────────────────────────────────────────┐
│ Partition: user_42                           │
├──────────────────────────────────────────────┤
│ timestamp=100 | sender=user_7 | text="hi"    │
│ timestamp=150 | sender=user_2 | text="hey"   │
│ timestamp=203 | sender=user_9 | text="sup"   │
│ timestamp=340 | sender=user_1 | text="yo"    │
└──────────────────────────────────────────────┘
```

- "Everything for user_42" = read this **one** block sequentially, already in order: no sort step at query time.
- user_99 lives somewhere else, maybe on another node, and is never touched by this query.

**Why it's called "wide-column", Cassandra's internal view:** Cassandra stores the whole partition as **one giant row** of "cells". Each cell's name = (sort key value, column name): this is how Cassandra / Dynamo internally store it:
```
Partition user_42
  (timestamp=100, sender_id)  → "user_7"
  (timestamp=100, text)       → "hi"
  (timestamp=100, message_id) → "msg_1"
  (timestamp=150, sender_id)  → "user_2"
  (timestamp=150, text)       → "hey"
  … and so on
```

- A partition grows **wider** just by adding cells. user_42 may hold 4 messages and user_99 400: each partition's width is independent.
- New data = **append** new sort-key entries in the same partition; no other partition is touched. Before: user_42 has ts 100, 150, 203, 340 → new message at 512 → after: 100, 150, 203, 340, 512.

What the sort key lets you query (always inside **one** partition), with PK = tripId, SK = timestamp:
```
all points of trip 123          → Query(PK = 123)
points between 10:00 and 10:05  → Query(PK = 123, SK BETWEEN t1 AND t2)
latest 10 points                → Query(PK = 123, newest first, LIMIT 10)
   (DynamoDB: ScanIndexForward = false; Cassandra: WITH CLUSTERING ORDER BY (ts DESC))
```

**Composite sort key:** pack several fields into one key, most general first:
- SK = "2026-10-29#trip_789" → begins_with("2026-10") = all trips in October, already sorted by date.
- SK = "ORDER#2026-10-29" / "PAYMENT#…" → several item types in one partition, fetched by prefix.

Terminology map, the same concepts under different names:

| Concept                            | Cassandra term                           | DynamoDB term                      |
|------------------------------------|------------------------------------------|------------------------------------|
| Key that picks the node            | Partition key                            | Partition key / "hash key"         |
| Key that orders inside a partition | Clustering key                           | Sort key / "range key"             |
| Full primary key                   | `PRIMARY KEY ((pk), ck)`                 | Partition key + sort key           |
| Query one partition                | `SELECT … WHERE receiver_id = 'user_42'` | `Query(PartitionKey = 'user_42')`  |
| Range inside a partition           | `… AND ts > 100`                         | `KeyConditionExpression: SK > 100` |

### 3.1 Primary key in SQL vs primary key in NoSQL, and how writes are done ⭐

- In **both**: primary key = uniquely identifies **one** row. Two rows can never share the same primary key.
- Difference: Cassandra's primary key has **two** parts with **two** jobs.

|                                      | SQL                                         | Cassandra                                                |
|--------------------------------------|---------------------------------------------|----------------------------------------------------------|
| Primary key's job                    | Identify one row                            | Identify one row (same)                                  |
| Several columns?                     | Yes: composite PK, e.g. (order_id, line_no) | Yes: partition key + clustering key                      |
| Decides which machine holds the row? | No: the table lives on one server           | **Yes:** the partition-key part picks the node           |
| Decides row order on disk?           | Not something you design for                | **Yes:** the clustering part sorts rows in the partition |

- A Cassandra primary key = a composite key: the 1st part says **where** the row lives, the rest says in what **order**.

Example, WhatsApp messages (one chat → many messages):
```
PRIMARY KEY ((chat_id), sent_at)
              └ partition  └ clustering (sort)
Writes:
  (chat_A, 10:00:01) "hi"
  (chat_A, 10:00:05) "how are you"
  (chat_B, 10:00:07) "meeting at 5?"
  (chat_A, 10:00:09) "free today?"
How Cassandra stores them:
  Node 3 ── Partition chat_A ─────────────────────────
            │ sent_at  │ text          │
            │ 10:00:01 │ hi            │  ← row (chat_A, 10:00:01)
            │ 10:00:05 │ how are you   │  ← row (chat_A, 10:00:05)
            │ 10:00:09 │ free today?   │  ← row (chat_A, 10:00:09)
  Node 7 ── Partition chat_B ─────────────────────────
            │ 10:00:07 │ meeting at 5? │  ← row (chat_B, 10:00:07)
```

- 3 rows in chat_A: each has a **different** full primary key, stored sorted by time.
- "Last 50 messages of chat_A" = **one** fast read from **one** node.

**Risk: what if the key is only chat_id?** `PRIMARY KEY ((chat_id))`
```
Partition chat_A
          │ text: "free today?" │  ← ONE row; "hi" and "how are you" were OVERWRITTEN
```

- Every message had the same primary key (chat_A) → each write replaced the previous one.

How a write to an existing primary key behaves:

| Database                    | Write with an existing primary key                                      | Result for a log of 4 entries |
|-----------------------------|-------------------------------------------------------------------------|-------------------------------|
| Cassandra                   | Always an **upsert**: silently overwrites, last write wins              | 1 row, last value (wrong)     |
| DynamoDB                    | PutItem **replaces** the whole item; UpdateItem changes some attributes | 1 item, last value (wrong)    |
| DynamoDB + condition        | attribute_not_exists → the write is **rejected**                        | 1 item, first value (wrong)   |
| SQL INSERT / MongoDB insert | **Error**: duplicate key                                                | 1 record, first value (wrong) |

- Overwrite or error: the same key never gives 4 records. Each entry needs its **own** unique primary key.

Same table in SQL: `CREATE TABLE messages (chat_id ..., sent_at ..., text ..., PRIMARY KEY (chat_id, sent_at));`
- The uniqueness rule is **identical**: same (chat_id, sent_at) = same row.
- Difference: SQL has no idea of "chat_A's rows live on node 3, stored sorted"; Cassandra designs storage around it.

> [!TIP]
> **Rule:** many records share one **owner** (chat, driver, user) → put the owner in the **partition** key, and something **different** per record in the **clustering** key. Nothing different in the key → records collapse into **one** row.

### 3.2 TIMEUUID: a sort key that is unique and time-ordered ⭐

**Problem:** a timestamp alone as the sort key can collide.
- Two servers write a row for the same partition in the **same** millisecond → same (partition key, timestamp) → same primary key → the 2nd write **overwrites** the 1st (3.1). A row is silently lost.
- Need a sort key that is **unique** (no collision) and **time-ordered** (rows stay in the order they happened).

**TIMEUUID** = Cassandra column type = a version-1 UUID (128 bits) built from 3 parts:
```
┌──────────────────────────────┬────────────────┬───────────────────────┐
│ timestamp (100-ns precision) │ clock sequence │ node ID (per machine) │
└──────────────────────────────┴────────────────┴───────────────────────┘
   → gives the TIME ORDER         → breaks ties     → differs per server
```

- **Unique:** the same millisecond on 2 servers still gives 2 different IDs (node ID + clock sequence differ).
- **Time-ordered:** as a clustering column, Cassandra sorts it by its **time** part.
- **Cheap:** generated locally on each server, no DB call, no coordination. CQL: `now()` creates one.

Example, a payment audit log (`Designs/Payments`): one partition per payment, one row per status change:
```
CREATE TABLE payment_audit (
  tx_id     uuid,
  event_id  timeuuid,      -- unique + time-ordered
  status    text,
  PRIMARY KEY ((tx_id), event_id)
) WITH CLUSTERING ORDER BY (event_id ASC);

Partition tx_12
  │ event_id (timeuuid)       │ status      │
  │ 10:00:01.000 · node A · … │ IN_PROGRESS │
  │ 10:00:02.000 · node A · … │ PENDING     │
  │ 10:00:32.000 · node B · … │ FAILED      │  ← timeout job (server B)
  │ 10:00:32.000 · node C · … │ SUCCESS     │  ← bank callback (server C), SAME millisecond
```

- Both rows are **kept**: nothing overwritten.
- **Risk:** the log only **records** what happened. It does not decide which status wins: that is the Payments table's job.

DynamoDB has no TIMEUUID type, so build the same idea yourself:
- Composite string sort key: `"<timestamp>#<random id>"` (the same trick as the composite sort key in section 3).
- Or a ULID / UUIDv7: standard ID formats that are also unique + time-sortable.

> [!TIP]
> **Rule:** an append-only log (audit, events, messages) → sort key = TIMEUUID, never a bare timestamp.

---

## 4. Partitioning: which node stores a partition ⭐

How it picks the node (hashing):
- **This is consistent hashing (important):** the token ring is the hash ring, and adding a node moves only the keys in the range it takes over. Each node owns many small ranges (vnodes, num_tokens) for even load. Ring diagram: section 14.2 of `databases.md`.
- The DB hashes the partition key. The cluster's hash space (Cassandra's "token ring") is split into ranges, and each node owns a range (Cassandra default Murmur3 range: −2⁶³ … 2⁶³−1):
```
Node A owns 0 … 3,000,000,000
Node B owns 3,000,000,001 … 6,000,000,000
Node C owns 6,000,000,001 … max
hash("user_42") = 8,234,571,902 → Node C        hash("user_99") = 1,029,384,756 → Node A
```

- **Key insight:** hash(partition key) computes **which machine** holds the data → a "direct partition read", zero searching.
- DynamoDB does the same internally: hash(partition key) → an internal partition (max ~10 GB each; splits automatically).

Where a partition lands:
```
       hash(partition key)
              │
              ▼
     [ Node A ] [ Node B ] [ Node C ] [ Node D ]   ← physical machines
                                ▲
                      your partition lands HERE
                                │
           ┌──────────────────────────────────┐
           │ ALL rows for this ONE key,       │
           │ stored together, contiguous,     │
           │ pre-sorted by the sort key       │
           └──────────────────────────────────┘
```

---

## 5. Replication: how many copies and where they live ⭐

### 5.1 Replication factor + placement

- Each partition is stored on RF replicas (replication factor, usually RF = 3), on different nodes.
- Placement: hash(partition key) → a position on the token ring → walk **clockwise** and take the next RF nodes (skipping vnodes that sit on the same physical node).
- DC (datacenter) = a group of nodes, usually one region (us-east, eu-west). Each DC holds its own full set of RF replicas. "Local DC" = the DC your app talks to.

### 5.2 Leaderless: no primary

- No primary / master: every node is equal, every replica accepts writes.
- Any node can take a request and coordinate it (section 7).
- No failover step: a dead node ≠ election or pause; the other replicas keep serving. (Leader-based systems, such as Redis, Kafka and Postgres, must elect a new leader first.)

**Interview line:** "Each partition lives on RF = 3 nodes per datacenter, placed by walking the ring clockwise. Cassandra is leaderless: every replica accepts writes, so a dead node needs no failover; the others keep serving."

---

## 6. Consistency: how fresh a read is and how safe a write is ⭐

### 6.1 Consistency levels: ONE / QUORUM / ALL

- Consistency level (CL) = how many replica acks the coordinator **waits** for before replying "success". Chosen **per request**. It never changes how many replicas get the data (always all RF).

What big companies use (RF = 3):
```
LOCAL_QUORUM  majority (2 of 3) in the LOCAL datacenter  → the usual default in multi-DC production
QUORUM        majority (2 of 3) across all replicas      → single-DC setups
ONE           1 replica                                  → loss-tolerant data (logs, metrics, GPS pings)
```

Others (just know the definition):
```
ANY          success even if only a "hint" was stored for a down replica (weakest)
TWO / THREE  exactly 2 / 3 replicas
EACH_QUORUM  a majority in EVERY datacenter (slow, cross-region)
ALL          every replica → ONE node down = writes FAIL, so rarely used
```

### 6.2 Strong consistency: W + R > RF

- W = replicas that confirmed the write, R = replicas asked on a read. If W + R > RF, every read overlaps at least one replica with the latest write.
- QUORUM write + QUORUM read → 2 + 2 > 3: strong (and 1 node can still be down).
- ONE + ONE → 1 + 1 = 2: not strong → may read stale data; replicas only converge later (**eventual** consistency).

### 6.3 Limits + conditional writes

- No ACID transactions. A write is atomic + isolated only within **one** partition; no multi-partition transactions.
- Two concurrent writes to the same cell → last-write-wins (LWW) by timestamp. Need "update only if …"? → a conditional write.

**Conditional writes:** "write only if …" prevents double booking, overwrites and lost updates (see the Uber booking accept flow).
- DynamoDB: PutItem / UpdateItem with ConditionExpression:
```
attribute_not_exists(PK)     → create only if it doesn't exist
status = :requested          → accept a booking only once
```

- Cassandra: lightweight transactions (LWT): `INSERT … IF NOT EXISTS`, `UPDATE … SET … IF status = 'REQUESTED'`.
  - **Risk:** uses Paxos (replicas agree first, like a vote; ~4 round trips) → much slower; use only where correctness needs it.
- Multi-item: DynamoDB TransactWriteItems (up to 100 items, ACID).

**Interview line:** "RF 3 with LOCAL_QUORUM writes and reads: W + R > RF, so reads see the latest write, and one node can fail. ONE for loss-tolerant data; ALL is avoided because a single dead node blocks writes."

---

## 7. Query routing: who handles my request? ⭐

- There is **no** primary (section 5.2). Any node can take any request; for **that** request it becomes the **coordinator**. Coordinator = a per-request role, not a special node.
- Every node knows the whole ring (which node owns which token ranges) through gossip (section 10) → any node can work out where a key lives, with no lookup service.

The path of one request:
```
Client app (driver)
    │ ① hash(partition key) → token → which replicas own it   (token-aware driver)
    ▼
Coordinator  (usually one of the replicas itself → saves a network hop)
    │ ② sends the request to the RF replicas (picking the closest/fastest via the SNITCH)
    ▼
Replicas A, B, C  ──acks──▶ coordinator waits for CL acks (6.1) ──▶ reply to client
```

- **Token-aware** driver: the client library hashes the key itself and sends straight to a replica. Not token-aware → a random node coordinates → one extra hop.
- **DC-aware:** the driver prefers nodes in the **local** datacenter (pairs with LOCAL_QUORUM).
- **Snitch** = how a node knows the topology (which DC / rack each node is in) and which replicas are currently fastest → the coordinator reads from the closest ones.

---

## 8. Write model: commit log → memtable → SSTable ⭐

Every write on a replica node touches 3 places:
```
Client write
    │
    ├──▶ ① COMMIT LOG   (disk, append-only)  → crash safety: replayed if the node restarts (11.2)
    └──▶ ② MEMTABLE     (RAM, sorted by key)  → holds the latest data, also serves reads
             │
             │   → ACK sent back. Done! (just an append + a RAM insert → very fast)
             │
             ▼  when the memtable is full
         ③ FLUSH → written to disk as a new SSTable; its commit-log entries can be cleared
             │
             ▼  in the background
         COMPACTION → merges many SSTables into fewer, keeps only the newest version of each row
```

**SSTable (Sorted String Table)** = an **immutable** file on disk where rows are **sorted** by key.
- Written once, in one go, never edited. An update just writes a newer version into a newer SSTable.
- Sorted → fast lookups and range scans. Each SSTable also has an index + a bloom filter (a quick "is this key maybe in this file?" check).
- Compaction = periodically rewriting many SSTables into one.

**Gives: why writes are fast.** No disk seek, no read-before-write, no in-place update → great for write-heavy loads.

---

## 9. Read model: how a read finds the data ⭐

### 9.1 Read path on one replica

1. **Memtable** (RAM) → holds the newest writes, checked first.
2. **SSTables** on disk → each one's bloom filter says "this key is definitely **not** here" → skip that file without touching the disk.
3. In the SSTables that may have it → the partition index jumps straight to the partition's block, already sorted by the clustering key.
4. **Merge** every version found (memtable + SSTables) → the newest timestamp wins.

**Risk: why reads cost more than writes.** A key can be in the memtable + several SSTables → check newest first (bloom filters skip most files) and keep the newest version.

### 9.2 Reading across replicas: digest reads + read repair

- The coordinator asks the fastest replica for the full row and the others only for a **digest** (a hash). Digests match → reply. Mismatch → fetch full rows, return the newest, **read repair** the stale replica.

### 9.3 Why a partition read is fast (vs relational + index)

Relational (table + secondary index on receiver_id), **two** hops:
1. **Index lookup** → find the rows where receiver_id = user_X.
2. **Row fetch** → jump to each row's location on disk (scattered).

- At billions of rows the index is huge, costs extra writes on every insert, and lookup cost grows with the **whole** table.

Wide-column (partition key = receiver_id), **one** hop:
1. hash(receiver_id) → the exact node + the contiguous block for that partition.

- No index, no scattered rows. Cost depends only on **that** partition's size, not on how many billions of other rows exist.

|                     | Relational + index                               | Wide-column (Cassandra / DynamoDB)        |
|---------------------|--------------------------------------------------|-------------------------------------------|
| Storage             | table + separate index on the key column         | partition key = the physical address      |
| Read for one key    | 2 hops: index lookup → fetch scattered rows      | 1 hop: hash → node → one contiguous block |
| Read cost driven by | **total** table size (index grows with all rows) | only **that** partition's size            |
| Ordering            | ORDER BY at query time                           | sort / clustering key, pre-sorted on disk |
| Best fit            | flexible, ad-hoc queries                         | one fixed, known access pattern           |
| Design style        | data-first (store neutrally, ask anything later) | query-first (design around exact queries) |

---

## 10. Gossip: how nodes know who is alive, with no central server ⭐

How gossip spreads:
```
every 1 s, each node → picks 1–3 random peers → swaps what it knows:
  "A = UP (heartbeat 812), B = UP (heartbeat 640), token ranges, schema version …"
peers keep the newer info and pass it on → the whole cluster knows in ~log(N) rounds.
```

- **Failure detection** = phi accrual detector: each node learns the normal gap between a peer's heartbeats and computes a suspicion score φ. φ > threshold (phi_convict_threshold, default 8) → peer marked DOWN. Adapts to slow networks → fewer false alarms than a fixed timeout.
- Each node decides **locally**: no vote (unlike Redis Cluster's failover election).
- **Seed nodes** = a few well-known nodes that new nodes contact first to join the gossip.
- **Risk of confusion:** a DOWN node is **not** removed from the ring: it **keeps** its token ranges (most failures are temporary; reshuffling data on every blip would be costly). It leaves the ring only by operator action: `nodetool decommission` (alive, streams its data out) / `removenode` or replace (dead for good).

---

## 11. Fault tolerance: a node fails, the cluster keeps working ⭐

### 11.1 One replica dies: what happens

Setup: RF = 3 (replicas A, B, C), QUORUM reads + writes. Replica C dies.
1. **Detect** → gossip marks C DOWN within seconds (section 10). C keeps its token ranges.
2. **Writes** → the coordinator sends to A, B (C skipped) → 2 acks = QUORUM, accepted. It stores a **hint** for C.
3. **Reads** → asks A + B (2 = QUORUM) → at least one has the latest write: correct data.
4. **C returns** → replays its own **commit log** (11.2), then catches up on the writes it missed (11.3).
5. **C gone for good** → the operator **replaces** it; the new node streams its data from A and B.

- The client never sees an error. No election, no failover pause.

**What if the coordinator dies mid-request?** The client gets a timeout → the driver **retries** on another node. Make writes **idempotent** (same key + same values), since the first attempt may have partly succeeded.

### 11.2 Node restarts: recovering its own data

**What if the node crashes before the memtable is flushed?** (write model: section 8)
- The memtable (RAM) is lost, but the commit log (disk) survives → on restart the node **replays** the commit log to rebuild the memtable. Nothing it acknowledged is lost.
- **Risk:** by default the commit log is pushed to the physical disk only every ~10 s (`commitlog_sync: periodic`). A full power cut can lose the last ~10 s on **that** node; the copies on other machines still have it, and repair restores it.

### 11.3 How a returning node catches up

1. **Writes** → the coordinator skips the DOWN replica, succeeds if the CL is met, stores a **hint** for it.
2. **Hinted handoff** → node back UP (gossip sees it) → the hints are replayed to it (kept ~3 h, max_hint_window).
3. **Anti-entropy repair** → down longer than that → `nodetool repair` (compare Merkle trees, sync differences).
4. **Read repair** → a read that finds replicas disagreeing returns the newest and fixes the stale copy (9.2).

### 11.4 How much can fail? (RF = 3 per DC)

| Failure                           | Result                                                                                                              |
|-----------------------------------|---------------------------------------------------------------------------------------------------------------------|
| 1 replica down                    | Works: QUORUM reads + writes keep working                                                                           |
| 2 replicas of the same range down | Fails: QUORUM fails for those keys; ONE still works (but may be stale) → why replicas are spread across racks / AZs |
| a whole rack / AZ down            | Works: NetworkTopologyStrategy put each copy in a different rack → at most 1 of 3 copies lost                       |
| a whole DC / region down          | Works: the app switches to the other DC (LOCAL_QUORUM there); the failed DC catches up via hints / repair           |

**Interview line:** "Any node can coordinate a request: the token-aware driver hashes the key and sends it straight to a replica, which forwards to the other replicas and waits for the consistency level. If a replica dies, gossip marks it DOWN, QUORUM still succeeds on the other two, the coordinator stores hints, and the node catches up through commit-log replay, hinted handoff and repair. No leader election, so no downtime."

---

## 12. Query-first design: start from access patterns

- SQL: model the **entities** first (users, trips, drivers), write any query later.
- NoSQL: list the **queries** first, then design the keys so each query = **one** partition read.

How to do it:
1. Write down every access pattern: "get X by Y, sorted by Z".
2. For each one: partition key = what you look up **by** (Y); sort key = what you order or range **by** (Z).
3. One table (or GSI) per access pattern. Duplicating data across tables is **normal** (denormalisation).
4. A query that doesn't fit any key → add a table / GSI, or it doesn't belong in this database.

Example, Uber:

| Access pattern (the query)              | Table / key design                                                  |
|-----------------------------------------|---------------------------------------------------------------------|
| Route points of one trip, in time order | trip_points: PK = tripId, SK = ts                                   |
| A rider's past trips, newest first      | rider_trips: PK = riderId, SK = startTime#tripId                    |
| A driver's past trips                   | driver_trips: PK = driverId, SK = startTime#tripId (2nd copy / GSI) |
| Undelivered messages for a user         | inbox: PK = receiver_id, SK = ts (see section 17)                   |

- **Risk:** every copy must be updated on every write → more writes, and copies can briefly disagree.

---

## 13. Picking a good partition key (cardinality, hot partitions, size)

| Rule                                        | Bad key                             | Good key                                 |
|---------------------------------------------|-------------------------------------|------------------------------------------|
| High cardinality (many distinct values)     | country, status, vehicleType        | userId, tripId, deviceId                 |
| Even traffic (no single key gets most load) | date = today (all writes on 1 node) | date#shard (spread over N keys)          |
| Bounded size (stops growing)                | chatId (grows forever)              | chatId#yyyy-mm (one partition per month) |
| Matches the main query                      | userId when you query by tripId     | the field the query filters on           |

**Risk: hot partition.** One key gets most of the traffic → that **one** node is overloaded while the others sit idle.
- Cassandra: one node maxes out. DynamoDB: per-partition caps (~3,000 reads/s, ~1,000 writes/s) → throttling.
- Fix, **write sharding**: add a suffix so one logical key becomes N physical keys:
```
PK = "2026-10-29"  →  PK = "2026-10-29#" + (hash(eventId) % 10)   → writes spread over 10 partitions
```

  Read = query all 10 keys in parallel and merge (scatter-gather).
- Celebrity / viral keys (one user with 50M followers) → split that key, or cache it in front (Redis).

**Risk: partition size.** Everything for one key lives together, so an unbounded key grows forever.
- Cassandra guidance: keep partitions under ~100 MB (trouble beyond ~1 GB).
- DynamoDB: ~10 GB per internal partition (and per partition-key value if the table has an LSI).
- Fix: add time to the key (chatId#yyyy-mm), delete data once used (inbox: delete on delivery, section 17), or set a TTL (time to live, auto-expiry).

---

## 14. Querying by another field (secondary access)

Wide-column stores are bad at "find all X where Y" outside the key you designed (e.g. "all messages containing 'urgent'"). That needs a full scan or a second structure. Relational DBs give any WHERE clause for free; here you design access patterns **up front**.

Cassandra:
- Create **another table** keyed the new way, and write to both (denormalise; the app keeps them in sync).
- Materialized view: Cassandra keeps the copy for you. **Risk:** known consistency issues → many teams avoid it.
- Built-in secondary index: asks **every** node. **Risk:** slow at scale (the newer SAI index is better).

DynamoDB:
- GSI (Global Secondary Index): any new PK + SK, kept in sync automatically (eventually consistent).
- LSI (Local Secondary Index): the **same** PK, a different SK; must be created with the table; strongly consistent.
- Scan: reads the whole table. **Risk:** avoid on the hot path.

Full-text or many-filter search → send the data to Elasticsearch (CQRS), don't force it into the NoSQL table.

---

## 15. SQL vs NoSQL: how to choose

Ask in this order:
```
1. Need multi-row transactions or joins (money, bookings, inventory)?       → SQL
2. Queries unknown or changing (admin search, reports, ad-hoc filters)?     → SQL
3. Huge volume of simple key-based reads/writes (history, feeds, events)?   → NoSQL
4. Write rate beyond one primary (≫ 10K–50K/s) or multi-region writes?      → NoSQL
5. Not sure?                                                                 → Postgres (scales further than people think)
```

| Pick SQL (Postgres)                             | Pick NoSQL (DynamoDB / Cassandra)                            |
|-------------------------------------------------|--------------------------------------------------------------|
| bookings, payments, orders, inventory, users    | location history, chat messages, feeds, events, sessions     |
| relations + joins                               | one main access pattern per table                            |
| multi-row ACID transactions, strong consistency | massive volume, partitioned, mostly eventual consistency     |
| queries unknown or changing (admin, reports)    | queries known up front                                       |
| write rate fits one primary (~10K–50K/s)        | write rate beyond one primary, or multi-region active-active |

- Many designs use **both**: Postgres for core records, DynamoDB / Cassandra for the high-volume data. Uber: bookings + payments → Postgres; trip route points → DynamoDB / Cassandra; live locations → Redis.
- **Avoid:** picking NoSQL "for scale" when the data is relational and fits one Postgres primary: you lose joins and transactions for nothing.

---

## 16. Cassandra vs DynamoDB: when to pick which

Same data model (partition key + sort key, scale by adding partitions). The difference is **who runs it** and **where it runs**.

Strengths:

|               | DynamoDB                                                    | Cassandra                                              |
|---------------|-------------------------------------------------------------|--------------------------------------------------------|
| Operations    | fully managed / serverless: no servers, repairs, tuning     | you (or a vendor) run the cluster → full control       |
| Where it runs | AWS only                                                    | anywhere: on-prem, any cloud, multi-cloud              |
| Scaling       | automatic (on-demand), pay per request                      | add nodes, near-linear; very high **sustained** writes |
| Cost          | cheap for small / spiky traffic; costly at huge steady load | ops cost up front; cheaper at massive steady scale     |
| Multi-region  | Global Tables (managed, last writer wins)                   | multi-datacenter replication built in                  |
| Consistency   | eventual or strong reads (strong within 1 region)           | tunable per query (ONE / QUORUM / ALL)                 |
| Ecosystem     | IAM, Streams → Lambda, TTL, backups built in                | open source, no vendor lock-in                         |

Weaknesses (risks):

| DynamoDB                                                       | Cassandra                                             |
|----------------------------------------------------------------|-------------------------------------------------------|
| AWS lock-in                                                    | heavy ops: repair, compaction, tombstones, JVM tuning |
| 400 KB item limit, per-partition caps (~3,000 RCU / 1,000 WCU) | no real transactions (LWT only, one partition)        |
| 100 items per transaction                                      | bad data model → huge partitions / tombstone pain     |
| big bill at very high constant throughput                      | needs an experienced team to run it                   |

- **Tombstone** = the marker a delete writes instead of removing data; too many of them slow reads down.

When to pick:
- **DynamoDB** → already on AWS, small team / no DB ops, spiky or unknown traffic, want to start fast. Typical: sessions, carts, profiles, metadata, most product backends.
- **Cassandra** → must run outside AWS or multi-cloud, massive **constant** write volume (time series, IoT, chat, location history), active-active across datacenters. Examples: Netflix, Apple, Instagram. Discord moved Cassandra → ScyllaDB (C++ rewrite, same model).
- **Middle ground:** managed Cassandra (Amazon Keyspaces, DataStax Astra) = the Cassandra API without the ops.

---

## 17. Offline message delivery (WhatsApp-style inbox)

**Why it fits:** there is **one** narrow, fixed access pattern: "give me everything for receiver_id = user_X". This table never needs:
- "all messages sent **by** user Y",
- "all messages containing word Z",
- multi-column filters / arbitrary WHERE.

So the flexibility a relational DB pays for (indexes, joins) is wasted here, while the partition read is the cheapest operation possible.

**Data model:** partition key = receiver_id; sort key = timestamp (or a monotonic message ID).

On connection established:
1. Direct partition read (not an indexed WHERE scan):
```
Cassandra: SELECT * FROM inbox WHERE receiver_id = 'user_X'
DynamoDB:  Query(PartitionKey = 'user_X')
```

2. Deliver each item over the live connection **in order**: the sort key gives the order, no extra sort.
3. Delete / mark delivered **each** item as it's confirmed: don't wipe the whole partition if only some were delivered. (Deleting keeps the partition small, section 13; a TTL also helps.)

Real-world retention trade-off:
- WhatsApp keeps undelivered messages only for a **bounded** window (historically ~30 days, often shorter). If the device doesn't reconnect in time, the message is dropped.
- That's a deliberate privacy / simplicity choice, not a Cassandra limit. Say it explicitly instead of assuming "never lose a message" is the only valid requirement.

---

## 18. Related notes

- [`databases.md`](databases.md): SQL, sharding, replication
- [`Kafka.md`](Kafka.md): partitions and consumer groups, durability, delivery guarantees
