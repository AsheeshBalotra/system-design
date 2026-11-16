# Redis and Caching Notes (System Design interviews)

**Abbreviations**
- **AOF:** Append-Only File (Redis's write log for persistence)
- **CDC:** change data capture (reading the DB's own change log)
- **CRC16:** Cyclic Redundancy Check, a 16-bit hash function (picks a key's slot)
- **DLQ:** dead-letter queue
- **EX:** EXpire, in seconds (a SET option)
- **FIFO / LIFO:** first in, first out / last in, first out
- **HA:** high availability
- **LRU / LFU:** least recently used / least frequently used (eviction policies)
- **NX:** Not eXists: set only if absent (a SET option)
- **RDB:** Redis Database (a point-in-time snapshot for persistence)
- **TTL:** time to live (auto-expiry)

Redis = the caching database software. A key-value pair store | single-threaded | stores data in RAM (random access memory) → very fast, <1 ms. This file also holds the general caching notes (section 10). Related: `databases.md`, `Kafka.md`, `networking.md`.

## Contents

Redis basics:

1. Data types + operations
   - 1.1 Keys and TTL (time to live)
   - 1.2 KEYS * vs SCAN (important)
   - 1.3 String
   - 1.4 Hash
   - 1.5 Set
   - 1.6 List
   - 1.7 Sorted set (ZSet)

Redis Cluster (scaling beyond one node):

2. The problem it solves
3. What is a slot? (important)
   - 3.1 How a key reaches its node: two separate steps
   - 3.2 How slot ranges are assigned to nodes
   - 3.3 Why slots, and not hashing straight to nodes? (important)
   - 3.4 Where the slot → node mapping is kept
   - 3.5 Adding or removing a node (resharding) (important)
4. Multi-key operations and hash tags
5. Gossip protocol
6. Failover: how Redis Cluster handles node failure (important)
7. One-line summary (cluster)

Redis in system design (how Redis is used as a component):

8. Redis in system design: where it sits and the roles it plays
   - 8.1 How Redis is added as a component
   - 8.2 Roles Redis plays in a design
   - 8.3 Redis beyond the basic structures (Pub/Sub, Streams, HyperLogLog, Bitmap, Geo, Bloom filter)
   - 8.4 Distributed lock with Redis (important)
   - 8.5 When to use Redis, and when not

Key terms:

9. Key terms: throughput, stream, batch

Caching:

10. Caching (hit vs miss)
    - 10.1 Caching strategies: cache-aside, read-through, write-through, write-behind (important)
    - 10.2 Eviction policies: LRU, LFU, TTL, FIFO, LIFO
    - 10.3 How the cache is updated when the DB is written: industry patterns (important)
    - 10.4 Cache invalidation: "the hard problem"
    - 10.5 Cache penetration
    - 10.6 Cache avalanche
    - 10.7 Cache stampede (thundering herd): problem, single-flight lock, lock pitfalls, TL;DR (important)

## Cheat sheet

The model (section 1):
- Redis = in-memory key-value store, single-threaded, <1 ms, ~100k+ ops/sec (operations per second) per node. Used as a cache in front of the DB (database).
- Fast because: data in RAM (~100 ns) + single-threaded (no lock overhead).
- It is a **data-structure** server (not just strings) + TTL (auto-expiry) + eviction (LRU = least recently used / LFU = least frequently used, when full).
- Single-threaded → every command is **atomic** (great for counters and locks).

Persistence / HA / scale:
- Persistence: RDB (Redis Database, snapshot) + AOF (Append-Only File, write log) → survives a restart.
- HA (high availability): Sentinel (auto-failover). Scale: Cluster (sharding via 16,384 slots).
- **Risk:** async replication → can **lose** writes on failover → use it for cache / sessions, **not** as the source of truth for critical data.

Which type? (section 1):

| Need                               | Type       | Commands                       |
|------------------------------------|------------|--------------------------------|
| Cache a value / counter / lock     | STRING     | SET / GET / INCR / SET … NX EX |
| Store an object (update one field) | HASH       | HSET / HGET / HINCRBY          |
| Unique items / tags / membership   | SET        | SADD / SISMEMBER / SINTER      |
| Queue / recent items (ordered)     | LIST       | LPUSH + RPOP (FIFO)            |
| Leaderboard / ranking / rate-limit | SORTED SET | ZADD / ZINCRBY / ZREVRANGE     |

- FIFO = first in, first out (the oldest item is served first).
- Keys: EXISTS, DEL, EXPIRE key 60, TTL key. Avoid KEYS in prod (slow) → use SCAN (1.2).
- Distributed lock = `SET lock:1 "x" NX EX 10` (NX = Not eXists, set only if absent; EX = EXpire in seconds).

Cluster (sections 2–7):
- Slot = CRC16(key) % 16384 (CRC16 = Cyclic Redundancy Check, a 16-bit hash function; fixed forever: **one** hash, permanent per key). Slot → node = a stored **topology table** lookup, not a 2nd hash.
- Scaling = **migrate** slot ranges to a new node (`redis-cli --cluster reshard`, live). Never add slots.
- Why a table, not slot % node_count: node_count changes on every scale → nearly all data would move.
- Multi-key ops across slots **error** → use hash tags: user:{123}:feed and user:{123}:profile land on the same slot.
- Gossip: peer-to-peer PING/PONG, no central coordinator, every node holds the full topology.
- Failover: a majority of nodes agree a primary is down → its replica is promoted. Min 3 primaries; production = 3 primaries + ≥1 replica each (6 nodes).
- Client: any node answers "MOVED → ask Node X"; the client library caches the slot map, so app code looks like single-node Redis.

Sharding vs replication:
- Sharding (slots) = different data on different nodes → storage + write throughput.
- Replication (per shard) = copies of one shard → read throughput for **that** shard + failover. Replica count is a per-shard choice.
- Hot keys (celebrity) can't be predicted by hashing → (1) monitor and add replicas to the hot node, or (2) isolate known-hot keys into their own heavily replicated cache tier.

Redis in system design (section 8):
- Sits **beside** stateless app servers as a shared in-memory layer; the DB stays the source of truth. If Redis is down → fall back to the DB (rate-limited).
- Roles: cache · sessions · rate limiter · leaderboard · distributed lock · counters · queue (LIST / Streams) · Pub/Sub fan-out · unique counts (SET / HyperLogLog) · geo.
- Beyond basics: Pub/Sub = fire-and-forget, not stored · Streams = persisted log + consumer groups + acks · HyperLogLog = approximate unique count in ~12 KB · Bitmap = 1 bit per user · Bloom filter = "definitely not / maybe present".
- Lock: `SET lock:<key> <token> NX EX 10`; release via atomic Lua only if the token matches. Failover can give **two** holders → fine for efficiency, **not** for money / inventory (use DB transactions).

Caching (section 10):
- Strategies: cache-aside (the app loads on a miss) · read-through (the cache loads on a miss) · write-through (sync to the DB, consistent, slower writes) · write-behind (async batch to the DB, fast, can **lose** data on a crash).
- Eviction: LRU (default choice) · LFU (long-term popular) · TTL (bounds staleness) · FIFO / LIFO.
- Penetration = keys that exist nowhere → cache null with a short TTL, or a Bloom filter. Avalanche = many keys expire together → jitter the TTLs + an HA cache.
- Stampede = a hot key expires, N requests hit the DB → distributed lock (single-flight): `SET lock:<key> <uuid> NX EX 10`. The lock needs a TTL (no deadlock) + a unique token, released via atomic Lua (no wrong-lock delete).
- The Redis lock is best-effort efficiency, **not** correctness → money / strict exclusion = the DB's own transactions.
- Update on a DB write: write the DB, then **delete** the cache key (+ TTL as a safety net); at scale CDC / commit-log tailing → Kafka → invalidate (Facebook memcache, LinkedIn Databus).

Key terms (section 9):
- Throughput = volume per unit time (events/sec); latency = the time for **one** request. Batch = process later in one go. Stream = a continuous, real-time, retained log.

---

## 1. Data types + operations

### 1.1 Keys and TTL (work on any type)

```
EXISTS key              → does key exist? (1/0)
DEL key                 → delete a key
EXPIRE key 60           → auto-delete after 60 sec
TTL key                 → seconds left before expiry
```

### 1.2 KEYS * vs SCAN (important)

**Why it matters:** Redis runs commands on **one** thread, so a single long command freezes every other client.

**KEYS pattern:**
- Syntax: `KEYS pattern`. The argument is a glob-style pattern, not a normal key name. It returns every key that matches (key **names** only, never the values).
- Walks the **whole** keyspace in **one** command and returns every matching key → O(N) in the total number of keys.
- While it runs, **no** other command is served → latency spikes, timeouts, the node looks "down". 50M keys = 50M checks in one go, plus one huge reply held in memory.
- Fine on a tiny local / dev instance. **Never** in production.

Example: Redis holds user:1, user:2, user:15, session:1, session:9, order:100:
```
KEYS *              → all six keys
KEYS user:*         → "user:1", "user:2", "user:15"
KEYS session:?      → "session:1", "session:9"
KEYS user:1?        → "user:15"
KEYS order:[0-9]*   → "order:100"
```

**SCAN cursor [MATCH pattern] [COUNT n]:**
- Returns a **small** batch of keys plus a new **cursor** (a position marker). Start with cursor 0, pass the returned cursor into the next call, stop when it returns 0 again:
```
SCAN 0     MATCH user:* COUNT 100   → cursor 4096,  [user:1, user:7, ...]
SCAN 4096  MATCH user:* COUNT 100   → cursor 12288, [user:9, ...]
...
SCAN 98304 MATCH user:* COUNT 100   → cursor 0,     [...]        ← done
```

- Each call does only a little work, so other clients' commands run in between → the server stays responsive.
- COUNT is a **hint** for how many keys to examine per call, not how many come back. A batch can be short or even empty (MATCH filters it): only a returned cursor of 0 means finished. The cursor is opaque: don't assume it counts 0..N.
- SSCAN / HSCAN / ZSCAN = the same idea for the members of a set / hash / sorted set (use them instead of SMEMBERS / HGETALL on huge ones).

KEYS vs SCAN:

|                       | KEYS pattern                               | SCAN cursor                                                       |
|-----------------------|--------------------------------------------|-------------------------------------------------------------------|
| Work per call         | **all** keys in one go (O(N))              | a small batch per call (total still O(N), spread out)             |
| Blocks other clients? | **Yes**: the whole node freezes until done | No: other commands run between calls                              |
| Result                | one big list of every match                | cursor + a few keys; repeat until cursor = 0                      |
| Duplicates?           | No                                         | Possible: dedupe in your code                                     |
| Keys changing mid-way | not an issue (one atomic pass)             | may or may not appear; keys present the whole time are guaranteed |
| Production use        | **Never**                                  | Yes                                                               |

Risks of SCAN:
- The same key can come back **more than once** → dedupe in your code (e.g. collect into a set).
- In Redis Cluster, SCAN covers **one** node only → run it on every primary.
- It is still O(N) overall: it just spreads the work out. Don't scan in a hot request path.

**Interview one-liner:** "KEYS is O(N) in one blocking call, which stalls a single-threaded Redis. SCAN walks the keyspace with a cursor in small batches, so I use SCAN in production and handle duplicates."

### 1.3 String: caching values, counters

**Definition:** the simplest type: **one** key holds **one** value (text, a number, JSON text, even binary data; up to 512 MB). Every other type is built from strings, and a number is just a string that INCR can do math on.
```
SET user:1 "Asha"           → store a value
GET user:1                  → "Asha"
SETEX session:1 3600 "abc"  → set WITH expiry (set + expire in one)
SET lock:1 "x" NX EX 10     → set only if absent (NX = Not eXists) + expiry (EX = EXpire, in seconds)  (DISTRIBUTED LOCK!)
INCR views                  → atomic +1   (views, likes)
INCRBY views 10             → atomic +10
```

- **Note:** the ":1" in user:1 is just a community **naming** convention (type:id), **not** syntax: "user:1" is one plain string key. It keeps keys distinct (user:1 vs user:2 vs session:1) so one never overwrites another; the hash / lookup runs on the whole **key**, never the value.

### 1.4 Hash: store an object (fields under one key)

**Definition:** **one** key holding many field → value pairs, like a mini dictionary / row. Fields and values are strings, and it is flat (a field's value can't be another hash or list).
```
"user:1" → { name:"Asha", email:"a@x.com", age:29 }
HSET user:1 name "Asha" email "a@x.com" age 29  → set fields
HGET user:1 email                               → "a@x.com"  (one field)
HGETALL user:1                                  → all fields + values
HMGET user:1 name age                           → several fields
HINCRBY user:1 age 1                            → atomic increment a field BY 1 (last number = amount; age 29 → 30)
HDEL user:1 age                                 → delete a field
```

- **Why** (vs a JSON (JavaScript Object Notation) string): update **one** field directly, with no read-parse-rewrite of the whole object.

### 1.5 Set: unique items, tags, membership (unordered, no duplicates)

**Definition:** a set is a collection of **unique** elements, each a string or a number (numbers are stored as strings: 42 = "42"). A hash / list / another set can **not** be a member (no nesting): store its key name (e.g. "user:1") or a JSON string instead.
```
SADD tags "redis" "db"   → add members (dupes ignored)
SMEMBERS tags            → list EVERY item stored in the set "tags" (member = one item in the set)
                           Output: "redis", "db" (any order — sets are unordered). Slow on huge sets → use SSCAN
SISMEMBER tags "redis"   → is it a member? (1/0)
SREM tags "db"           → remove a member
SCARD tags               → count of members
SINTER set1 set2         → intersection (e.g. mutual friends)
```

### 1.6 List: queues, recent items (ordered, allows duplicates)

**Definition:** an ordered sequence of string items (kept in insertion order, duplicates allowed) that you add to / remove from at either end. Fast at the two ends, slow to reach the middle.
- **Note:** "queue" is just the **key name** of the list (any name works: jobs, emails:pending...), not a Redis keyword. "job1" / "job2" are the **values** (items) being added into that list. The list is created automatically on the first push.

The commands:
```
LPUSH queue "job1"      → add item "job1" to the LEFT end (head) of the list named "queue"
RPUSH queue "job2"      → add item "job2" to the RIGHT end (tail) of the list named "queue"  → list is now: job1, job2
LPOP queue              → remove & return from left
RPOP queue              → remove & return from right
LRANGE queue 0 -1       → all elements
LLEN queue              → length
```

### 1.7 Sorted set (ZSet): leaderboards, ranking, rate limiting

**Definition:** like a set (members are **unique** strings), but every member also carries a numeric **score**, and Redis keeps the members sorted by score automatically. Scores can repeat; members can't.
```
ZADD board 100 "Asha" 95 "Bob"   → add members with scores
ZINCRBY board 10 "Bob"           → add 10 to Bob's score
ZREVRANGE board 0 2 WITHSCORES   → TOP 3 (highest→lowest)  ← leaderboard!
ZRANGE board 0 -1 WITHSCORES     → all, lowest→highest
ZRANK board "Asha"               → position
ZSCORE board "Asha"              → score
```

---

## 2. The problem it solves

A single Redis instance is capped by **one** machine's RAM (storage) and **one** machine's CPU / network (~100k ops/sec ceiling, see "The model" in the cheat sheet). Redis Cluster is Redis's **own** built-in feature that runs Redis across many machines, so they act like one bigger, faster Redis together.

---

## 3. What is a slot? (important)

**Definition:** a slot is a virtual, numbered bucket that keys are grouped into. A Redis Cluster **always** has exactly 16,384 slots, numbered 0–16383.
- **Fixed** forever: the slot count is the same whether you run 3 nodes or 60. It is **not** a storage limit and **not** the node count.
- **Virtual:** a slot is not a machine or a folder; it is just a number a key's hash falls into, used to decide which node owns that key.
- One slot holds **many** keys (e.g. 500M keys ÷ 16,384 slots ≈ 30,500 keys per slot on average). Slots never "fill up".

### 3.1 How a key reaches its node: two separate steps

The full path for one key, end to end:
```
"feed:user_12345"
   │  CRC16(key) % 16384          ← THE ONE hash, permanent for this key
   ▼
slot 8842
   │  lookup in slot → node table ← NOT hashing, just checking a stored table
   ▼
Node 6                            ← can change over time if the cluster is resharded
   │
   ▼
Node 6 physically stores/serves the actual value in its own RAM
```

### 3.2 How slot ranges are assigned to nodes

Done **once** at setup, by simple arithmetic (not hashing): an admin (or `redis-cli --cluster create`) divides the 16,384 slots across the nodes into ranges:
```
3 nodes :  Node A: slots 0–5460  |  Node B: slots 5461–10922  |  Node C: slots 10923–16383
10 nodes:  16,384 ÷ 10 ≈ 1,638 slots each  (Node 1: 0–1638, Node 2: 1639–3276, ... )
```

- The default setup gives each node **one** continuous range. After resharding a node can own several separate ranges: the only rule is that every slot is owned by exactly **one** primary node.
- The assignment is **not** permanent: it changes only when you **deliberately** add / remove a node and reshard (3.5). Key → slot never changes; only slot → node ownership does.

### 3.3 Why slots, and not hashing straight to nodes? (important)

The obvious way is `node = hash(key) % number_of_nodes`, and it breaks the moment you add a node. The node count is **inside** the formula, so going from 3 → 4 nodes changes the answer for almost every key. Example with hash values 1–12:
```
3 nodes: hash % 3            4 nodes: hash % 4
 1 → B                        1 → B   (same)
 2 → C                        2 → C   (same)
 3 → A                        3 → D   (moved)
 4 → B                        4 → A   (moved)
 5 → C                        5 → B   (moved)
 6 → A                        6 → C   (moved)
 7 → B                        7 → D   (moved)
 8 → C                        8 → A   (moved)
 9 → A                        9 → B   (moved)
10 → B                       10 → C   (moved)
11 → C                       11 → D   (moved)
12 → A                       12 → A   (same)
```

- 9 of 12 keys moved just for adding **one** machine. At 500M keys that is hundreds of millions of keys copied between machines → heavy network load, slow requests, cache misses while data sits on the wrong node.

**The fix = a middle layer:** `key ──hash % 16384──▶ slot (fixed forever) ──table──▶ node`. The slot count never changes, so a key never changes slot. Only the slot → node table changes when you scale.

The same 12-key example with slots (imagine 12 slots, 3 nodes, 4 slots each):
```
A: slots 0–3     B: slots 4–7     C: slots 8–11
Add a 4th node → no recomputing, just move a few whole slots:
A: 0–2     B: 4–6     C: 8–10     D: 3, 7, 11
```

- Only the keys in slots 3, 7 and 11 move. Every other key stays exactly where it was.
- **What you get:** small controlled moves (done **live**, no downtime) | predictable (keys never change slots) | cheap routing (the table is a small array in each node's RAM).

### 3.4 Where the slot → node mapping is kept

**The table** (called the **topology table**): an in-memory array of 16,384 entries, one per slot, each saying which node owns that slot:
```
slot 0     → Node A
slot 1     → Node A
slot 5461  → Node B
...
slot 10923 → Node C
```

- A lookup is just indexing into the array, owner = table[slot]: O(1), and it costs nothing compared with the hash.

**Where it lives:** on **every** node. There is no central server or database holding it: each node keeps its **own** full copy in RAM, together with the rest of the cluster state (which nodes exist, primary or replica, up or down).
- **Kept in sync by gossip:** nodes exchange PING/PONG messages on the cluster bus port (main port + 10000). When ownership changes (reshard, failover), the update spreads through these messages and every node updates its copy (section 5).
- **Saved to disk** per node in `nodes.conf`, so a node remembers the cluster layout after a restart: a local recovery copy, **not** a central store.
- **How it is used:** a node gets a command → computes the key's slot → looks up its **own** copy → serves it if it owns the slot, otherwise replies "MOVED → Node X".
- See it yourself: `CLUSTER SLOTS` / `CLUSTER NODES`.

### 3.5 Adding or removing a node (important)

You **never** add or remove slots (always 16,384). You **move** existing slot ranges between nodes: this is called **resharding**.

**Add a node:** migrate some existing slot ranges to it:
```
BEFORE (3 nodes): Node A: 0-5460 | Node B: 5461-10922 | Node C: 10923-16383
Add Node D → MIGRATE some ranges from A/B/C to D:
AFTER (4 nodes):  Node A: 0-4095 | Node B: 4096-8191 | Node C: 8192-12287 | Node D: 12288-16383
```

- `redis-cli --cluster reshard` physically moves the real key-value data for the reassigned ranges, then updates the topology table cluster-wide. It can happen **live**, without downtime (MIGRATING / IMPORTING states let the cluster keep serving traffic mid-move).

**Remove a node:** the reverse. First migrate **all** of that node's slots to the remaining nodes (reshard), then remove the now-empty node (`redis-cli --cluster del-node`).

**Why it is cheap:** only the keys inside the moved slots travel; every other key stays put. Compare that with hash % node_count, where nearly everything moves.

---

## 4. Multi-key operations: the sharp edge

Commands touching keys on **different** slots (e.g. MGET on 2 keys hashing to different slots) will **error** in cluster mode, unlike single-node Redis.

**Fix, hash tags:** force related keys onto the **same** slot using {...}:
```
user:{123}:feed
user:{123}:profile
```

- Only the part inside {} is hashed → both keys are guaranteed the same slot / node → safe to use together in multi-key operations.

---

## 5. Gossip protocol

Every node talks directly to every **other** node (peer-to-peer) with periodic PING/PONG messages, so the whole cluster shares one view of who owns which slots and who is up or down.
- No central coordinator → no single point of failure in the coordination itself (other than whichever node is actually down).

---

## 6. Failover: how Redis Cluster handles node failure (important)

Node A (primary, owns slots 0-5460) + replica A1 (a continuously synced copy). Node A crashes:
1. The gossip protocol detects missed pings from A.
2. A **majority** of nodes must agree A is actually down (a quorum: avoids a false failover from just one node's flaky network view).
3. Replica A1 is **promoted** to primary for slots 0-5460.
4. The topology is updated cluster-wide; clients are redirected to A1 from then on.

- **Minimum cluster size:** 3 primaries (needed for the quorum to work at all).
- **Production recommendation:** 3 primaries + ≥1 replica each = 6 nodes minimum.

**Replication is async only:** Redis supports only **async** replication. The primary acknowledges the client **before** the replicas have the write, and there is no fully synchronous mode (`WAIT` only makes the client wait for replica acknowledgments; it does not make replication synchronous). That is why a failover can lose the last few acknowledged writes.

**Who manages it:** the cluster nodes **themselves**: no Sentinel, no external manager. Nodes watch each other over the cluster bus (gossip) and run the election.

How a node failure is handled:
- **Detect:** a node that gets no reply within `cluster-node-timeout` (default 15 s) marks that peer PFAIL (possibly failed: only its own opinion). When a **majority** of **primaries** report the same node as failing, it becomes FAIL and is broadcast to everyone. Only FAIL starts a failover.
- **Elect:** the failed primary's replicas wait a short delay (the one with the most data, i.e. the highest replication offset, waits least), bump the epoch and ask every primary for a vote. Each primary votes **once** per epoch, and the replica needs a **majority** of primaries. A replica that was cut off from its primary for too long is skipped (`cluster-replica-validity-factor`), so a very stale copy is never promoted.
- **Promote:** the winner takes over the failed primary's slots with a higher configEpoch and broadcasts it. The higher epoch wins any conflict, so every node updates its topology table.
- **Redirect:** clients see connection errors or "MOVED → new node" for those slots and refresh their slot map; app code needs no special handling.
- **Timeline (defaults):** t=0 crash → ~15 s until FAIL → ~1–2 s election → new primary serving ≈ the node timeout + a couple of seconds. Lowering the timeout speeds this up but raises the risk of false failovers.

Failure cases:
- **A replica dies:** nothing changes for writes: its primary keeps serving and slot ownership is unchanged. The replica restarts and resyncs (a partial resync from the primary's backlog if the gap is small, else a full copy).
- **A primary dies (it has a replica):** the failover above: detect → elect → promote → redirect.
- **A primary and all its replicas die:** those slots now have no owner. With the default `cluster-require-full-coverage yes`, the **whole** cluster stops accepting queries; with `no`, the other slots keep working and only the lost slots fail.
- **Network partition:** the side holding a **majority** of primaries elects new primaries and keeps serving. The minority side stops serving after about the node timeout, so writes sent to a minority primary in that window are **lost** when it rejoins.
- **The old primary comes back:** it sees a higher epoch owning its slots, turns itself into a replica of the new primary, and discards any writes the new primary does not have.

Other operations:
- **Planned maintenance:** run `CLUSTER FAILOVER` on a replica: a coordinated switch (the primary pauses writes, the replica catches up, roles swap) with **no** data loss.
- **Lone primary:** replica migration (`cluster-migration-barrier`) moves a spare replica to a primary that has none, so one failure does not leave a shard unprotected.
- **Limits:** replication is **asynchronous**, so a few seconds of acknowledged writes can be lost on failover: not a replacement for a source-of-truth DB. To bound the loss use `min-replicas-to-write` / `min-replicas-max-lag` (trade-off: writes fail when too few replicas are in sync) or `WAIT` on important writes (trade-off: extra latency).

---

## 7. One-line summary (cluster)

**Interview one-liner:** "Redis Cluster fixes a key to one of 16,384 slots via a single hash (CRC16 % 16384, permanent for that key), and a separately-stored topology table maps each slot range to the node currently responsible for it. Scaling means migrating slot **ranges** to new nodes, never creating new slots. Nodes gossip peer-to-peer with no central coordinator, replicas per shard give read-scaling + quorum-based automatic failover, and cluster-aware clients handle all the routing transparently via the MOVED redirect mechanism."

---

## 8. Redis in system design: where it sits and the roles it plays

### 8.1 How Redis is added as a component

Redis sits **beside** the application servers as a shared, very fast, in-memory layer. The app servers stay **stateless**; anything they must share (cache, sessions, counters, locks) goes into Redis so **any** server can serve **any** request:
```
Client → DNS → Load Balancer → API Gateway → App servers (stateless)
                                                  │
                                   ┌──────────────┴──────────────┐
                                   ▼                             ▼
                             REDIS (fast, shared)      DATABASE (source of truth)
                             cache · sessions · locks  ← read on a cache MISS, written on updates
```

- App servers talk to Redis over the network (TCP, Transmission Control Protocol) through a client library with a connection pool.
- The DB stays the **source of truth**. Redis can lose recent writes on a failover (async replication), so critical data must also live in the DB.
- Growth path: single node → primary + replicas with Sentinel (auto-failover) → Cluster (sharding via 16,384 slots, sections 2–7). On AWS: ElastiCache.
- What to say in an interview: **what** you store, the **key** design (e.g. user:{id}), the TTL, what happens on a **miss**, and what happens if Redis is **down** (fall back to the DB, and rate-limit the fallback so the DB is not flattened).

### 8.2 Roles Redis plays in a design

| Role                  | Redis feature              | Typical use                                          |
|-----------------------|----------------------------|------------------------------------------------------|
| Cache                 | STRING / HASH + TTL        | Cache-aside in front of the DB (details: section 10) |
| Session store         | HASH / STRING + TTL        | Any stateless app server can read the login session  |
| Rate limiter          | STRING INCR+EXPIRE / ZSET  | Atomic counter per user / IP per window              |
| Leaderboard / ranking | SORTED SET                 | ZADD + ZREVRANGE gives top-N instantly               |
| Distributed lock      | STRING SET NX EX           | Only one server runs a job / refills a hot key       |
| Counters              | STRING INCR / HASH HINCRBY | Views, likes; flush to the DB in batches             |
| Queue / job buffer    | LIST or STREAM             | Workers pull jobs; STREAM adds acks + retries        |
| Real-time fan-out     | PUB/SUB                    | A chat message reaches every WebSocket server        |
| Unique / membership   | SET (HyperLogLog if huge)  | Unique visitors, "already seen" checks               |
| Nearby search         | GEO (on a sorted set)      | Nearest drivers / restaurants                        |

**Interview one-liner:** "Redis is the fast shared-state layer next to stateless servers (cache, sessions, counters, locks, rankings and light messaging), while the DB remains the durable source of truth."

### 8.3 Redis beyond the basic structures

- **Pub/Sub** (`PUBLISH` / `SUBSCRIBE`): fire-and-forget broadcast. **Not** stored: a subscriber that is offline misses the message. Use: chat fan-out across servers, cache-invalidation signals, "lock released" wake-ups.
- **Streams** (`XADD` / `XREADGROUP` / `XACK`): an append-only log kept in Redis, with consumer groups and acks, so messages persist and can be replayed or retried. A lighter Kafka for modest scale: job queues with retries, small event pipelines.
- **Bitmap** (`SETBIT` / `GETBIT` / `BITCOUNT`): one **bit** per user id inside a string. Use: daily active users (DAU), feature flags, "did user X do Y today?".
- **Geo** (`GEOADD` / `GEOSEARCH`): stores coordinates in a sorted set and finds items within a radius. Use: nearby drivers, stores.
- **Bloom filter** (`BF.ADD` / `BF.EXISTS`, the RedisBloom module / Redis Stack): answers "definitely **not** present" or "maybe present" in tiny memory. Use: stop cache penetration (reject keys that cannot exist).

See also: the Redis GEO deep dive (geohash, nearby search, sorted set as the index, sharding by city) in section 4 of `Designs/Uber/Uber-notes.txt`.

### 8.4 Distributed lock with Redis (important)

**Why:** a local mutex only protects threads inside **one** server. When many servers must agree that only **one** does something (run a cron job, refill a hot key, process an order once), the lock must live somewhere they all share: Redis, which is single-threaded, so each command is atomic.

Acquire and release:
```
ACQUIRE :  SET lock:order:42 <unique-token> NX EX 10
              NX = only if the key does not exist → exactly ONE caller gets OK, the rest fail.
              EX 10 = auto-expire after 10 seconds.
RELEASE :  delete the key ONLY IF the stored token is still yours — done as one atomic Lua script
           (a separate GET then DEL has a race window):
           if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) else return 0 end
```

Rules:
1. **Always set a TTL** → if the holder crashes, the lock frees itself (no permanent deadlock).
2. **Always use a unique token** (e.g. a UUID, Universally Unique Identifier, per request) → if your work outlives the TTL, you must not delete the **new** holder's lock. (The one-liner in 10.7 calls this token a "fencing token"; strictly, a fencing token is an ever-increasing number that the protected resource checks and uses to reject stale holders.)
3. **The TTL must be longer than the work**, or the holder must renew it while still working.

Risks, where it still breaks:
- **Failover:** the lock key is written to the primary; if the primary dies before the replica copies it, a new primary has no lock → **two** holders. Redlock (take the lock on a majority of N independent Redis nodes) narrows this but is still debated.
- **Pauses:** a holder can freeze (GC pause, slow network) past its TTL and then act on a lock it no longer owns.

When to use:
- **Use for efficiency locks:** avoid duplicate work: single-flight on a hot key (cache stampede), a job that must run on one server, de-duplicating a request.
- **Avoid for correctness locks:** money, inventory, anything where two holders = wrong data → use the DB's own transactions / optimistic locking (version column), or a fencing token checked by the resource.
- Worked example with numbers (1000 requests, 5 servers): see section 10.7, cache stampede.

### 8.5 When to use Redis, and when not

- **Use for:** low-latency shared state, counters, ephemeral data with TTL, rankings, rate limits, locks, light messaging.
- **Avoid for:** the only copy of critical data (can lose writes on failover) · data bigger than RAM · complex queries / joins / transactions across tables.

---

## 9. Key terms: throughput, stream, batch

**High throughput:** volume handled per unit time ("how many per second?", e.g. millions of events/sec).
- Different from latency (the time per **one** request).
- Kafka = high throughput (partitions spread the load across nodes).
- Retain / delete: N/A: it's a measure, not a storage model.

**Batch:** collect data, then process it all together **later** (a bounded set, delayed). E.g. "at midnight, total today's sales."
- Retain / delete: data sits until the scheduled job runs, and is processed in one go.

**Stream:** a continuous, **unbounded** flow of events processed in **real time** as they arrive. E.g. "update the live counter on every purchase"; clicks, GPS (Global Positioning System) pings, logs.
- Retain / delete: events are **retained** in an ordered, append-only log → multiple consumers read independently at their own pace + can **replay** history (not deleted on read).

**Queue (contrast):** one message → consumed by **one** consumer → **deleted** after the ack.
- Retain / delete: removed once successfully processed (no replay).

Retention summary:
```
Queue  → message DELETED after it's consumed/acked
Stream → events RETAINED (replayable) until a time/size limit, even after reading
Batch  → data held until the batch job processes it, then handled per the job
```

---

## 10. Caching (hit vs miss)

- **Cache hit:** the data was found in the cache and returned immediately.
- **Cache miss:** the data wasn't in the cache, so the system must fetch it from the original source (the database).

### 10.1 Caching strategies: how data gets written and read (important)

- **Read-through** = a strategy for **reads** only. It says nothing about writes.
- **Write-through** = a strategy for **writes** only. It says nothing about reads.
- They're two halves that solve two different problems, and you typically use them together.

**Cache-aside (lazy loading):** when the app reads, it checks the cache itself. On a miss, the app loads from the database, stores the result in the cache, and returns it. The app manages both the cache and the database directly.
- **Gives:** simple; only data that is actually requested gets cached; if the cache is down the app can still read straight from the DB; works with any cache.
- **Risk:** the first read of a key (or the first after expiry) is a miss and slower; data can be stale until the TTL expires or the key is invalidated; a hot key expiring can cause a stampede on the DB; every service has to repeat the load logic.
- **Use for:** read-heavy workloads where occasional stale data is acceptable (user profiles, product catalogs).

**Read-through:** when the app reads, it asks the cache. On a miss, the cache loads from the database, stores it, and returns it. The cache itself manages loading. Your application just asks the cache and always gets an answer: it never talks to the database directly.
- **Gives:** simpler app code (it only talks to the cache, which does the loading); the load logic lives in one place instead of in every service.
- **Risk:** the first read is still a miss; it needs a cache layer that supports a loader (plain Redis does not load from the DB by itself); the cache becomes a hard dependency for reads; data can be stale until the TTL expires or the key is invalidated; a hot key expiring can still cause a stampede.
- **Use for:** read-heavy workloads where many services read the same data and you want the loading logic in one place (e.g. DAX, DynamoDB Accelerator, in front of DynamoDB).

**Write-through:** when the app writes, it writes to the cache, and the cache synchronously writes to the database. Both stay in sync. The cache is always consistent with the database, so reads never get stale data.
- **Gives:** the cache and the DB are always in sync, so reads never return stale data; the value is already in the cache right after a write; it is durable because the DB write completes before the client gets the ack.
- **Risk:** slower writes (every write waits for the cache **and** the DB); caches data that may never be read; if one of the two writes fails you have to decide what to undo; every write also loads the DB.
- **Use for:** when you need strong read consistency and can tolerate slower writes (financial balances displayed to users).

**Write-behind (write-back):** writes go to the cache immediately and are flushed to the database asynchronously in batches. This makes writes extremely fast and can absorb huge write spikes. The serious risk: if the cache crashes before flushing, you lose data. It also adds complexity around ordering and failure recovery.
- **Gives:** very fast writes (only the cache latency); far fewer DB writes, because many updates to the same key collapse into one batched write; absorbs write spikes.
- **Risk:** data loss if the cache crashes before it flushes; the DB lags behind the cache, so anything reading the DB sees old data; the flusher adds ordering and retry complexity.
- **Use for:** write-heavy workloads where throughput matters more than durability (analytics counters, view counts, likes).

### 10.2 Eviction policies: what to remove when the cache is full

- **LRU (least recently used)** evicts the item that hasn't been accessed for the longest time. It assumes recently used data will be used again soon. This is the default choice for most general-purpose caches, because access patterns usually have temporal locality.
- **LFU (least frequently used)** evicts the item with the fewest total accesses. Better than LRU when some items are consistently popular over long periods, but it adapts poorly to changing trends (an item popular yesterday may resist eviction even if no longer accessed).
- **TTL (time to live)** isn't an eviction policy as such but a complementary mechanism: each entry expires after a set duration regardless of usage. This is the primary tool for bounding staleness.
- **FIFO (first in, first out)** evicts the **oldest** inserted item, regardless of how often it is used.
- **LIFO (last in, first out)** evicts the **newest** inserted item: rarely useful for caches.

### 10.3 How the cache is updated when the DB is written: industry patterns (important)

**Problem:** the cache and the DB are two separate stores. Cache-aside and read-through only **load** data on a miss: they never notice a DB write. So every system needs a way to make the cache catch up (CDC = change data capture, i.e. reading the DB's own change log).

**Basic rule:** update the DB **first**, then **delete** the cache key (do not overwrite it). Deleting first lets a concurrent reader re-cache the **old** value; overwriting can race with another write and leave a stale value. A TTL is always set as the safety net.

The approaches:
1. **The app deletes the key after the write.**
   - How: write the DB, then DEL the cache key. The next read misses and reloads fresh data.
   - Used by: most cache-aside systems.
   - Weakness: a crash between the DB commit and the DEL leaves a stale key until the TTL.
2. **DB change-log tailing.**
   - How: a daemon reads the DB commit log, extracts the keys that changed, and sends batched, retried deletes to the caches (also across regions).
   - Used by: Facebook memcache: a daemon (mcsqueal) reads the MySQL log and sends deletes.
   - Weakness: an extra component to run; a small lag between the commit and the invalidation.
3. **A CDC (change data capture) pipeline.**
   - How: DB log → CDC connector (e.g. Debezium) → Kafka → a consumer deletes or updates the Redis keys.
   - Used by: common at scale. LinkedIn built Databus to stream DB changes to caches and search indexes.
   - Weakness: more moving parts; the cache is eventually consistent (often under a second).
4. **A write-through cache layer.**
   - How: all writes go through the cache layer, which updates the cache and the DB together.
   - Used by: Facebook TAO (social graph); AWS DAX in front of DynamoDB.
   - Weakness: slower writes; every write must pass through that layer.
5. **Stream + function (AWS).**
   - How: DynamoDB Streams → Lambda → delete or update the ElastiCache key.
   - Used by: a common AWS pattern.
   - Weakness: function errors need retries and a DLQ.
6. **Replicated caches (zones / regions).**
   - How: the update or invalidation is sent to every cache copy in every zone or region.
   - Used by: Netflix EVCache (memcached copies across zones).
   - Weakness: it must reach **every** copy; ordering across regions is hard.

Practices common to all of them:
- Always set a TTL as a backstop: an invalidation can be lost; the TTL bounds the damage.
- Make invalidation retryable and idempotent (deleting a key twice is harmless); send failures to a retry queue or DLQ.
- Accept eventual consistency; use leases or versioned keys (product:42:v7) when stale reads are not acceptable.
- Do not cache data that must always be exact (balances, inventory): read it from the DB.

**Interview one-liner:** "On a write I update the database and then delete the cache key, with a TTL as a safety net. At scale I add a durable invalidation stream (CDC from the DB log through Kafka, or a daemon reading the commit log like Facebook's), so a failed delete cannot leave stale data forever."

### 10.4 Cache invalidation: "the hard problem"

Sections 10.5–10.7 cover the three classic ways a cache fails its database: penetration, avalanche and stampede.

### 10.5 Cache penetration

Requests for data that doesn't exist anywhere: every request misses the cache **and** finds nothing in the database, so the cache never helps.
- **Solution:** cache the "not found" result as a null value with a short TTL, or use a Bloom filter to quickly reject keys that definitely don't exist.

### 10.6 Cache avalanche

A large number of cached entries expire at the same time (or the cache cluster goes down), causing a sudden flood of requests to hit the database all at once, potentially crashing it.
- **Solution:** add randomized jitter to TTLs so entries expire at staggered times, and use a highly available cache cluster.

### 10.7 Cache stampede (thundering herd) (important)

**Problem:** a very popular key expires → thousands of concurrent requests all **miss** at once → all rush to the DB for the **same** value. Example: 5 servers × 200 threads = 1000 requests | DB pool = 100 connections (20 per server) | query = 50 ms.
- The DB runs queries in parallel only up to its connection pool (100); the rest queue.
- The pool saturates → even unrelated requests are blocked → latency ms → seconds → timeouts → clients retry (a retry storm) → the DB is effectively dead. That is the "crash" (not a shutdown).
- 999 of the 1000 queries were wasted: they all compute the identical value.
- **Key insight:** threads = how many requests a server can **hold** (200 per server); DB connections = how many queries can **run** (100 total, the real bottleneck). A server accepts 200 but only 20 reach the DB → 180 pile up.

**Solution, a single-flight lock (request coalescing):** out of N requests that miss the same key, only **one** queries the DB and refills the cache; the rest wait and read the cache.
```
SET lock:<key> <token> NX EX 10        (NX = only one winner; Redis is single-threaded, so this is atomic)
```

- **Local lock** (a mutex in one process) → 1 query **per server** → 1000 collapses to 5.
- **Distributed lock** (shared Redis) → 1 query **total** → 1000 collapses to 1.
- Also: proactively refresh hot keys before they expire, and **stale-while-revalidate** (serve the old value instantly while one request refreshes it in the background).

Risks, the lock pitfalls (where SDE2 is tested; the full rules + the Lua release script are in 8.4):
- **Deadlock** → the lock **must** have a TTL, else a crashed winner blocks everyone forever.
- **Premature expiry** → a query slower than the lock TTL = two winners → release only with your own unique token (atomic Lua).
- It is best-effort **efficiency**, not correctness: money / strict exclusion → the DB's own transactions (8.4).

How the 999 losers get the value:
- **Poll-and-retry:** sleep → recheck the cache (simple, most common; tune the sleep: too short wastes calls, too long adds latency).
- **Pub/Sub:** the winner publishes "done" and all losers wake at once (lower latency, more complex).
- **Async server:** losers **yield** the thread while waiting (cheap) | **thread-per-request:** losers **hold** a thread (risky → thread-pool exhaustion).

The result:

|                          | No protection       | With locking          |
|--------------------------|---------------------|-----------------------|
| Queries hitting the DB   | ~1000               | 1                     |
| Peak DB connections used | 100/100 (saturated) | 1/100                 |
| Unrelated requests       | Blocked / rejected  | Unaffected            |
| Latency for the 1000     | Seconds → timeouts  | ~50 ms (then instant) |
| Outcome                  | Cascading crash     | Smooth                |

**Interview one-liner:** "The DB runs queries concurrently up to its pool limit, then queues the rest. A stampede spikes 0→N instantly, exhausts the pool, and triggers a retry storm that cascades. I coalesce with a distributed lock so 1 query hits the DB while the others read the value it caches; a TTL prevents deadlock, and a fencing token prevents wrong-lock deletion."
