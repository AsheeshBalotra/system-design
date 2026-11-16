# Database Notes (System Design interviews)

**Abbreviations**
- **2PC:** two-phase commit
- **ACID:** atomicity, consistency, isolation, durability
- **AZ:** Availability Zone (an isolated datacenter inside one AWS region)
- **CDC:** change data capture
- **CDN:** content delivery network
- **CQRS:** command query responsibility segregation
- **GCS:** Google Cloud Storage
- **HA:** high availability
- **IAM:** Identity and Access Management (AWS permissions)
- **ISR:** in-sync replicas (Kafka)
- **JWT:** JSON Web Token
- **LSN:** log sequence number (a position in the WAL)
- **MVCC:** multi-version concurrency control
- **NPCI:** National Payments Corporation of India
- **NVMe:** Non-Volatile Memory Express
- **PITR:** point-in-time recovery
- **PK / SK:** primary key / sort key (in DynamoDB, PK = partition key)
- **UUID:** Universally Unique Identifier
- **WAL:** write-ahead log

Related: `Cassandra.md` (NoSQL key design), `ElasticSearch.md` (search and CQRS), `Redis_Cache.md` (caching).

## Contents

Foundations:

1. ACID properties: isolation levels, transaction lifecycle
2. WAL (write-ahead log) and fsync
3. Indexes: B+ tree, clustered vs non-clustered, composite and leftmost prefix (important)
4. Primary key and foreign key
   - 4.1 Primary key in SQL vs NoSQL, and how writes are done (important). Also in section 3.1 of `Cassandra.md`.

Choosing the right database:

5. SQL vs NoSQL (full guide: section 15 of `Cassandra.md`)
6. DynamoDB (deep dive: sections 2–16 of `Cassandra.md`)
7. Blob storage: S3 / GCS (important)
   - 7.1 What blob storage is
   - 7.2 S3 vs database vs block storage
   - 7.3 The DB holds the pointer, S3 holds the bytes
   - 7.4 Upload flow
   - 7.5 Presigned URLs
   - 7.6 Multipart upload (important)
   - 7.7 ETags
   - 7.8 Download flow
   - 7.9 Interview one-liner

Scaling:

8. Replication: models, sync vs async (important)
   - 8.1 Strong consistency vs fault tolerance: the quorum idea
   - 8.2 Replication lag: 3 consistency problems
   - 8.3 Replication vs backup
9. Sharding (important)
   - 9.1 Basics
   - 9.2 Consistent hashing (important)
   - 9.3 Logical shards (important)
   - 9.4 Distributed ID generation (important)
   - 9.5 Cons and fixes
10. Replication + sharding combined

Distributed systems:

11. Two-phase commit (2PC)
12. CDC (change data capture) (important)
13. Search at scale (Elasticsearch + CQRS): see `ElasticSearch.md`
14. Trace a request (ties sections 2, 8, 12, 13 together)

Applied:

15. Large file upload (Dropbox / Drive style)
16. Geohash in a B-tree (deep dive: `Designs/Uber/Uber-notes.txt`)
    - 16.1 How a geohash is calculated
    - 16.2 How B-trees store and search geohashes

SQL querying:

17. SQL query execution order (write vs run order)
18. NOT IN clause (and the NULL trap)
19. Aggregate methods (SQL)
    - 19.1 SUM()

## Cheat sheet

Scaling thresholds (sections 8–10):

| Signal                            | Do                             |
|-----------------------------------|--------------------------------|
| Reads > ~10k/sec (past the cache) | Add replicas                   |
| Writes > ~5k/sec                  | Shard                          |
| Data > ~2 TB                      | Shard                          |
| HA / durability needed            | Replicate (regardless of load) |

- Why (section 2, WAL + fsync): every `COMMIT` = 1 fsync (~0.1–0.5 ms on SSD), so one SSD-backed leader tops out around ~5k–10k writes/sec. "Writes > ~5k/sec → shard" = you've hit what one WAL / fsync can serialize.
- Reads have no fsync, so they scale with cache + replicas instead of sharding → a higher threshold.

Throughput (one node):
- SQL writes → see the HDD / SSD / NVMe table in section 2 (limited by fsync).
- SQL reads → HDD ~100–500/sec, SSD ~10k–50k/sec.
- Redis → ~100k–500k reads/sec.

Which database (section 5):
- Relational + ACID + joins → PostgreSQL.
- Flexible docs, changing schema → MongoDB.
- Key lookup, huge scale, managed → DynamoDB (sections 15–16 of `Cassandra.md`).
- Large files → S3 + a DB for metadata (section 7).

Distributed transactions:
- Strong consistency, short transactions → 2PC (section 11).
- High availability, long transactions → Saga.

Sync data between systems:
- Real-time, low overhead → CDC (Debezium + Kafka) (section 12).

---

## 1. ACID properties

| Property    | Meaning               | Achieved by             |
|-------------|-----------------------|-------------------------|
| Atomicity   | All or nothing        | WAL + rollback          |
| Consistency | Valid state → valid   | Constraints + app logic |
| Isolation   | No interference       | Locks + MVCC            |
| Durability  | Committed = permanent | WAL + fsync             |

- **Atomicity:** the WAL stores old + new values → a crash before `COMMIT` = undo, after = redo.
- **Consistency:** `CHECK` constraints, foreign keys, `UNIQUE`; the app validates business rules.
- **Isolation:** locks (`SELECT FOR UPDATE`) + MVCC (multi-version concurrency control: multiple row versions).
- **Durability:** WAL + fsync → block until it is on disk → then return "COMMIT OK".

Isolation levels (weakest → strongest; each prevents more anomalies, and costs more):

| Level            | Dirty read | Non-repeatable read | Phantom read | Speed   |
|------------------|------------|---------------------|--------------|---------|
| Read Uncommitted | Possible   | Possible            | Possible     | Fastest |
| Read Committed   | Prevented  | Possible            | Possible     | Fast    |
| Repeatable Read  | Prevented  | Prevented           | Possible     | Medium  |
| Serializable     | Prevented  | Prevented           | Prevented    | Slowest |

- **Defaults:** Read Committed (Postgres), Repeatable Read (MySQL InnoDB).
- **Anchor:** "Bank transfer (read balance, deduct, write)?" → Serializable, or Repeatable Read + row locks. It must prevent phantom / non-repeatable reads, or two transfers could both read the same stale balance.
- "Just displaying a dashboard?" → Read Committed is fine (cheaper).

Transaction lifecycle:
```
BEGIN → execute (memory + WAL) → COMMIT (fsync WAL) → return OK → async write data
On crash: replay WAL → REDO committed, UNDO uncommitted.
```

---

## 2. WAL (write-ahead log) and fsync

**What:** write **all** changes to a sequential log **first**, fsync to disk, **then** return `COMMIT`.

**Why:** no committed transaction is lost, even on a crash.

