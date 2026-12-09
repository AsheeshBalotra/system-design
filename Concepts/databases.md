# Database Notes (System Design interviews)

## Table of contents

Foundations:
- [1. ACID properties](#1-acid-properties)
- [2. WAL (write-ahead log) and fsync](#2-wal-write-ahead-log-and-fsync)
- [3. Primary key and foreign key](#3-primary-key-and-foreign-key)
- [4. Indexes ⭐](#4-indexes-)

SQL querying:
- [5. SQL query execution order (write vs run order)](#5-sql-query-execution-order-write-vs-run-order)
- [6. NOT IN clause (and the NULL trap)](#6-not-in-clause-and-the-null-trap)⭐
- [7. Aggregate methods (SQL)](#7-aggregate-methods-sql)

Choosing and storing data:
- [8. SQL vs NoSQL](#8-sql-vs-nosql)
- [9. DynamoDB](#9-dynamodb)
- [10. Primary key in SQL vs NoSQL, and how writes are done ⭐](#10-primary-key-in-sql-vs-nosql-and-how-writes-are-done-)
- [11. Blob storage: S3 (AWS), Google Cloud Storage ⭐](#11-blob-storage-s3-aws-google-cloud-storage-)
	- [11.6 S3 multipart upload ⭐](#116-s3-multipart-upload-)
- [12. Large file upload (Dropbox / Drive style)](#12-large-file-upload-dropbox--drive-style)

Scaling:
- [13. Replication ⭐](#13-replication-)
- [14. Sharding ⭐](#14-sharding-)
	- [14.2 Consistent hashing ⭐](#142-consistent-hashing-)
	- [14.3 Logical shards (fixed hash slots) ⭐](#143-logical-shards-fixed-hash-slots-)
	- [14.4 Distributed ID generation ⭐](#144-distributed-id-generation-)
	- [14.5 Encode: building a txId with the shard inside ⭐](#145-encode-building-a-txid-with-the-shard-inside-)
	- [14.6 Decode: finding the shard from a txId ⭐](#146-decode-finding-the-shard-from-a-txid-)
- [15. Combining replication + sharding](#15-combining-replication--sharding)

Distributed systems and applied:
- [16. Two-phase commit (2PC)](#16-two-phase-commit-2pc)
- [17. CDC (change data capture) ⭐](#17-cdc-change-data-capture-)
- [18. Search at scale (Elasticsearch + CQRS): see `ElasticSearch.md`](#18-search-at-scale-elasticsearch--cqrs-see-elasticsearchmd)
- [19. Trace a request (ties sections 2, 13, 17, 18 together)](#19-trace-a-request-ties-sections-2-13-17-18-together)
- [20. Geohash: storing and searching location data in a B-tree](#20-geohash-storing-and-searching-location-data-in-a-b-tree)

---

**Abbreviations**
- **2PC:** two-phase commit
- **ACID:** atomicity, consistency, isolation, durability
- **AZ:** Availability Zone (an isolated datacenter inside one AWS region)
- **CDC:** change data capture
- **CDN:** content delivery network
- **CQRS:** command query responsibility segregation
- **HA:** high availability
- **IAM:** Identity and Access Management (AWS permissions)
- **ISR:** in-sync replicas (Kafka)
- **JWT:** JSON Web Token
- **LSN:** log sequence number (a position in the WAL)
- **MVCC:** multi-version concurrency control
- **NPCI:** National Payments Corporation of India
- **PK / SK:** primary key / sort key (in DynamoDB, PK = partition key)
- **WAL:** write-ahead log

---

## 1. ACID properties

**Transaction:** a group of reads and writes that the database treats as one unit.

The example in sections 1, 2 and 4 is a transfer: A (500) pays B (200) 100, so debit A, then credit B.

| Property    | Meaning                                                                               | Achieved by                      |
|-------------|---------------------------------------------------------------------------------------|----------------------------------|
| Atomicity   | All changes of a transaction happen, or none do, even if it fails or crashes halfway  | Old row versions + commit record |
| Consistency | A transaction takes the data from one valid state to another: no rule is left broken  | Constraints + app logic          |
| Isolation   | Transactions running at the same time do not see each other's half-finished changes   | Locks + MVCC                     |
| Durability  | Once the database says "committed", the change survives a crash, restart or power cut | WAL + fsync                      |

**Atomicity:**
- A crash between the debit and the credit must not lose the 100.
- Old row versions are kept until the transaction ends. No commit record in the WAL (the log of changes) → changes do not count.

**Consistency:**
- Every rule still holds afterwards: `CHECK (balance >= 0)`, `UNIQUE`, foreign keys. The app checks the rest.
- **Trap:** in PostgreSQL one failed statement aborts the whole transaction: `ROLLBACK` before running anything else.
- Replication uses "consistency" differently: whether a read sees the latest write.

**Isolation:**
- Two transfers can both read 500, then each writes its own result, so one debit is lost.
- Fix: lock the row (`SELECT ... FOR UPDATE`), or calculate in one statement (`SET balance = balance - 100`).
- Locks make writers wait. MVCC keeps row versions, so plain reads do not wait.

**Durability:**
- The WAL is fsynced before "COMMIT OK", so a power cut after "success" loses nothing.
- **fsync:** a system call that blocks until the data is physically on disk, not just in OS RAM (section 2).
- It covers a crash, not a dead disk: that needs replication.

Transaction lifecycle:
```
BEGIN → execute (memory + WAL) → COMMIT (fsync WAL) → return OK → async write data
On crash: replay WAL → committed changes are restored; uncommitted ones are ignored
```
Atomicity and durability both depend on a log that survives a crash, which is the next section.

---

## 2. WAL (write-ahead log) and fsync

**What:** write **all** changes to a sequential log **first**, fsync to disk, **then** return `COMMIT`.

**Why:** no committed transaction is lost, even on a crash. Writing the table pages at commit instead is slow (random writes) and a crash can leave them half done.

**Stores:** change records, commit / abort records, an LSN per record, checkpoint markers (where recovery starts).

How the WAL works for the transfer:
```
1. Write the change to the WAL
   (append-only, sequential; each record has an LSN)
2. fsync the WAL
   (blocks until it is on disk: durable)
3. Return "COMMIT OK" to the app
4. Later (async), write to the data files
   (the actual tables, random I/O)
```
- **Key:** `COMMIT` returns after step 2, before the data files are updated.
- Reads still see the new values: the pages change in RAM at once.
- After a crash, the WAL is replayed.
- **Why sequential is fast:** append-only → ~100-200 MB/s; random pages → ~1-10 MB/s (HDD figures).

**fsync:** a system call that blocks until data is physically on disk.
- Without it (`write()` alone): data sits in the OS buffer (RAM) → power cut or OS crash = lost.
- With it: data is on disk → crash = safe.

SQL write throughput (limited by fsync):
```
HDD:  ~5-10ms fsync  → ~100-200 writes/sec
SSD:  ~0.1-0.5ms     → ~1k-10k writes/sec
NVMe: ~0.02-0.1ms    → ~10k-50k writes/sec
```
- **Group commit:** commits arriving together share one fsync, so real throughput can be higher than this.

The WAL powers crash recovery, replication, PITR (restore a backup, then replay to a chosen moment) and CDC.

---

## 3. Primary key and foreign key

To find a stored row, or point to it from another table, each row needs an identity.

**Primary key:** uniquely identifies each row. No duplicates, no nulls.

**Foreign key:** a column pointing to another table's primary key → creates a relationship. Example: `users.user_id` (primary key) ←── `orders.user_id` (foreign key).

Referential integrity:
- `INSERT` an order with user_id=99 → rejected if there is no user 99.
- `DELETE` a user → blocked if orders reference them (or `CASCADE` / `SET NULL`).

NoSQL: no foreign keys, no joins → denormalize instead.

**Denormalize:** store a copy of related data together (e.g. the user's name inside each order), so one read needs no join. The cost: every copy must be updated when the data changes.

A key identifies a row. Finding it quickly is the job of an index.

---

## 4. Indexes ⭐

**What:** a separate B+ tree holding the indexed column values, sorted, with pointers to the rows.

**Why:** each transfer adds a row to `transactions`. Finding A's payments without an index reads every row, O(n). With one it is O(log n).

### 4.1 Why a B+ tree makes lookups fast

- **B+ tree:** a sorted, balanced tree with many keys and children per node (a binary tree has 1 key and 2 children), and all row pointers in its leaves.
- **Page:** the fixed-size block (8 KB in PostgreSQL) that the database reads and writes.
- The DB reads disk one page at a time, and one node fills one page with 100-500+ keys.
- So 1M rows need only ~3-4 levels (~3-4 disk reads). A binary tree needs ~20.

B+ tree structure:
```
              [50, 100, 150]
      /         |         |          \
[10..40] → [55..80] → [105..120] → [155..170]
```
- Internal nodes: keys only (navigation).
- Leaf nodes: keys + pointers to rows.
- Leaves are linked → fast range scans (`BETWEEN`).

### 4.2 Clustered vs non-clustered index

- **Clustered:** the leaves hold the rows themselves. 1 per table, usually the primary key.
- **Non-clustered:** the leaves hold a pointer, so one more hop to the row. Many per table.
- PostgreSQL has no clustered index: every index points into the table itself.

### 4.3 Composite index and the leftmost prefix

**Composite index:** one index on two or more columns, sorted by the first column, then by the next within each value of the first.

**Leftmost prefix:** a query can use it only if it filters on the columns from the left, without skipping one.

With `INDEX(payer_id, created_at)`:
```
Yes: WHERE payer_id = 'A'
Yes: WHERE payer_id = 'A' AND created_at > '2024-01-01'
No:  WHERE created_at > '2024-01-01'   (can't skip payer_id)
```
### 4.4 Index cost, and when to add one

- **Trade-off:** reads get faster, but every write must also update each index. Indexes take disk space.
- **When to index:** `WHERE`, `JOIN` and `ORDER BY` columns, foreign keys.
- **Avoid for:** write-heavy tables, low-cardinality columns, rarely queried columns.
- **Low-cardinality column:** one with only a few distinct values, such as a status.

Index syntax:
```sql
CREATE INDEX idx_payer_date ON transactions(payer_id, created_at);
CREATE UNIQUE INDEX uq_payer_key ON transactions(payer_id, idempotency_key);

EXPLAIN ANALYZE SELECT * FROM transactions WHERE payer_id = 'A';
-- "Index Scan" is good, "Seq Scan" reads the whole table
```
- The unique index stops a retried payment with the same key from being inserted twice.

---

## 5. SQL query execution order (write vs run order)

You **write** SELECT first, but the database **runs** the clauses in this order:
```
1. FROM      get the base table(s)
2. JOIN      combine them into one row set
3. WHERE     filter ROWS (before grouping)
4. GROUP BY  collapse rows into groups
5. HAVING    filter GROUPS (after aggregation)
6. SELECT    pick / compute columns, apply aliases
7. ORDER BY  sort the result
8. LIMIT     keep N rows
```

**Interview one-liner:** "You write SELECT → FROM → … → ORDER BY → LIMIT, but the DB executes FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT."

---

## 6. NOT IN clause (and the NULL trap)⭐

**What:** filters rows whose value does **not** match **any** value in a list (or subquery).

Employees who are not anyone's manager:
```sql
SELECT first_name FROM employees
WHERE employee_id NOT IN (
    SELECT manager_id FROM employees WHERE manager_id IS NOT NULL
);
```
**Trap:** if the subquery returns even **one** NULL, `NOT IN` silently returns **zero** rows:
```sql
WHERE employee_id NOT IN (SELECT manager_id FROM employees)  -- DANGEROUS
```
**Why:** SQL has three truth values (TRUE / FALSE / UNKNOWN). Comparing with NULL gives UNKNOWN, so `NOT IN` is never TRUE.

Fix: filter out the NULLs (as in the first query), or better, use `NOT EXISTS`, which is immune:
```sql
SELECT first_name FROM employees e1
WHERE NOT EXISTS (
    SELECT 1 FROM employees e2 WHERE e2.manager_id = e1.employee_id
);
```

---

## 7. Aggregate methods (SQL)

### 7.1 SUM()

**What:** adds up the numeric values of a column across a set of rows.
- Without `GROUP BY` → **one** total for all the rows.
- With `GROUP BY` → **one total per group**.
- `WHERE` filters **rows** before summing (execution order, section 5).
- `HAVING` filters **groups** by their total, after summing.
- **NULL handling:** NULLs are ignored (not treated as 0). An all-NULL group gives NULL, not 0.

All of them together:
```sql
SELECT department_id, SUM(salary) AS total_salary
FROM employees
WHERE department_id <> 10
GROUP BY department_id
HAVING SUM(salary) > 150000;
```

---

## 8. SQL vs NoSQL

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

## 9. DynamoDB

**What:** AWS's managed, serverless NoSQL database, with single-digit-ms latency at any scale.

- **Primary key:** partition key (PK) + an optional sort key (SK).
- **Capacity:** RCU (read capacity unit, a 4 KB read), WCU (write capacity unit, a 1 KB write). On-Demand or Provisioned.
- **Indexes:** GSI (global secondary index: a different PK + SK), LSI (local secondary index: the same PK, a different SK).
- **Query vs Scan:** a Query by PK = fast. A Scan reads the entire table: avoid it.
- **Risk:** a hot partition (one PK gets all the traffic) → use a high-cardinality PK.

See also: the deep dive (partition / sort key design, hot partitions, GSI vs LSI, consistency, Cassandra vs DynamoDB) in sections 2–16 of `Cassandra.md`.

---

## 10. Primary key in SQL vs NoSQL, and how writes are done ⭐

Cassandra's primary key has **two** parts with **two** jobs:

|                                      | SQL                                         | Cassandra                                                |
| ------------------------------------ | ------------------------------------------- | -------------------------------------------------------- |
| Primary key's job                    | Identify one row                            | Identify one row (same)                                  |
| Several columns?                     | Yes: composite PK, e.g. (order_id, line_no) | Yes: partition key + clustering key                      |
| Decides which machine holds the row? | No: the table lives on one server           | **Yes:** the partition-key part picks the node           |
| Decides row order on disk?           | Not something you design for                | **Yes:** the clustering part sorts rows in the partition |
|                                      |                                             |                                                          |

Example, WhatsApp messages (one chat → many messages):
```
PRIMARY KEY ((chat_id), sent_at)
              └ partition  └ clustering (sort)

Node 3 ── Partition chat_A
          │ 10:00:01 │ hi            │
          │ 10:00:05 │ how are you   │
          │ 10:00:09 │ free today?   │
Node 7 ── Partition chat_B
          │ 10:00:07 │ meeting at 5? │
```
- Each row has a **different** full primary key, stored sorted by time.
- "Last 50 messages of chat_A" = **one** fast read from **one** node.

**Risk:** with only `PRIMARY KEY ((chat_id))`, every message of a chat has the same key, so each write **overwrites** the last one.

How a write to an existing primary key behaves:

| Database                    | Write with an existing primary key                                      | Result for a log of 4 entries |
|-----------------------------|-------------------------------------------------------------------------|-------------------------------|
| Cassandra                   | Always an **upsert**: silently overwrites, last write wins              | 1 row, last value (wrong)     |
| DynamoDB                    | PutItem **replaces** the whole item; UpdateItem changes some attributes | 1 item, last value (wrong)    |
| DynamoDB + condition        | attribute_not_exists → the write is **rejected**                        | 1 item, first value (wrong)   |
| SQL INSERT / MongoDB insert | **Error**: duplicate key                                                | 1 record, first value (wrong) |

- Overwrite or error: the same key never gives 4 records. Each entry needs its **own** unique primary key.

**Rule:** many records share one **owner** (chat, driver, user) → put the owner in the **partition** key, and something **different** per record in the **clustering** key. Nothing different in the key → records collapse into **one** row.

See also: section 3.1 of `Cassandra.md`.

---

## 11. Blob storage: S3 (AWS), Google Cloud Storage ⭐

### 11.1 What blob / object storage is

**BLOB:** Binary Large Object. Blob / object storage stores big, unstructured files (S3, Google Cloud Storage, Azure Blob).

- Data is stored as **objects** in **buckets**: key ("photos/42.jpg") → bytes + metadata.
- **Flat namespace**, no real folders: slashes are just part of the key (the console only shows prefixes as folders), so renaming a "folder" means copying every object under that prefix.
- Objects are **immutable**: to change a file, upload a whole new object.
- Very durable ("11 nines": copies across machines and zones), strong read-after-write consistency, cheap per GB.

### 11.2 S3 vs database vs block storage

|          | S3 / blob storage                         | Database                             | Block storage                                    |
|----------|-------------------------------------------|--------------------------------------|--------------------------------------------------|
| Good for | Large files: images, video, backups, logs | Small structured records and queries | A disk attached to **one** server (e.g. AWS EBS) |
| Access   | By key over HTTP (PUT / GET / DELETE)     | SQL / key lookups                    | Mounted file system                              |
| Queries  | None (key lookup or list by prefix)       | Rich (filters, joins, indexes)       | None                                             |
| Scale    | Practically unlimited                     | Limited by sharding effort           | Limited to one volume                            |

- EBS = Elastic Block Store, AWS's block storage.

### 11.3 Pattern in practice: the DB holds a pointer, S3 holds the bytes

Example, one uploaded photo:
```
DB row  { id:42, owner:"asha", size:8MB, content_type:"image/jpeg", s3_key:"photos/42.jpg" }
S3      photos/42.jpg → [8 MB of bytes]
```

**Why not keep the file in the DB:** it bloats the DB and its backups, burns expensive IOPS (disk input/output operations per second) and connections streaming bytes, and a DB can't serve files over HTTP / a CDN.

### 11.4 File upload flow

1. The client asks your API for permission to upload.
2. The API returns a **presigned URL** (11.5).
3. The client uploads straight to S3: the bytes never pass through your app servers, so they are not a **bandwidth bottleneck**.
4. S3 emits an **event** (SQS / SNS / Lambda) → a worker saves the metadata row to the DB, makes thumbnails, transcodes video, etc.

### 11.5 Presigned URLs

**What:** a normal S3 URL with a **signature + expiry** in its query string. Whoever holds it can do **one** operation (e.g. PUT or GET this key) until it expires, with no AWS credentials needed.

**How:** your backend signs the URL **locally** with its IAM role (e.g. `s3:PutObject`), using AWS Signature V4, so there is no call to S3. It returns the URL, and the client PUTs the file to it.

Security rules:
- It is a **bearer token**: anyone holding it can use it until it expires → keep the expiry **short** (minutes), and use HTTPS. Max lifetime 7 days; a URL signed with temporary role credentials dies when they expire.
- **You** choose the object key (never a client-supplied path), so users can't overwrite each other's files.
- Least-privilege signing role (this bucket / prefix). Size or type limits → a presigned POST with conditions (e.g. `content-length-range`).

### 11.6 S3 multipart upload ⭐

**Why:** one big PUT starts over if the connection drops, and can't exceed 5 GB. Multipart upload splits it into independent parts that S3 assembles at the end.

The three IDs:

| ID         | Created by       | What it is for                                                              |
|------------|------------------|-----------------------------------------------------------------------------|
| UploadId   | S3, at the start | One per file; sent with every part, used to resume, abort or complete       |
| PartNumber | The client       | The chunk's position (1, 2, 3…); parts may arrive out of order              |
| ETag       | S3, per part     | Fingerprint of what S3 stored; sent back at Complete, a mismatch = rejected |

Steps (with presigned URLs):
1. The API calls `CreateMultipartUpload` → UploadId.
2. It returns one presigned `UploadPart` URL per part.
3. The client PUTs the parts in parallel and keeps each ETag from the response header (e.g. stored in the DB).
4. The API calls `CompleteMultipartUpload` with the {partNumber, ETag} list in ascending order.
   - The object is **invisible** until this step; after it, there is one object and no parts.

Rules and limits:
- Use it above ~100 MB; it is required above 5 GB.
- Each part is 5 MB – 5 GB (the last may be smaller), max 10,000 parts → an object can reach 5 TB.
- Pick a part size ≥ file size ÷ 10,000 (e.g. 50 GB at 8 MB = 6,400 parts).
- A failed part is retried alone.

**How the client calculates the parts ⭐**
```
total_parts = ceil(file_size ÷ part_size)
part N      = bytes [(N-1) × part_size, min(N × part_size, file_size))
```
- On resume: ask `ListParts(UploadId)` which parts S3 has, and upload only the missing ones with the same UploadId.
- The file + part size + part number are enough to rebuild any part (in a browser: `file.slice(start, end)`).

### 11.7 ETags: S3's per-part receipt

- **What:** a hash (MD5) of the part's bytes: proof of what S3 received.
- Not always an MD5 (e.g. with AWS KMS, Key Management Service, encryption). For strict integrity, send a per-part checksum (Content-MD5 / CRC32 / SHA-256) → S3 rejects a corrupted part on arrival.
- **Multipart quirk:** the final ETag = a hash of the part hashes + a "-N" suffix (N = part count), e.g. "9f8e7d...-5000" → you can spot a multipart object by the "-N".

### 11.8 Download flow

Put a CDN in front so popular files are served from the edge; private files use a presigned GET URL (or signed cookies).

### 11.9 Interview one-liner

"Files go to S3, and the DB keeps only the key and metadata. Clients upload directly with presigned URLs, using multipart upload for large files; S3 replicates for durability and a CDN serves downloads."

---

## 12. Large file upload (Dropbox / Drive style)

**Problem:** a 50 GB file → timeouts, no resume, memory issues.

**Solution:** chunk the file (~5-10 MB) and upload the chunks independently (presigned URLs and multipart upload, 11.5–11.7). The DB tracks finished chunks, so a disconnect re-uploads only the missing ones.

**Fixed-size chunking** (simple, most common):
- Cut every 8 MB.
- **Weakness:** insert 1 byte at the start → all boundaries shift → all chunks change → dedup + delta sync break.

**Content-defined chunking:**
- A rolling hash (Rabin fingerprint) slides over the bytes; where it hits a pattern, cut there (e.g. its last 22 bits are 0 → chunks average ~4 MB).
- Boundaries follow the content, not the offset, so inserting 1 byte changes only 1 chunk → delta sync stays cheap.

---

## 13. Replication ⭐

Replication vs sharding (section 14), in one line each:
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
| Examples    | PostgreSQL      | Cosmos DB     | Cassandra, Dynamo |

Sync vs async:
- **Sync:** wait for the follower → no data loss, slow.
- **Async:** confirm immediately → fast, may lose data on a crash.
- **Semi-sync:** wait for one follower → fast + safe (recommended).

### 13.1 Strong consistency vs fault tolerance: the quorum idea

**Strong consistency:** once a write returns "success", every later read sees it, and it is not lost even if a server fails.

**Waiting for all replicas (avoid):** no replica is ever behind, but **one** dead or slow replica blocks **every** write.

**Quorum:** wait for **enough** replicas, not all of them.
- **N** = replication factor (copies); **W** = copies that must acknowledge a write; **R** = copies a read consults.
- **Majority quorum** = ⌊N/2⌋ + 1 (2 of 3). **W + R > N** → every read overlaps the latest write → strong.
- Example: N = 3, W = 2 → one node can be down and writes still succeed; every acknowledged write is on 2 machines.

If the quorum itself is lost (too many nodes down):
- Block / fail the write (a "CP" choice) → safe. For payments: return 503, and the client retries with its idempotency key.
- **Risk:** falling back to async keeps the system up, but acknowledged writes can be lost on the next crash.

Each technology has its own name for W (and R):

| Technology   | The setting                                      | In generic terms                          |
| ------------ | ------------------------------------------------ | ----------------------------------------- |
| Kafka        | acks = 0 / 1 / all + min.insync.replicas         | W = 0, 1, or all in-sync copies           |
| Cassandra    | Consistency level: ONE / QUORUM / ALL            | Sets W and R per query; QUORUM = majority |
| PostgreSQL   | synchronous_commit + synchronous_standby_names   | ANY k (a,b) = quorum of k standbys        |
| MongoDB      | Write concern w: 1 / n / "majority", j (journal) | W; "majority" is the strong choice        |
| Redis        | WAIT numreplicas timeout                         | Optional W (async by default)             |

- **Kafka nuance:** its quorum is the ISR (in-sync replicas), a set that shrinks and grows, not a fixed majority. `acks=all` waits for the current ISR, `min.insync.replicas` sets its minimum size, and leaders are elected from the ISR.
- On a primary failure, promote the replica with the highest log position (LSN, log sequence number) → it has every acknowledged write.

See also: section 6 of `Cassandra.md` (consistency levels), section 6 of `Kafka.md` (acks, min.insync.replicas).

**Interview one-liner:** "Waiting for all replicas is strongly consistent, but one failure blocks writes. Waiting for a quorum (W + R > N) keeps it strong and tolerates minority failures; if the quorum is lost, fail the write rather than risk losing it."

### 13.2 Replication lag: 3 consistency problems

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

### 13.3 Replication vs backup: a critical distinction

|                  | Replication                                       | Backup (PITR)                                             |
|------------------|---------------------------------------------------|-----------------------------------------------------------|
| Protects against | Hardware failure (disk dies, node crashes)        | Logical errors (bad DELETE, corruption, bugs)             |
| Failure mode     | A bad DELETE replicates to all replicas instantly | Snapshots + WAL let you go back to before the bad command |

You need both. Replication alone won't save you from `DELETE FROM users;`.

---

## 14. Sharding ⭐

### 14.1 Sharding basics

**What:** split one dataset across several database nodes. Each node (a shard) holds **different** rows. The shard key (e.g. `userId`) decides which shard a row lives on.

**Why:** one machine runs out of:
- write capacity: every write goes to the one leader (~5K–10K writes/s, section 2). Replicas copy all writes → no help.
- storage: the data outgrows one machine (a few TB is comfortable).

**How:** every query is routed by its shard key; then each shard is replicated (section 15).

| Strategy    | How                      | Good at             | Risk                                                                       |
|-------------|--------------------------|---------------------|----------------------------------------------------------------------------|
| Hash-based  | shard = hash(key) % N    | Even spread of keys | No range scans; changing N reshuffles almost every key (fixes: 14.2, 14.3) |
| Range-based | Key ranges (A–F, G–M, …) | Range queries       | Hot shard: e.g. all new rows land in the latest range                      |

**When:**
- Only when writes or storage outgrow one leader. Read load alone → replicas + cache first (section 13).
- Shard key = the **main** access pattern: most queries must include it, or they hit every shard (14.7).
- Shard only the big tables. Small ones (e.g. Users, ~250 GB) stay on one primary + replicas.
- Alternatives first: a bigger machine, archiving old data, or a store that shards for you (DynamoDB, Cassandra).

### 14.2 Consistent hashing ⭐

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

Adding a node: Node E (hash=45) joins the ring above (hash values are shortened to 0–99 here). Each node owns the keys from the previous node's position up to its own, so E lands inside C's range and splits it:
```
Before:  A owns 71–10 (wraps)   B owns 11–30   C owns 31–50                  D owns 51–70
After:   A owns 71–10 (wraps)   B owns 11–30   E owns 31–45   C owns 46–50   D owns 51–70
```

| Key  | Hash | Before | After | Moves?   |
|------|------|--------|-------|----------|
| key1 | 25   | B      | B     | no       |
| key2 | 40   | C      | E     | C → E    |
| key4 | 44   | C      | E     | C → E    |
| key5 | 48   | C      | C     | no       |
| key3 | 95   | A      | A     | no       |

- Only the slice E took over (31–45) moves, and only from C to E: E copies those keys from C, then starts serving them. A, B and D are untouched.
- Share of keys moved ≈ the share of the ring E takes (15 of 100 here), about 1/N when nodes are evenly spread. Five keys are too few to show that.
- Removing a node is the reverse: its range goes to the next node clockwise (remove E → 31–45 goes back to C).
- **Virtual nodes (vnodes):** each physical node owns many small ring segments → even load, and no node gets a huge arc.

**When:**
- Nodes join and leave often, and placement should be automatic: Cassandra, Riak, distributed caches.
- **Risk:** a key's node changes when the nodes change → never embed the node in an ID. Need a stable number → 14.3.

### 14.3 Logical shards (fixed hash slots) ⭐

**What:** hash keys into a **fixed** number of logical shards (e.g. 8192), then map logical shards to physical nodes:
```
shard = hash(key) % 8192      ← FIXED forever (the modulo is a constant, not the node count)
node  = mapping[shard]        ← a small table; the ONLY part that changes
```

**Why:**
- hash % node_count reshuffles everything when nodes change. Here a key's shard never changes.
- The shard number is **stable** → it can be written inside IDs (14.4).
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

|                                  | Consistent hashing (14.2)                   | Logical shards (14.3)              |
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

### 14.4 Distributed ID generation ⭐

**What:** many servers create unique IDs at the same time, without asking one central counter. The standard answer: **Snowflake** = one 64-bit number built from time + machine + counter.

**Why:** the simpler options each fail:
- One auto-increment counter → a bottleneck and a single point of failure.
- A counter per shard → duplicates (two shards both create ID 1).
- A random UUID → no duplicates, but it says nothing about the shard, so a lookup by ID asks every shard.
- Random IDs also slow inserts: they land mid-index and split pages, while time-ordered IDs append at the end (section 4).

**Goal:** an ID that each server creates **alone** (no waiting), that never repeats, grows with time, and ideally says which shard it belongs to.

**How:** Snowflake (Twitter), 64 bits = 1 + 41 + 10 + 12:

| Bits | Field   | Meaning                                                 |
|------|---------|---------------------------------------------------------|
| 1    | Unused  | Always 0 (keeps the ID positive)                        |
| 41   | Time    | ms since your launch day; 2^41 ms ≈ 69 years            |
| 10   | Machine | 2^10 = 1024 servers                                     |
| 12   | Counter | 2^12 = 4096 IDs per ms per machine; resets every new ms |

- Same ms → counter + 1; all 4096 used → wait for the next ms.
- It never repeats: no two servers share a machine number, and one server never reuses (time, counter).
- **Risk:** the clock jumps backwards (an NTP, Network Time Protocol, fix) → stop issuing IDs until it catches up.
- **Instagram version:** the **logical** shard (14.3) replaces the machine number (41 time | 13 shard | 10 counter), so the ID says which shard to go to, with no lookup.

**Bit sizes ⭐:** the total is fixed at 64 bits, but the split is **your** choice.
- 64 bits fits a BIGINT / long, is half the size of a UUID (smaller, faster indexes) and sorts by time.
- This is a Snowflake ID, **not** a UUID (a standard 128-bit format, RFC 9562).

Each company picked its own split:

| System            | Layout (bits)                                   |
|-------------------|-------------------------------------------------|
| Twitter Snowflake | 1 unused + 41 ms + 10 machine + 12 sequence     |
| Instagram         | 41 ms + 13 logical shard + 10 sequence          |
| Discord           | 42 ms + 5 worker + 5 process + 12 sequence      |
| Sonyflake         | 39 time (10 ms units) + 8 sequence + 16 machine |
Every width sets one limit, and the widths must add up to 64 (or 63):

| Field           | Limit it sets         | Formula | Instagram widths      |
|-----------------|-----------------------|---------|-----------------------|
| Time            | How long the IDs last | 2^t ms  | 41 bits ≈ 69 years    |
| Shard / machine | Max number of shards  | 2^s     | 13 bits = 8192 shards |
| Sequence        | IDs per ms per shard  | 2^q     | 10 bits = 1024 per ms |

- More bits in one field = fewer in another (e.g. more shards, but fewer IDs per ms).
- **Sanity check (Payments):** ~20K writes/s at peak ≈ 20 per ms for the whole system, against 1024 per ms on **each** shard.
- **Risk:** the layout and custom epoch are **fixed forever**: changing them makes old IDs decode to the wrong shard.

**When:**
- One database → auto-increment is fine.
- Many servers, and the ID is not used for routing → UUIDv7 / ULID (time-ordered UUIDs, 16 bytes).
- Sharded, and callers often hold **only** the ID → Instagram-style.
- Random UUIDs already in production → keep them + an ID → shard lookup table (one extra hop).

See also: `Designs/Payments` (the txId embeds the logical shard of hash(payerId) → the NPCI callback routes by txId alone).

### 14.5 Encode: building a txId with the shard inside ⭐

Building a txId for a payment, Instagram-style:
1. Take the payer's userId (`payerId`) from the verified JWT, never from the request body.
2. `logicalShard = hash(payerId) % 8192`, with a **stable** hash (murmur3 / xxhash).
   - Sharding by payer keeps a user's payments and idempotency keys together, so `UNIQUE(payerId, idempotencyKey)` works.
3. `node = mapping[logicalShard]` (14.3).
4. `txId = (now_ms − customEpoch) << 23 | logicalShard << 10 | seq`
   - `<<` shifts each field above the ones below it (23 = 13 shard bits + 10 seq bits), and `|` joins them.
   - customEpoch = your launch time, so the 41 bits give the full ~69 years (counting from 1970 would waste ~55 of those years).
   - seq must be unique per (ms, shard), and per-instance counters would clash, so generate the ID **inside** the shard's PostgreSQL (`nextval(sequence) % 1024`).
5. `INSERT` on that node with `ON CONFLICT (payerId, idempotencyKey) DO NOTHING`.

Worked example:
```
userId u_42 → hash % 8192 = 5000 → mapping → node 3
time since epoch = 1,000,000,000,000 ms, seq = 7
txId = 1,000,000,000,000 << 23 | 5000 << 10 | 7 = 8388608000005120007
```

### 14.6 Decode: finding the shard from a txId ⭐

Later calls hold **only** the txId (a status poll, the NPCI callback with no JWT), so the shard must come from the ID.

**Rule:** to read a field, shift right by the number of bits **below** it, then AND with (2^(field width) − 1), which keeps only that field's bits.
```
shard = (txId >> 10) & 8191   → 5000 → mapping[5000] → node 3
                                (8191 = 2^13 − 1, the 13 shard bits)
seq   = txId & 1023           → 7
time  = txId >> 23
```

### 14.7 Sharding cons and fixes

1. **Hot shard:** a low-cardinality key (country) or a celebrity user. **Fix:** a high-cardinality key; write-sharding (suffix "user:123#1", "#2"); split the shard.
2. **Cross-shard queries:** the query has no shard key → it hits every shard (scatter-gather). **Fix:** shard key = the main access pattern; pre-aggregate; a global index.
3. **Cross-shard transactions:** one transaction spans shards → no single-node ACID. **Fix:** 2PC (strong, blocking, section 16) or Saga (compensating steps, eventual).
4. **Resharding:** hash % N changes when N changes → a huge data shuffle. **Fix:** consistent hashing (14.2) or logical shards (14.3); move shard by shard, live.
5. **Operational complexity:** routing, the shard map, more moving parts. **Fix:** managed stores (DynamoDB auto-partitions) or a sharding proxy (Vitess).

**Interview one-liner (section 14):** "Shard only when writes or storage outgrow one leader. Hash the shard key into a fixed number of logical shards, map them to nodes with a table, and embed the logical shard in Snowflake-style IDs, so any ID routes to its shard."

---

## 15. Combining replication + sharding

Real systems shard first, then replicate each shard across Availability Zones (AZs):
```
Shard 1 = Leader + 2 Followers (across AZs)
Shard 2 = Leader + 2 Followers (across AZs)
+ Cache (Redis) in front
```

**Gives:** write scale (shards) + read scale (replicas + cache) + HA + storage.

When to add which (rough thresholds):

| Signal                            | Do                             |
|-----------------------------------|--------------------------------|
| Reads > ~10k/sec (past the cache) | Add replicas                   |
| Writes > ~5k/sec                  | Shard                          |
| Data > ~2 TB                      | Shard                          |
| HA / durability needed            | Replicate (regardless of load) |

- Reads have no fsync, so they scale with cache + replicas instead of sharding → a higher threshold.
- SQL reads on one node: HDD ~100–500/sec, SSD ~10k–50k/sec.

**Interview one-liner:** "Shard by hashing the key; replicate each shard with a leader + 2 followers across AZs. Reads hit the cache, then followers; writes go to the shard leader with semi-sync."

---

## 16. Two-phase commit (2PC)

**What:** a protocol for atomicity across multiple DBs: all commit or all abort.

Two phases:
```
Phase 1, prepare:
  1. The coordinator asks every DB to PREPARE
  2. Each DB executes, locks, writes its WAL, votes YES / NO
Phase 2, commit or abort:
  3. All YES → COMMIT; any NO → ABORT
  4. Each DB applies the decision and sends ACK
```

**Blocking problem (2PC's weakness):** the coordinator crashes after PREPARE → participants are stuck holding locks, waiting forever. They can't decide alone (they don't know if the other participant voted yes or no).

2PC vs Saga:
- **2PC:** strong consistency, blocks on failure.
- **Saga:** compensating transactions, eventual consistency, no locking, high availability.

**Use for:** short transactions where strong consistency is needed.

**Avoid for:** microservices, long transactions, or when high availability is critical → use a Saga.

---

## 17. CDC (change data capture) ⭐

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

## 18. Search at scale (Elasticsearch + CQRS): see `ElasticSearch.md`

Covered in `ElasticSearch.md`, from the inverted index to CQRS.

---

## 19. Trace a request (ties sections 2, 13, 17, 18 together)

Example: a user updates their profile photo on a social app.
1. The client calls the app server, which runs `UPDATE users SET photo_url=... WHERE id=42`.
2. **Write path (sections 1–2, ACID + WAL):** Postgres writes the WAL → fsync → COMMIT OK → the app returns 200.
3. **Replication (section 13):** the WAL is streamed to read replicas. During the lag, a read can show the old photo (read-your-own-writes).
4. **CDC (section 17):** Debezium tails the same WAL → publishes a before / after event to Kafka.
5. **Downstream consumers** (section 18 → `ElasticSearch.md`, CQRS) read from Kafka in parallel:
   - **Cache invalidation:** delete the Redis key for user:42.
   - **Search index sync:** update the user's document in Elasticsearch.
   - **Audit log:** append the change to an audit table.
6. **Read path:** Redis → on a miss, a replica (section 13) → then the primary. Search queries hit Elasticsearch, never the primary.

**Why this matters:** one WAL write feeds two independent consumers: replication (HA, read scale) and CDC (sync to other systems).

---

## 20. Geohash: storing and searching location data in a B-tree

**Problem:** lat / lng is 2D. A normal B-tree index only sorts **one** dimension. Indexing lat alone or lng alone can't answer "find nearby points": two points close in real space can be far apart numerically (and lng wraps at ±180°).

**Geohash's trick:** squash 2D (lat, lng) into **one** sortable string, so that "close in string prefix" ≈ "close in real space". Once it's a string, it can live in an ordinary B-tree index: no special geospatial index is needed.

### 20.1 How a geohash is calculated

Step 1, binary search each dimension on its own (lng -180..180, lat -90..90): right half → bit 1, left half → bit 0, repeat on that half. For lng = 5.6:
```
(-180,180) → right half → bit 1 → range now (0,180)
(0,180)    → left half  → bit 0 → range now (0,90)
(0,90)     → left half  → bit 0 → range now (0,45)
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

### 20.2 How existing B-trees store and search geohashes

A B-tree sorts strings, and sort order on a geohash = spatial locality, so:
1. Store the geohash as an indexed column (or as a sort key in DynamoDB).
2. "Find nearby" is a **prefix range scan** (section 4: the leaf nodes are linked).
3. For the boundary problem, scan the point's cell **and** its 8 neighbours, then filter by real (Haversine) distance. Redis GEORADIUS does this (sorted set, score = 52-bit geohash).

The SQL for steps 1 and 2:
```sql
CREATE TABLE places (id INT, lat FLOAT, lng FLOAT, geohash VARCHAR(12));
CREATE INDEX idx_geohash ON places(geohash);   -- plain B-tree index

-- all points inside the same ~5km cell as geohash "9q8yy"
SELECT * FROM places WHERE geohash LIKE '9q8yy%';
-- equivalent range form (what the B-tree actually walks):
SELECT * FROM places WHERE geohash >= '9q8yy' AND geohash < '9q8yz';
```

**Interview one-liner:** "Geohash turns a 2D problem into a 1D string-prefix problem, so any database's existing B-tree index can index location data: no new data structure required."

**Quadtree:** splits space into 4 quadrants only where points are dense. Better for uneven data and nearest-neighbour queries, but it needs its own tree instead of a B-tree.

See also: the full geohash + quadtree + PostGIS + Redis GEO deep dive in `Designs/Uber/Uber-notes.txt`.