How the WAL works:
```
      APPLICATION
           │
           │ UPDATE users SET balance = 500 WHERE id = 1
           ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │                        DATABASE                                  │
  │                                                                  │
  │   1. Write change ───────▶ ┌─────────────┐                       │
  │      to WAL                │   WAL LOG   │  (append-only,        │
  │      (sequential)          │   LSN:1001  │   sequential)         │
  │                            └─────────────┘                       │
  │   2. fsync(WAL) ← BLOCK until physically on disk (DURABLE!)      │
  │                                                                  │
  │   3. Return "COMMIT OK" ──────────────────────────────────────▶  │
  │                                                                  │
  │   4. Later (async): ───────▶ ┌─────────────┐                     │
  │      apply to                │ DATA FILES  │  (random I/O)       │
  │      actual tables           └─────────────┘                     │
  └──────────────────────────────────────────────────────────────────┘
```

- **Key:** `COMMIT` returns after the WAL fsync (step 2), not after the data files are updated (step 4).
- **Why sequential is fast:** the WAL is append-only → ~100-200 MB/s; data files are random pages → ~1-10 MB/s.

**fsync:** a system call that blocks until data is physically on disk.
- Without fsync: data sits in the OS buffer (RAM) → crash = lost.
- With fsync: data is on disk → crash = safe.

SQL write throughput (limited by fsync):
```
HDD:  ~5-10ms fsync  → ~100-200 writes/sec
SSD:  ~0.1-0.5ms     → ~1k-10k writes/sec
NVMe: ~0.02-0.1ms    → ~5k-20k writes/sec
```

The WAL powers crash recovery, replication, PITR (point-in-time recovery) and CDC.

---

## 3. Indexes (important)

**What:** a separate B+ tree storing the indexed column values, sorted, + pointers to rows.

**Why:** turns an O(n) full scan into an O(log n) lookup.

A B+ tree is not a binary tree:

| Property          | Binary tree | B+ tree     |
|-------------------|-------------|-------------|
| Children per node | 2           | 100-500+    |
| Height (1M rows)  | ~20 levels  | ~3-4 levels |
| Disk reads/lookup | ~20         | ~3-4        |

B+ tree structure:
```
                         ┌─────────────────────┐
                         │  [50, 100, 150]     │  ← Internal node (keys only)
                         └──────────┬──────────┘
              ┌──────────────┬──────┴───────┬──────────────┐
              ▼              ▼              ▼              ▼
     ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐
     │ 10,20,30,40│→ │ 55,60,70,80│→ │105,110,120 │→ │155,160,170 │
     │  (leaf)    │  │  (leaf)    │  │  (leaf)    │  │  (leaf)    │
     └────────────┘  └────────────┘  └────────────┘  └────────────┘
           ↓              ↓              ↓              ↓
        row ptrs       row ptrs       row ptrs       row ptrs
```

- Internal nodes: keys only (navigation).
- Leaf nodes: keys + pointers to rows.
- Leaves are linked → fast range scans (`WHERE age BETWEEN 20 AND 40`).

**Clustered vs non-clustered:**
- **Clustered:** rows are stored in the B+ tree leaves (1 per table, usually the primary key).
- **Non-clustered:** a separate structure, key + pointer (a table can have many).

**Trade-off:** reads get faster, O(n) → O(log n); writes get slower, O(1) → O(log n).

Index syntax:
```sql
CREATE INDEX idx_email ON users(email);                    -- single column
CREATE INDEX idx_user_date ON orders(user_id, created_at); -- composite
CREATE UNIQUE INDEX idx_email ON users(email);             -- enforces uniqueness
DROP INDEX idx_email;

-- Check if the index is used:
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'ash@mail.com';
-- → look for "Index Scan" (good) vs "Seq Scan" (full table scan)
```

Composite index + leftmost prefix: `INDEX(user_id, created_at)` works for:
```
Yes: WHERE user_id = 1
Yes: WHERE user_id = 1 AND created_at > '2024-01-01'
No:  WHERE created_at > '2024-01-01'   (can't skip user_id)
```

- **When to index:** `WHERE`, `JOIN` and `ORDER BY` columns, foreign keys.
- **Avoid for:** write-heavy tables, low-cardinality columns, rarely queried columns.

---

## 4. Primary key and foreign key

**Primary key:** uniquely identifies each row. No duplicates, no nulls.

**Foreign key:** a column pointing to another table's primary key → creates a relationship. Example: `users.user_id` (primary key) ←── `orders.user_id` (foreign key).

Referential integrity:
- `INSERT` an order with user_id=99 → rejected if there is no user 99.
- `DELETE` a user → blocked if orders reference them (or `CASCADE` / `SET NULL`).

NoSQL: no foreign keys, no joins → denormalize instead.

### 4.1 Primary key in SQL vs primary key in NoSQL, and how writes are done (important)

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

**Rule:** many records share one **owner** (chat, driver, user) → put the owner in the **partition** key, and something **different** per record in the **clustering** key. Nothing different in the key → records collapse into **one** row.

---

## 5. SQL vs NoSQL

| Question         | PostgreSQL     | MongoDB          | DynamoDB        |
|------------------|----------------|------------------|-----------------|
| Data shape       | Related tables | Nested documents | Key → value     |
| Joins            | Strong         | Denormalize      | None            |
| ACID             | Core strength  | Limited          | Limited         |
| Flexible queries | Any query      | Any field        | Known keys only |
| Scales writes    | Hard           | Yes              | Effortless      |

**Decision:** relational + ACID → Postgres; flexible docs → MongoDB; key lookup at scale → DynamoDB.

See also: the full "how to choose" checklist and SQL vs NoSQL table in section 15 of `Cassandra.md`.

---

## 6. DynamoDB

**What:** AWS's managed, serverless NoSQL database, with single-digit-ms latency at any scale.

- **Primary key:** partition key (PK) + an optional sort key (SK).
- **Capacity:** RCU (read capacity unit, a 4 KB read), WCU (write capacity unit, a 1 KB write). On-Demand or Provisioned.
- **Indexes:** GSI (global secondary index: a different PK + SK), LSI (local secondary index: the same PK, a different SK).
- **Query vs Scan:** a Query by PK = fast. A Scan reads the entire table: avoid it.
- **Risk:** a hot partition (one PK gets all the traffic) → use a high-cardinality PK.

See also: the deep dive (partition / sort key design, hot partitions, GSI vs LSI, consistency, Cassandra vs DynamoDB) in sections 2–16 of `Cassandra.md`.

---

## 7. Blob storage: S3 (AWS), Google Cloud Storage (important)

### 7.1 What blob / object storage is

**BLOB:** Binary Large Object. Blob / object storage stores big, unstructured files (S3, Google Cloud Storage, Azure Blob).

- Data is stored as **objects** in **buckets**: key ("photos/42.jpg") → bytes + metadata.
- **Flat namespace**, no real folders:
  - "photos/2026/beach.jpg" is **one** key; the slashes are ordinary characters, and the console only groups keys by prefix to show "folders".
  - So a folder can't be created, renamed or deleted in one step: you copy or delete every object with that prefix.
- Objects are **immutable**: to change a file, upload a whole new object.
- Very durable ("11 nines": copies across machines and zones), strong read-after-write consistency, cheap per GB.

### 7.2 S3 vs database vs block storage

|          | S3 / blob storage                         | Database                             | Block storage                                    |
|----------|-------------------------------------------|--------------------------------------|--------------------------------------------------|
| Good for | Large files: images, video, backups, logs | Small structured records and queries | A disk attached to **one** server (e.g. AWS EBS) |
| Access   | By key over HTTP (PUT / GET / DELETE)     | SQL / key lookups                    | Mounted file system                              |
| Queries  | None (key lookup or list by prefix)       | Rich (filters, joins, indexes)       | None                                             |
| Scale    | Practically unlimited                     | Limited by sharding effort           | Limited to one volume                            |

- EBS = Elastic Block Store, AWS's block storage.

### 7.3 Pattern in practice: the DB holds a pointer, S3 holds the bytes

Example, one uploaded photo:
```
DB row  { id:42, owner:"asha", size:8MB, content_type:"image/jpeg", s3_key:"photos/42.jpg" }
S3      photos/42.jpg → [8 MB of bytes]
```

**Why not keep the file in the DB:** it bloats the DB and its backups, burns expensive IOPS (disk input/output operations per second) and connections streaming bytes, and a DB can't serve files over HTTP / a CDN.

### 7.4 File upload flow

1. The client asks your API for permission to upload.
2. The API returns a **presigned URL** (7.5).
3. The client uploads straight to S3: the bytes never pass through your app servers, so they are not a **bandwidth bottleneck**.
4. S3 emits an **event** (SQS / SNS / Lambda) → a worker saves the metadata row to the DB, makes thumbnails, transcodes video, etc.

### 7.5 Presigned URLs

**What:** a normal S3 URL with a **signature + expiry** in its query string. Whoever holds it can do **one** operation (e.g. PUT or GET this key) until it expires, with no AWS credentials needed.

How it is generated (on **your** backend, not by S3):
1. The backend runs with an IAM role allowed to do the operation (e.g. `s3:PutObject` on this bucket).
2. It calls the AWS SDK (the call is below).
3. The SDK signs **locally** (AWS Signature V4 = HMAC-SHA256 over method + bucket/key + expiry + signed headers, with the role's secret key) → no call to S3, so it is fast and free.
4. The result is a URL like the one below.
5. The backend returns this URL to the client in its HTTP response; the client PUTs the file to it.

Steps 2 and 4, the SDK call and the URL it returns:
```
url = s3.generate_presigned_url("put_object", Params={"Bucket": "my-bucket", "Key": "photos/9f1c.jpg", "ContentType": "image/jpeg"}, ExpiresIn=900)

https://my-bucket.s3.amazonaws.com/photos/9f1c.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=…&X-Amz-Date=…&X-Amz-Expires=900&X-Amz-SignedHeaders=host&X-Amz-Signature=<signature>
```

Security rules:
- It is a **bearer token**: anyone holding it can use it until it expires → keep the expiry **short** (minutes), and use HTTPS. Max lifetime 7 days; a URL signed with temporary role credentials dies when they expire.
- **You** choose the object key (never a client-supplied path), so users can't overwrite each other's files.
- Least-privilege signing role (this bucket / prefix). Size or type limits → a presigned POST with conditions (e.g. `content-length-range`).

### 7.6 S3 multipart upload (important)

**Why:** without it, a big file is one long PUT request. If the connection drops at 90%, you start over, and a single PUT can't exceed 5 GB anyway. Multipart upload turns one big upload into many small, independent ones that S3 assembles at the end.

The three IDs:

| ID         | Created by, when                         | How many                |
|------------|------------------------------------------|-------------------------|
| UploadId   | S3, at CreateMultipartUpload (the start) | **One** per file upload |
| PartNumber | You (the client), for each chunk         | One per chunk           |
| ETag       | S3, after each UploadPart succeeds       | One per chunk           |

- **UploadId:** the ID of the whole upload. Every part is sent with it; it is used again to resume, abort or complete.
- **PartNumber:** the position of a chunk in the file (1, 2, 3…). S3 joins the parts in this order: they may arrive out of order.
- **ETag:** a fingerprint of the part S3 stored = proof of what it received. Sent back at Complete; a mismatch = corruption → rejected.

Steps:
1. `CreateMultipartUpload` → UploadId.
2. `UploadPart` (×N, in parallel, any order) → an ETag for each part.
3. `CompleteMultipartUpload` with the {partNumber, ETag} list in ascending order → S3 stitches the parts.
   - The object is **invisible** until this step (readers never see a half file).
   - After that the parts no longer exist: S3 holds one object.

Rules and limits:
- Use it above ~100 MB; it is required above 5 GB.
- Each part is 5 MB – 5 GB (the last may be smaller), max 10,000 parts → an object can reach 5 TB.
- Pick a part size ≥ file size ÷ 10,000 (e.g. 50 GB at 8 MB = 6,400 parts).
- A failed part is retried alone.

With presigned URLs (the client uploads directly to S3):
1. The API calls `CreateMultipartUpload` → UploadId.
2. It presigns one `UploadPart` URL per part (partNumber + UploadId) and returns the list.
3. The client PUTs each part and keeps the ETag from each response header (the {partNumber, ETag} pairs, e.g. stored in the DB).
4. The client tells the API, which calls `CompleteMultipartUpload`.

**How the client calculates the parts (important).** A worked example: a 50 MB file, 8 MB parts.

Step 1, choose a part size and count the parts:
```
part_size   = 8 MB                         (chosen by the client, or returned by your API)
total_parts = ceil(file_size ÷ part_size)  → ceil(50 ÷ 8) = 7 parts
```

Step 2, each part number maps to a fixed byte range:
```
part N = bytes [ (N-1) × part_size ,  min(N × part_size, file_size) )
  part 1 → bytes  0 MB –  8 MB
  part 2 → bytes  8 MB – 16 MB
  ...
  part 7 → bytes 48 MB – 50 MB      (the last part is smaller, which is allowed)
```

- The client reads only that slice of the file (in a browser: `file.slice(start, end)`) and uploads it as part N.

Step 3, on resume, compute what's missing:
```
all parts       = {1, 2, 3, 4, 5, 6, 7}
S3 already has  = {1, 2, 4}        ← from ListParts(UploadId), via your API
missing         = {3, 5, 6, 7}     ← upload only these
```

- For each missing number, the client recalculates that part's byte range, reads that slice of the **same** file and uploads it with the **same** UploadId.
- The client does not need to remember the chunks themselves: the file + the part size + the part number are enough to rebuild any chunk.

### 7.7 ETags: S3's per-part receipt

- **What:** a hash (MD5) of the part's bytes: proof of what S3 received.
- Not always an MD5 (e.g. with AWS KMS, Key Management Service, encryption). For strict integrity, send a per-part checksum (Content-MD5 / CRC32 / SHA-256) → S3 rejects a corrupted part on arrival.
- **Multipart quirk:** the final ETag = a hash of the part hashes + a "-N" suffix (N = part count), e.g. "9f8e7d...-5000" → you can spot a multipart object by the "-N".

### 7.8 Download flow

Put a CDN in front so popular files are served from the edge; private files use a presigned GET URL (or signed cookies).

### 7.9 Interview one-liner

"Files go to S3, and the DB keeps only the key and metadata. Clients upload directly with presigned URLs, using multipart upload for large files; S3 replicates for durability and a CDN serves downloads."

---

## 8. Replication (important)

Replication vs sharding (section 9), in one line each:
- **Replication** = the **same** data copied to many nodes → HA + read scaling.
- **Sharding** = **different** data split across nodes → write scaling + storage.

**What:** full copies of the same data on multiple nodes.

**Why:** (1) high availability, (2) read scaling, (3) lower latency (geo).

**Key:** replication scales reads, not writes.

Three models:

|             | Single-leader   | Multi-leader  | Leaderless        |
|-------------|-----------------|---------------|-------------------|
| Who writes  | 1 node          | Several       | Any (quorum)      |
| Conflicts   | None            | Yes → resolve | Yes → resolve     |
| Consistency | Strong          | Eventual      | Tunable (W+R>N)   |
| Examples    | Postgres, MySQL | Cosmos DB     | Cassandra, Dynamo |

Sync vs async:
- **Sync:** wait for the follower → no data loss, slow.
- **Async:** confirm immediately → fast, may lose data on a crash.
- **Semi-sync:** wait for one follower → fast + safe (recommended).

### 8.1 Strong consistency vs fault tolerance: the quorum idea

**Strong consistency:** every write the client was told "success" for is already on the copies that any later read or failover will use. Nothing acknowledged can be lost or read stale.

**The strictest way (avoid):** wait for **all** replicas to acknowledge every write.
- No replica can ever be behind → the strongest guarantee.
- **Risk:** **one** dead or slow replica blocks **every** write → you lose fault tolerance; more replicas = more ways to block.

**The fix:** wait for **enough** replicas, not all of them (a **quorum** / minimum in-sync copies). Terms to use in any interview:
- **N** = replication factor (copies); **W** = copies that must acknowledge a write; **R** = copies a read consults.
- **Majority quorum** = ⌊N/2⌋ + 1 (2 of 3). **W + R > N** → every read overlaps the latest write → strong.
- Example: N = 3, W = 2 → one node can be down and writes still succeed; every acknowledged write is on 2 machines.

If the quorum itself is lost (too many nodes down):
- Block / fail the write (a "CP" choice) → safe. For payments: return 503, and the client retries with its idempotency key.
- **Risk:** falling back to async keeps the system up, but acknowledged writes can be lost on the next crash.

Each technology has its own name for W (and R):

| Technology   | The setting                                      | In generic terms                          |
|--------------|--------------------------------------------------|-------------------------------------------|
| Kafka        | acks = 0 / 1 / all + min.insync.replicas         | W = 0, 1, or all in-sync copies           |
| Cassandra    | Consistency level: ONE / QUORUM / ALL            | Sets W and R per query; QUORUM = majority |
| PostgreSQL   | synchronous_commit + synchronous_standby_names   | ANY k (a,b) = quorum of k standbys        |
| MySQL        | Semi-sync wait count; Group Replication          | Semi-sync W, or a majority commit         |
| MongoDB      | Write concern w: 1 / n / "majority", j (journal) | W; "majority" is the strong choice        |
| Aurora       | Built in                                         | W = 4 of 6 copies, R = 3 of 6             |
| Raft / Paxos | Built in (etcd, CockroachDB, Spanner)            | Commit needs a majority of nodes          |
| Redis        | WAIT numreplicas timeout                         | Optional W (async by default)             |

- **Kafka nuance:** its quorum is the ISR (in-sync replicas), a set that shrinks and grows, not a fixed majority. `acks=all` waits for the current ISR, `min.insync.replicas` sets its minimum size, and leaders are elected from the ISR.
- On a primary failure, promote the replica with the highest log position (LSN, log sequence number) → it has every acknowledged write.

See also: section 6 of `Cassandra.md` (consistency levels), section 6 of `Kafka.md` (acks, min.insync.replicas).

**Interview one-liner:** "Waiting for all replicas is strongly consistent, but one failure blocks writes. Waiting for a quorum (W + R > N) keeps it strong and tolerates minority failures; if the quorum is lost, fail the write rather than risk losing it."

### 8.2 Replication lag: 3 consistency problems

Root cause: async replicas trail the leader → they serve stale data.

1. **Read-your-own-writes.**
   - Problem: update a profile photo → the reload hits a lagging replica → it shows the old photo.
   - Fix: route the user's reads to the leader briefly after their write.
2. **Monotonic reads.**
   - Problem: read from replica A (sees a comment) → a refresh hits replica B (the comment is gone).
   - Fix: pin the user to the same replica (hash user_id → replica).
3. **Consistent prefix reads.**
   - Problem: a sharded system → a question and its answer sit on different shards, replicating at different speeds → a reader sees the answer before the question.
   - Fix: keep causally related writes on the same partition.

### 8.3 Replication vs backup: a critical distinction

|                  | Replication                                       | Backup (PITR)                                             |
|------------------|---------------------------------------------------|-----------------------------------------------------------|
| Protects against | Hardware failure (disk dies, node crashes)        | Logical errors (bad DELETE, corruption, bugs)             |
| Failure mode     | A bad DELETE replicates to all replicas instantly | Snapshots + WAL let you go back to before the bad command |

You need both. Replication alone won't save you from `DELETE FROM users;`.

---

## 9. Sharding (important)

Each subsection follows **What → Why → How → When**.

### 9.1 Sharding basics

**What:** split one dataset across several database nodes. Each node (a shard) holds **different** rows. The shard key (e.g. `userId`) decides which shard a row lives on.

**Why:** one machine runs out of:
- write capacity: every write goes to the one leader (~5K–10K writes/s, section 2). Replicas copy all writes → no help.
- storage: the data outgrows one machine (a few TB is comfortable).

**How:** every query is routed by its shard key; then each shard is replicated (section 10).

| Strategy    | How                      | Good at             | Risk                                                                     |
|-------------|--------------------------|---------------------|--------------------------------------------------------------------------|
| Hash-based  | shard = hash(key) % N    | Even spread of keys | No range scans; changing N reshuffles almost every key (fixes: 9.2, 9.3) |
| Range-based | Key ranges (A–F, G–M, …) | Range queries       | Hot shard: e.g. all new rows land in the latest range                    |

**When:**
- Only when writes or storage outgrow one leader. Read load alone → replicas + cache first (section 8).
- Shard key = the **main** access pattern: most queries must include it, or they hit every shard (9.5).
- Shard only the big tables. Small ones (e.g. Users, ~250 GB) stay on one primary + replicas.
- Alternatives first: a bigger machine, archiving old data, or a store that shards for you (DynamoDB, Cassandra).

### 9.2 Consistent hashing (important)

**What:** keys **and** nodes are hashed onto the same ring. A key belongs to the next node clockwise.

**Why:** with hash(key) % N, changing N from 4 → 5 changes almost every key's result → a near-total reshuffle. Consistent hashing moves only ~1/N of the keys when a node joins or leaves.

**How:** hash(key) → a position on a ring (0 to 2^32-1):
```
                    Node A (hash=10)
                   ╱              ╲
        key3────▶ ╱                ╲
       (hash=95)  │                  │  Node B (hash=30)
                  │      RING        │ ◀──── key1 (hash=25)
       Node D     │                  │
       (hash=70)   ╲                ╱ ◀──── key2 (hash=40)
                    ╲              ╱
                    Node C (hash=50)
```

- key1(25) → Node B(30) · key2(40) → Node C(50) · key3(95) → Node A(10, wraps around).
- Add Node E (hash=45): only keys in (45, 50] move from C to E. A, B, D and their keys are untouched.
- **Virtual nodes (vnodes):** each physical node owns many small ring segments → even load, and no node gets a huge arc.

**When:**
- Nodes join and leave often, and placement should be automatic: Cassandra, Riak, distributed caches.
- **Risk:** a key's node changes when the nodes change → never embed the node in an ID. Need a stable number → 9.3.

### 9.3 Logical shards (fixed hash slots) (important)

**What:** hash keys into a **fixed** number of logical shards (e.g. 8192), then map logical shards to physical nodes:
```
shard = hash(key) % 8192      ← FIXED forever (the modulo is a constant, not the node count)
node  = mapping[shard]        ← a small table; the ONLY part that changes
```

**Why:**
- hash % node_count reshuffles everything when nodes change. Here a key's shard never changes.
- The shard number is **stable** → it can be written inside IDs (9.4).
- You control placement: move one hot shard to its own node on purpose.

**How:** for example, start with 4 nodes, then add a fifth:
```
Start: 4 nodes × 2048 logical shards
  node 1 → 0–2047 · node 2 → 2048–4095 · node 3 → 4096–6143 · node 4 → 6144–8191
User 42 → hash % 8192 = 5000 → mapping → node 3. Its txId carries 5000.
Add node 5, move shards 5000–5500 off node 3:
  1. copy those shards' rows to node 5
  2. catch up the writes that arrived during the copy
  3. switch the mapping: 5000–5500 → node 5 (services reload their cached mapping)
```

Consistent hashing vs logical shards:

|                                  | Consistent hashing (9.2)                    | Logical shards (9.3)               |
|----------------------------------|---------------------------------------------|------------------------------------|
| Key → node                       | Keys + nodes on a ring; next node clockwise | hash % fixed count → mapping table |
| Adding a node                    | Moves the keys in its arc (~1/N)            | Moves the shards you pick (~1/N)   |
| Stable number to embed in an ID? | No: a key's owner changes                   | Yes: a key's shard never changes   |
| Who decides moves                | The ring (automatic)                        | You (move a hot shard on purpose)  |

**When:**
- You need a stable shard number inside IDs, or manual control over placement.
- Pick a count **much** larger than the most nodes you'll ever have (8192, 16384). Changing it later = rewriting all data and IDs.
- Keep the mapping in a consistent store (ZooKeeper / etcd) and cache it in every service.
- Same pattern: Redis Cluster (CRC16(key) % 16384 hash slots, section 3 of `Redis_Cache.md`), Kafka (fixed partitions per topic), Elasticsearch (fixed primary shards), Vitess, Couchbase (1024 vBuckets).

### 9.4 Distributed ID generation (important)

**What:** many servers create unique IDs at the same time, without asking one central counter. The standard answer: **Snowflake** = one 64-bit number built from time + machine + counter.

**Why:** every new row (a payment, a tweet) needs an ID that no other row will **ever** have. The problems:
- **Problem 1, one counter = one bottleneck.** The simple way is auto-increment: one database hands out 1, 2, 3 … So **every** server must ask that database for the next number → everyone waits in one queue, and if that database dies, nobody can create rows.
- **Problem 2, many counters = duplicates.** After sharding, each shard counts on its own: shard A makes 1, 2, 3 and shard B also makes 1, 2, 3 → two different payments both get ID 1.
- **Problem 3, a random ID doesn't say where the row lives.** A random UUID (Universally Unique Identifier) avoids duplicates, but "7d3f9a2e-…" says nothing about its shard → a callback holding only that ID must ask every shard "is this yours?".
- **Problem 4, random IDs make inserts slower.** An index keeps IDs sorted (section 3). A random ID lands somewhere in the middle every time → the database keeps splitting and rearranging index pages. An ID that grows with time is always added at the end → cheap.

**Goal:** an ID that each server creates **alone** (no waiting), that never repeats, grows with time, and ideally says which shard it belongs to.

**How:** Snowflake (Twitter), 64 bits = 1 + 41 + 10 + 12:

| Bits | Field   | Meaning                                                 |
|------|---------|---------------------------------------------------------|
| 1    | Unused  | Always 0 (keeps the ID positive)                        |
| 41   | Time    | ms since your launch day; 2^41 ms ≈ 69 years            |
| 10   | Machine | 2^10 = 1024 servers                                     |
| 12   | Counter | 2^12 = 4096 IDs per ms per machine; resets every new ms |

- Each server builds IDs on its own: same ms → counter + 1; 4096 used → wait for the next ms.
- It never repeats: no two servers share a machine number, and one server never reuses (time, counter).
- **Risk:** the clock jumps backwards (an NTP, Network Time Protocol, fix) → stop issuing IDs until the clock catches up.
- **Instagram version:** put the **logical** shard (9.3) where the machine number was, 41 bits time | 13 bits shard (8192) | 10 bits counter → read the shard from the ID → go straight to that shard, no lookup.

**Encode (important):** building a txId for one `POST /transfer` request, Instagram-style.
1. userId comes from the verified JWT (Bearer token), never from the body. The API Gateway checks the token's signature + expiry and passes `X-User-Id: u_42` to the Transaction Service.
2. userId → logical shard (pure math, no lookup): `logicalShard = hash(payerId) % 8192`, e.g. `murmur3("u_42") % 8192 = 5000`.
   - Use a **stable** hash (murmur3 / xxhash) → the same user always lands on the same shard.
   - Shard by the payer → all of a user's payments + idempotency keys sit on one shard → `UNIQUE(payerId, idempotencyKey)` can be enforced.
3. Logical shard → physical node: `mapping[5000] = node 3` (the table is cached in memory in every service, 9.3).
4. Build the txId: `txId = (now_ms − customEpoch) << 23  |  logicalShard << 10  |  seq`.
   - `now_ms − customEpoch` = the current time in ms − your launch time in ms = how many milliseconds have passed since your system went live. E.g. launch = 1 Jan 2025 00:00 UTC = 1,735,689,600,000 ms (Unix time); 1 second after launch → 1,000.
   - Why not plain Unix time (ms since 1970)? 41 bits only last ~69 years from the **start** point. Counting from 1970 would already have used ~55 of them; counting from launch gives the full ~69 years.
   - `<< 23` moves the time above the shard + seq bits (13 + 10); `<< 10` moves the shard above the seq bits. `|` (OR) glues the three fields together, because they never overlap.
   - Where does seq come from? It must be unique per (ms, shard). If each service instance kept its own counter, two instances could build the same txId. Instagram's answer: generate the ID **inside** the shard's Postgres (time + shard + `nextval(sequence) % 1024`) → the shard's DB is the only generator for that shard → no clash.
5. `INSERT` the row on node 3 (`txId DEFAULT next_tx_id(5000)`), `ON CONFLICT (payerId, idempotencyKey) DO NOTHING`.

Worked example:
```
userId u_42 → hash % 8192 = 5000 → mapping → node 3
time since epoch = 1,000,000,000,000 ms, seq = 7
txId = 1,000,000,000,000 << 23 | 5000 << 10 | 7 = 8388608000005120007
```

**Decode (important):** getting the shard back from a txId (shift, then mask).

**Why:** later calls hold **only** the txId (a status poll, the NPCI callback with no JWT, status workers) → there is no userId to hash.

The txId in bits (time shortened to TTT…):
```
[ TTT…T (41 bits) ][ 1001110001000 (13 bits) ][ 0000000111 (10 bits) ]
      timestamp          shard = 5000               seq = 7
```

Step 1, `txId >> 10` (shift right by 10): the lowest 10 bits (seq) fall off the end. Everything slides down 10, so the shard is now the lowest 13 bits:
```
[ TTT…T ][ 1001110001000 ]
```

Step 2, `& 8191` (mask): 8191 = 2^13 − 1 = thirteen 1s (1111111111111). AND keeps a bit only where the mask has a 1 → it keeps the lowest 13 bits and sets every timestamp bit to 0:
```
  [ TTT…T ][ 1001110001000 ]
& [ 000…0 ][ 1111111111111 ]
= [ 000…0 ][ 1001110001000 ]  = 5000
```

The same idea for the other two fields:
- `txId & 1023` → 1023 = 2^10 − 1 (ten 1s) → keeps only the lowest 10 bits → seq = 7.
- `txId >> 23` → drops seq + shard (10 + 13 bits) → only the timestamp is left.

Then: `shard = (txId >> 10) & 8191` → 5000 → `mapping[5000]` → node 3.

**Rule:** to read a field, shift right by the number of bits **below** it, then AND with (2^(field width) − 1).

**Bit sizes (important):** the total is fixed at 64 bits, but the split is **your** choice.
- 64 bits → fits a BIGINT / long, half the size of a 128-bit UUID → smaller, faster indexes, and it sorts by time. Many layouts keep the top bit 0, so the ID stays positive in signed types (63 usable bits).
- This is a Snowflake ID, **not** a UUID. A UUID is a standard 128-bit format (RFC 9562) with a fixed layout.

There is no industry-fixed split; each company picked its own:

| System            | Layout (bits)                                   |
|-------------------|-------------------------------------------------|
| Twitter Snowflake | 1 unused + 41 ms + 10 machine + 12 sequence     |
| Instagram         | 41 ms + 13 logical shard + 10 sequence          |
| Discord           | 42 ms + 5 worker + 5 process + 12 sequence      |
| Sonyflake         | 39 time (10 ms units) + 8 sequence + 16 machine |

How to size each field: every width sets one limit, and the widths must add up to 64 (or 63):

| Field           | Limit it sets         | Formula | Instagram widths      |
|-----------------|-----------------------|---------|-----------------------|
| Time            | How long the IDs last | 2^t ms  | 41 bits ≈ 69 years    |
| Shard / machine | Max number of shards  | 2^s     | 13 bits = 8192 shards |
| Sequence        | IDs per ms per shard  | 2^q     | 10 bits = 1024 per ms |

- More bits in one field = fewer in another (e.g. more shards, but fewer IDs per ms).
- **Sanity check (Payments):** ~20K writes/s at peak ≈ 20 per ms for the **whole** system; 10 seq bits = 1024 per ms on **each** shard → huge headroom. Bits could move from seq to shard if more shards were ever needed.
- **Risk:** once chosen, the layout + custom epoch are **fixed forever**: every service decodes with the same shifts / masks, so changing them makes old txIds decode to the wrong shard. The epoch is usually your launch date (~69 years from it).

**Interview one-liner:** "64 bits, so it fits a BIGINT and sorts by time. The time / shard / sequence split is a design choice sized from lifespan, shard count and peak IDs per ms; once chosen, it never changes."

**When:**
- One database → auto-increment is fine.
- Many servers, and the ID is not used for routing → UUIDv7 / ULID (time-ordered UUIDs, 16 bytes).
- Sharded, and callers often hold **only** the ID → Instagram-style.
- Random UUIDs already in production → keep them + an ID → shard lookup table (one extra hop).

See also: `Designs/Payments` (the txId embeds the logical shard of hash(payerId) → the NPCI callback routes by txId alone).

### 9.5 Sharding cons and fixes

1. **Hot shard:** a low-cardinality key (country) or a celebrity user. **Fix:** a high-cardinality key; write-sharding (suffix "user:123#1", "#2"); split the shard.
2. **Cross-shard queries:** the query has no shard key → it hits every shard (scatter-gather). **Fix:** shard key = the main access pattern; pre-aggregate; a global index.
3. **Cross-shard transactions:** one transaction spans shards → no single-node ACID. **Fix:** 2PC (strong, blocking, section 11) or Saga (compensating steps, eventual).
4. **Resharding:** hash % N changes when N changes → a huge data shuffle. **Fix:** consistent hashing (9.2) or logical shards (9.3); move shard by shard, live.
5. **Operational complexity:** routing, the shard map, more moving parts. **Fix:** managed stores (DynamoDB auto-partitions) or a sharding proxy (Vitess).

**Interview one-liner (section 9):** "Shard only when writes or storage outgrow one leader. Hash the shard key into a fixed number of logical shards, map them to nodes with a table, and embed the logical shard in Snowflake-style IDs, so any ID routes to its shard."

---

## 10. Combining replication + sharding

Real systems shard first, then replicate each shard across Availability Zones (AZs):
```
Shard 1 = Leader + 2 Followers (across AZs)
Shard 2 = Leader + 2 Followers (across AZs)
+ Cache (Redis) in front
```

**Gives:** write scale (shards) + read scale (replicas + cache) + HA + storage.

**Interview one-liner:** "Shard by hashing the key; replicate each shard with a leader + 2 followers across AZs. Reads hit the cache, then followers; writes go to the shard leader with semi-sync."

---

## 11. Two-phase commit (2PC)

**What:** a protocol for atomicity across multiple DBs: all commit or all abort.

Two phases:
- **Prepare:** the coordinator asks → participants execute, write the WAL, vote yes / no.
- **Commit / abort:** all yes → commit. Any no → abort.

2PC flow:
```
      COORDINATOR              DB1                  DB2
           │                    │                    │
           │─── PREPARE ───────▶│                    │
           │─── PREPARE ────────────────────────────▶│
           │                    │                    │
           │                Execute & Lock       Execute & Lock
           │                Write to WAL         Write to WAL
           │                    │                    │
           │◀─── YES ───────────│                    │
           │◀─── YES ────────────────────────────────│
           │                    │                    │
        (All YES)               │                    │
           │                    │                    │
           │─── COMMIT ────────▶│                    │
           │─── COMMIT ─────────────────────────────▶│
           │                    │                    │
           │                 Commit              Commit
           │◀─── ACK ───────────│                    │
           │◀─── ACK ────────────────────────────────│
         DONE                 DONE                 DONE
```

**Blocking problem (2PC's weakness):** the coordinator crashes after PREPARE → participants are stuck holding locks, waiting forever. They can't decide alone (they don't know if the other participant voted yes or no).

2PC vs Saga:
- **2PC:** strong consistency, blocks on failure.
- **Saga:** compensating transactions, eventual consistency, no locking, high availability.

**Use for:** short transactions where strong consistency is needed.

**Avoid for:** microservices, long transactions, or when high availability is critical → use a Saga.

---

## 12. CDC (change data capture) (important)

**What:** capture every insert / update / delete and stream it to other systems in real time.

**How:** read the DB's WAL (transaction log) → emit events.

PostgreSQL setup (log-based CDC):
1. **Replication slot:** tracks what's been consumed, and prevents WAL deletion: `SELECT * FROM pg_create_logical_replication_slot('my_slot', 'pgoutput');`
2. **Publication:** defines which tables to capture: `CREATE PUBLICATION my_pub FOR TABLE orders, customers;` or `CREATE PUBLICATION my_pub FOR ALL TABLES;`

CDC message format (what a consumer like Debezium emits):
```
{
  "op": "u",                                    // c=create, u=update, d=delete
  "before": { "id": 1, "status": "pending" },   // previous row state
  "after":  { "id": 1, "status": "shipped" },   // new row state
  "source": { "table": "orders", "ts_ms": 1720098024000 }
}
```

**Use for:**
- Cache invalidation (update Redis when the DB changes).
- Search index sync (keep Elasticsearch in sync).
- Data warehouse sync.
- Event-driven architecture.
- Audit logging.

Tools: Debezium (WAL → Kafka), AWS DMS (Database Migration Service), DynamoDB Streams.

**Why log-based beats polling:** polling (`WHERE updated_at > x`) misses DELETEs, adds DB load and has latency. Log-based (WAL) captures all changes in order, with low overhead and no app changes.

---

## 13. Search at scale (Elasticsearch + CQRS): see `ElasticSearch.md`

This section now lives in its own file for quick revision, `ElasticSearch.md`: what Elasticsearch is, the inverted index, analysis, text vs keyword, relevance, a sample query, SDE2 topics, CQRS.

---

## 14. Trace a request (ties sections 2, 8, 12, 13 together)

Example: a user updates their profile photo on a social app.
1. The client sends `UPDATE users SET photo_url=... WHERE id=42` to the app server.
2. **Write path (sections 1–2, ACID + WAL):** Postgres writes the change to the WAL → fsync (durability) → COMMIT OK → the app gets 200. (Atomicity / isolation are handled via locks / MVCC during the transaction.)
3. **Replication (section 8):** the WAL is streamed (async / semi-sync) to read replicas. Replicas apply the change, but there's a lag window. This is why "read-your-own-writes" is a real bug: if step 6 hits a lagging replica, the user sees their old photo right after uploading.
4. **CDC (section 12):** Debezium tails the same WAL → emits a CDC event, `{ "op":"u", "before":{photo_url:"old.jpg"}, "after":{photo_url:"new.jpg"} }` → publishes it to a Kafka topic.
5. **Downstream consumers** (section 13 → `ElasticSearch.md`, CQRS) read from Kafka in parallel:
   - **Cache invalidation:** a consumer deletes / updates the Redis key for user:42, so the next read isn't stale.
   - **Search index sync:** another consumer updates the user's document in Elasticsearch (if profile photos are searchable / indexed).
   - **Audit log:** another consumer appends the change to an audit trail table.
6. **Read path:** the next profile view hits Redis (fast) → a miss falls to a replica (section 8) → a miss falls to the primary. Search queries hit Elasticsearch, never the primary Postgres (section 13 → `ElasticSearch.md`).

**Why this matters:** one WAL write (step 2) fans out through replication (step 3) and CDC (step 4) independently. They're two separate consumers of the same log, serving two different goals (HA / read scale vs event-driven sync). This is why the WAL is called the single source of truth for everything downstream.

---

## 15. Large file upload (Dropbox / Drive style)

**Problem:** a 50 GB file → timeouts, no resume, memory issues.

**Solution:** chunk the file (~5-10 MB) and upload the chunks independently.
- S3 mechanics (multipart upload, presigned URLs, ETags): see 7.5–7.7.
- **Resume:** the DB tracks which chunks completed. On a disconnect, upload only the missing chunks.

Chunking, fixed-size vs content-defined:

**Fixed-size** (simple, most common):
- Cut every 8 MB: `chunk = file.slice(offset, offset + 8MB)`. 50 GB @ 8 MB = ~6,400 chunks.
- **Weakness:** insert 1 byte at the start → all boundaries shift → all chunks change → dedup + delta sync break (re-upload everything).

**Content-defined chunking** (Dropbox / rsync, the clever approach):
- Use a rolling hash (Rabin fingerprint) sliding over the bytes. When the hash hits a pattern (e.g. the last 13 bits = 0) → declare a boundary.
- Boundaries follow the content, not the offset → variable-size chunks (~avg 4 MB).

Why it's clever:
```
Fixed-size:    insert 1 byte → all chunks change
Content-def:   insert 1 byte → only 1 chunk changes (boundaries re-align)
```

- This is what makes delta sync efficient (a tiny edit = a tiny upload).

Full flow:
```
client chunks the file → server initiates multipart + returns presigned URLs → client uploads chunks to S3 in parallel
→ DB tracks chunk status → on disconnect, resume only the missing chunks → complete → S3 assembles the file
```

---

## 16. Geohash: storing and searching location data in a B-tree

**Problem:** lat / lng is 2D. A normal B-tree index only sorts **one** dimension. Indexing lat alone or lng alone can't answer "find nearby points": two points close in real space can be far apart numerically (and lng wraps at ±180°).

**Geohash's trick:** squash 2D (lat, lng) into **one** sortable string, so that "close in string prefix" ≈ "close in real space". Once it's a string, it can live in an ordinary B-tree index: no special geospatial index is needed.

### 16.1 How a geohash is calculated

Step 1, binary search each dimension independently. For the lng range (-180, 180): is the point in the left or the right half? → 1 bit. Repeat on the surviving half → the next bit. Do the same, independently, for the lat range (-90, 90). Example (lng = 5.6):
```
(-180,180) → right half → bit 1 → range now (0,180)
(0,180)    → left half  → bit 0 → range now (0,90)
(0,90)     → left half  → bit 0 → range now (0,45)
... keep bisecting, one bit per step.
```

Step 2, interleave the bits (lng bit, lat bit, lng bit, lat bit, ...):
```
lng: 1   0   0   1   1
lat:   0   1   1   0   0
     -------------------
     1 0 0 1 0 1 1 0 1 0
```

Step 3, convert to base32 (chunks of 5 bits → 1 character):
- Alphabet: `0123456789bcdefghjkmnpqrstuvwxyz` (no a, i, l, o: avoids confusion).
- Each extra character = 5 more bits = a finer subdivision of the bounding box.

Precision (roughly, at the equator): 1 char ≈ 5,000 km | 3 chars ≈ 156 km | 5 chars ≈ 4.9 km | 7 chars ≈ 153 m.

- **Why prefix ≈ proximity:** every bit halves the bounding box, so two geohashes sharing a long prefix are both guaranteed to be inside the same small box.
- **Boundary caveat:** two points can be meters apart but land in different cells if they straddle a grid line. Fix: also check the 8 neighboring cells.

### 16.2 How existing B-trees store and search geohashes

Because a geohash is just a **string**, it needs no special index type: a normal B-tree (the same one behind every SQL index, section 3) already sorts strings lexicographically, and lexicographic order on a geohash = spatial locality.
1. Store the geohash as an indexed column (or as a sort key in DynamoDB).
2. "Find nearby" becomes a **prefix range scan** on that B-tree: identical to how a B-tree already supports range queries (section 3: the leaf nodes are linked).
3. To avoid the boundary problem, compute the geohash of the query point **and** its 8 neighbor cells, run the prefix scan for all 9, then filter the results by real (Haversine) distance. This is exactly what Redis GEORADIUS does internally (a sorted set, score = a 52-bit interleaved geohash).

The SQL for steps 1 and 2:
```sql
CREATE TABLE places (id INT, lat FLOAT, lng FLOAT, geohash VARCHAR(12));
CREATE INDEX idx_geohash ON places(geohash);   -- plain B-tree index

-- all points inside the same ~5km cell as geohash "9q8yy"
SELECT * FROM places WHERE geohash LIKE '9q8yy%';
-- equivalent range form (what the B-tree actually walks):
SELECT * FROM places WHERE geohash BETWEEN '9q8yy' AND '9q8yz';
```

**Interview one-liner:** "Geohash turns a 2D problem into a 1D string-prefix problem, so any database's existing B-tree index can index location data: no new data structure required."

**Quadtree, a 2-line contrast:** instead of a fixed-precision string, a quadtree recursively splits space into 4 quadrants only where point density demands it. It is better for uneven data (dense cities vs empty rural areas) and for k-nearest-neighbor / radius queries, but it needs its own tree structure rather than reusing a B-tree.

See also: the full geohash + quadtree + PostGIS + Redis GEO deep dive in `Designs/Uber/Uber-notes.txt`.

---

## 17. SQL query execution order (write vs run order)

You **write** a query top to bottom (SELECT first), but the database **runs** it in a **different** order. Every "why can't I do X here" SQL question traces back to this.

Written order vs actual execution order:
```
Written order:                    Actual execution order:
  SELECT ...                        1. FROM         → get the base table(s)
  FROM ...                          2. JOIN         → combine tables into one row set
  JOIN ... ON ...                   3. WHERE        → filter individual ROWS
  WHERE ...                                            (before any grouping)
  GROUP BY ...                      4. GROUP BY     → collapse rows into groups
  HAVING ...                        5. HAVING       → filter GROUPS (after aggregation)
  ORDER BY ...                      6. SELECT       → pick/compute output columns,
  LIMIT ...                                            apply aliases
                                    7. ORDER BY     → sort the final result
                                    8. LIMIT        → cut down to N rows
```

**Interview one-liner:** "You write SELECT → FROM → … → ORDER BY → LIMIT, but the DB executes FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT."

---

## 18. NOT IN clause (and the NULL trap)

**What:** filters rows whose value does **not** match **any** value in a list (or subquery).

`IN` vs `NOT IN`, then two examples:
```sql
WHERE dept_id IN (10,20,30)      -- matches ANY value in the list
WHERE dept_id NOT IN (10,20,30)  -- matches NONE of the values

-- employees who are NOT anyone's manager (0 direct reports)
SELECT first_name FROM employees
WHERE employee_id NOT IN (
    SELECT manager_id FROM employees WHERE manager_id IS NOT NULL
);

-- customers who visited but made NO transaction (classic pattern)
SELECT customer_id, COUNT(visit_id) AS count_no_trans
FROM Visits
WHERE visit_id NOT IN (
    SELECT visit_id FROM Transactions WHERE visit_id IS NOT NULL
)
GROUP BY customer_id;
```

**Trap:** `NOT IN` + a NULL in the subquery = **silently 0 rows**. If the subquery can return even **one** NULL, `NOT IN` returns **zero** rows for the whole query: no error, just wrong (empty) results.
```sql
WHERE employee_id NOT IN (SELECT manager_id FROM employees)  -- DANGEROUS
-- → if any manager_id is NULL, this returns NOTHING at all.
```

**Why:** SQL uses three-valued logic (TRUE / FALSE / UNKNOWN). Comparing anything to NULL gives UNKNOWN, not TRUE / FALSE. `NOT IN` must be **sure** the value doesn't equal **any** item in the list; it can't be sure about the NULL entries, so the whole condition becomes UNKNOWN → treated as not matching → the row is excluded (for **all** rows).

Fix 1, filter NULLs out of the subquery:
```sql
WHERE employee_id NOT IN (SELECT manager_id FROM employees WHERE manager_id IS NOT NULL)
```

Fix 2 (preferred), use `NOT EXISTS` instead (immune to the NULL trap):
```sql
SELECT first_name FROM employees e1
WHERE NOT EXISTS (
    SELECT 1 FROM employees e2 WHERE e2.manager_id = e1.employee_id
);
```

---

## 19. Aggregate methods (SQL)

### 19.1 SUM()

**What:** adds up all numeric values in a column across a set of rows → **one** total:
```sql
SELECT SUM(salary) FROM employees;   -- grand total across all rows
```

Without vs with GROUP BY (the key distinction):
- Without GROUP BY → SUM() gives **one** grand total across the **whole** table.
- With GROUP BY → SUM() gives **one total per group**:
```sql
SELECT department_id, SUM(salary) AS total_salary
FROM employees
GROUP BY department_id;
-- → one total_salary row PER department_id, not one total for everyone.
```

With WHERE (filter rows **before** summing):
```sql
SELECT SUM(salary) FROM employees WHERE department_id = 10;
```

- WHERE runs before aggregation (execution order, section 17) → only matching rows are included in the total.

With HAVING (filter **groups** by their total, **after** aggregation):
```sql
SELECT department_id, SUM(salary) AS total_salary
FROM employees
GROUP BY department_id
HAVING SUM(salary) > 150000;
```

- Keeps only the departments whose **total** exceeds 150000.

**NULL handling:** SUM() ignores NULLs (it does **not** treat them as 0). If **all** rows in a group are NULL → SUM() returns NULL, not 0.

Quick reference:
```
SUM(col)              → total across all rows (or the filtered set)
GROUP BY + SUM(col)   → total per group
WHERE + SUM(col)      → filter rows BEFORE summing
HAVING SUM(col) > x   → filter GROUPS by their total (after aggregation)
NULLs                 → ignored (not 0); all-NULL group → NULL
```
