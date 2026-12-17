# Elasticsearch Notes (System Design interviews)

## Table of contents

- [Cheat sheet](#cheat-sheet)
- [1. What Elasticsearch is](#1-what-elasticsearch-is)
- [2. Inverted index ⭐](#2-inverted-index-)
- [3. Usage](#3-usage)
- [4. How text becomes searchable: analysis](#4-how-text-becomes-searchable-analysis)
	- [4.1 text vs keyword fields: a common interview point ⭐](#41-text-vs-keyword-fields-a-common-interview-point-)
	- [4.2 Built-in analyzers](#42-built-in-analyzers)
- [5. Relevance score: BM25](#5-relevance-score-bm25)
- [6. A sample search request](#6-a-sample-search-request)
- [7. Real-world flow (YouTube video search)](#7-real-world-flow-youtube-video-search)
- [8. SDE2 topics ⭐](#8-sde2-topics-)
- [9. CQRS (Command Query Responsibility Segregation) ⭐](#9-cqrs-command-query-responsibility-segregation-)
- [10. Vector search and hybrid search](#10-vector-search-and-hybrid-search)
- [11. Related notes](#11-related-notes)

---

**Abbreviations**
- **CDC:** change data capture
- **CQRS:** Command Query Responsibility Segregation
- **DLQ:** dead-letter queue

---

## Cheat sheet

- Elasticsearch = open-source search engine on Lucene (AWS: OpenSearch). A **secondary** store: the DB stays the source of truth (section 1).
- Document = one JSON record (like a row). Index = container of one kind of document (like a table) (section 1).
- Inverted index = token → docs that contain it → no scan; "vegan AND pizza" = intersect two lists (section 2).
- Analyzer (char filters → tokenizer → token filters) runs at index time **and** at query time, so "Running" matches "run" (section 4).
- text = analyzed, for word search · keyword = stored as-is, for exact filters / aggregations / sorting (section 4).
- Relevance = BM25: frequent in the doc, rare across docs, short field → higher score (section 5).
- Vector search: a `dense_vector` field with an HNSW index (from Lucene), kNN plus BM25 in one query. You still create the embeddings (section 10).
- Query = must (scored text match) + filter (yes/no, cached, no score) + size (section 6).
- Sync: DB → CDC (change data capture) → Kafka → indexer (idempotent upserts, version check, DLQ (dead-letter queue), backfill). Eventually consistent (~1 s) (section 8).
- Mapping change = reindex into v2 + switch an alias → zero downtime. Deep paging → search_after (section 8).
- CQRS = writes to a normalized write model (Postgres), reads from read models (Elasticsearch / Redis) (section 9).
- **Avoid for:** primary storage, transactions, joins, read-your-own-write, small data (Postgres full-text is enough) (section 8).

---

## 1. What Elasticsearch is

An open-source, distributed **search engine** (made by the company Elastic), built on Apache Lucene.
- You send it JSON documents and search them over a REST API.
- It is software you run, **not** an AWS product. AWS's managed version is Amazon OpenSearch Service (a fork of Elasticsearch 7.10); the concepts and most APIs are the same.
- It is a **secondary** store: a fast, searchable **copy** of data whose source of truth lives elsewhere (Postgres / DynamoDB).
- **Lucene** is the Java search library that does the work on one machine: the inverted index, BM25 and HNSW. It has no cluster and no API.
- **Elasticsearch** is the distributed server around Lucene: a REST API, nodes, shards and replicas. Each shard is one Lucene index. Solr is another server built on Lucene.
- **Owners:** Elasticsearch is made by the company Elastic and sold as Elastic Cloud. OpenSearch is the fork started by AWS, now run under the Linux Foundation. Lucene belongs to the Apache Software Foundation.

**Input = JSON documents only:**
- You send each record as a JSON document over HTTP (one at a time, or many at once with the `_bulk` API).
- Anything else (DB rows, CSV, logs, PDFs) is first converted to JSON (by your indexer service, Logstash, or an ingest pipeline) and then sent to Elasticsearch.

Key terms used throughout these notes:
- **Document:** one JSON record, e.g. one video { id, title, tags, views, ... } (like a row).
- **Index:** the container where you keep one kind of document. It plays the same role as a table in a database.
- **Inverted index:** the lookup structure Elasticsearch builds inside an index: token → documents that contain it ("cat" → [doc 12, doc 87]) (section 2).
  - **Risk of confusion:** "index" alone = the collection of documents; "inverted index" = the token → docs lookup.
- **Token:** one searchable unit (usually a word) produced from text by the analyzer. "The Running Cats!" → tokens [run, cat] (section 4). Tokens are what the inverted index stores.

Index examples:
```
index "videos"          → holds every video document   { id, title, tags, views, ... }
index "products"        → holds every product document { id, name, brand, price, ... }
index "logs-2026-10-24" → holds that day's log lines
```

- You create the index once, give it a name, and add documents to it: `PUT /videos/_doc/42 { ...json... }`.
- You search inside one index (or several): `GET /videos/_search`.

---

## 2. Inverted index ⭐

Normal vs inverted:
```
Normal index: row → values     ("doc1" → "vegan, pizza, healthy")
Inverted:     term → docs      ("vegan" → [doc1, doc2], "pizza" → [doc1, doc3])

Query "vegan AND pizza" → intersect [doc1,doc2] ∩ [doc1,doc3] → [doc1]
```

- No scan: jump straight to the matching docs.

---

## 3. Usage

- **Full-text search:** searching **inside** text for words, not exact matches.
  - Example: searching "red running shoes" finds a product titled "Men's Running Shoe — Red", even though the words, their order and the plural differ.
  - Why it works: **analysis**. The text is lowercased, split into words, and stemmed ("shoes" → "shoe") both when it is indexed and when it is searched.
  - A normal DB `WHERE title = '…'` or `LIKE '%red%'` is either too strict (exact match) or too slow (scans every row) for this.
- **Multi-attribute filters:** narrowing results by **several** fields at once, usually together with a text search.
  - Example (e-commerce): "running shoes" + brand = Nike + price 2,000–5,000 + size 9 + rating ≥ 4.
  - Elasticsearch applies many such filters quickly, and can also return **counts** for the filter sidebar ("Nike (120), Adidas (95)"). These are called **facets / aggregations**.
- **Autocomplete:** suggestions while the user types: "iph" → "iphone 15", "iphone case". Matches by prefix, fast enough to run on every keystroke.
- **Log analytics (ELK):** search + chart huge volumes of app logs.
  - ELK = Elasticsearch (stores + indexes) + Logstash (collects + parses logs from servers) + Kibana (web UI for search and dashboards).
  - E.g. "all ERROR logs from the payment service in the last 15 min containing 'timeout'".

Real examples: GitHub (code search), Wikipedia, Uber, Tinder, Shopify.

---

## 4. How text becomes searchable: analysis

An **analyzer** turns raw text into **tokens** (the words stored in the inverted index). It runs **twice**: when a document is indexed, and again on the search query.

The 3 stages of an analyzer:
1. **Character filters:** clean the raw text first (e.g. strip HTML "<b>Red</b>" → "Red", map "&" → "and").
2. **Tokenizer:** split the text into tokens (words), usually on spaces and punctuation.
3. **Token filters:** change each token:
```
lowercase    "Running" → "running"
stop words   drop "the", "a", "is"
stemming     "running" → "run", "cats" → "cat"
synonyms     "tv" also matches "television"   (optional)
```

Example:
```
"The Running Cats!"
  → tokenizer   [The, Running, Cats]
  → lowercase   [the, running, cats]
  → stop words  [running, cats]
  → stemming    [run, cat]          ← these tokens go into the inverted index
```

Why the **same** analyzer runs on both sides:
- The query "cat running" → [cat, run] → matches the stored tokens [run, cat].
- If the query were not analyzed, "Running" would never match the stored "run".

### 4.1 text vs keyword fields: a common interview point ⭐

Use case: every field you index is used in one of two ways:
- People **search** it by words → titles, descriptions, comments → `text`.
- You **filter / count / sort** by exact value → IDs, brand, status, tags, category → `keyword`.

Definition: the field's type (set in the index **mapping**) decides whether the analyzer runs:
- `text` → **analyzed**: lowercased, split into words, stemmed. That is how "running" matches "run".
- `keyword` → **not analyzed**: the whole value is stored as-is as **one** token (case kept, never split). Searching it = exact comparison of the whole value, like SQL `WHERE brand = 'Nike Air'`.

Example document: `{ "title": "Nike Running Shoes", "brand": "Nike Air", "status": "PAID" }`

| Field  | Type            | Stored tokens                                |
|--------|-----------------|----------------------------------------------|
| title  | text (analyzed) | nike, run, shoe (lowercased, split, stemmed) |
| brand  | keyword (as-is) | "Nike Air" (one token, case kept, not split) |
| status | keyword (as-is) | "PAID"                                       |

What each search matches:
```
title  search "running shoe" → analyzed to [run, shoe]         → MATCH
brand  = "Nike Air"                                            → MATCH
brand  = "nike air"                                            → NO match (case differs)
brand  = "Nike"                                                → NO match (stored token is the whole "Nike Air")
```

Why keyword matters:
- **Exact filters:** "brand is Nike Air", "status is PAID". You want exactly that value, not "anything containing the word nike".
- **Aggregations:** sidebar counts "Nike Air (120)". If brand were text you'd get counts for "nike" and "air" separately.
- **Sorting:** needs the whole value; you can't sort by a list of chopped-up tokens.

- **One field can be both (multi-field):** title (text → search) + title.keyword (keyword → sort / exact match).
- **Case-insensitive exact match:** give the keyword field a **normalizer** (e.g. lowercase) → "Nike Air" is stored as "nike air" → a filter for "NIKE AIR" matches; it is still one token.

### 4.2 Built-in analyzers

- `standard` → the default: tokenizer + lowercase.
- `english` → also removes English stop words and applies stemming.

- Changing the analyzer changes the stored tokens → needs a **reindex** (section 8, point 4).

---

## 5. Relevance score: BM25

BM25 is an improved TF-IDF (term frequency–inverse document frequency). A document ranks higher when:
- the term appears often in it (term frequency),
- the term is **rare** across all documents (rare words matter more than common ones like "video"),
- the match is in a **short** field (a title match beats a match buried in a long description).

Business signals (views, recency, personalization) are mixed in with a custom scoring function (`function_score`) or a machine-learning re-ranker.

- **Postgres full-text search** ranks with `ts_rank`, the same idea with a different formula. True BM25 in Postgres needs an extension.
- **In RAG,** BM25 is the keyword half of hybrid search (section 9.1 of `AI_Integration.md`).

---

## 6. A sample search request

The JSON body a search API sends to Elasticsearch for "funny cat videos in English, up to 10 minutes long, top 20 results":
```
GET /videos/_search
{ "query": { "bool": {
      "must":   [ { "match": { "title": "funny cat" } } ],
      "filter": [ { "term": { "language": "en" } }, { "range": { "duration": { "lte": 600 } } } ] } },
  "size": 20 }
```

It shows the three pieces of a typical search query:
```
"must":   match "title": "funny cat"   → text search on an analyzed field; results get a relevance score
"filter": term  "language": "en"       → exact match on a keyword field; yes/no, no score
          range "duration" ≤ 600       → numeric range; yes/no, no score
"size": 20                             → return the top 20
```

---

## 7. Real-world flow (YouTube video search)

- Upload service → DB (source of truth) → CDC / Kafka (section 17 of `databases.md`) → indexer → Elasticsearch index "videos" { id, title, tags, transcript, channel, views, uploaded_at, language }.
- User searches "funny cat" → Search API → Elasticsearch query → ranked IDs (+ a few fields) → load full details from the DB / cache → results page.
- Index only **searchable** fields (text, tags, filters, ranking signals), never the video bytes (those live in S3: section 11 of `databases.md`).

---

## 8. SDE2 topics ⭐

1. **Not a primary DB:** no transactions, no joins (denormalize into the document), and it must be rebuildable from the source of truth.
2. **Eventual consistency:** a new document becomes searchable after the refresh (default ~1 s), and the DB → Kafka → indexer path adds more lag. For "read my own write", read the DB.
3. **Keeping it in sync:** idempotent upserts keyed by doc id; carry a version / updated_at so an **old** event cannot overwrite a newer one; failed events → retry + DLQ; a periodic backfill repairs drift.
4. **Mapping / analyzer changes need a reindex:** build index v2, copy the data, then switch an **alias** (videos → videos_v2) → zero downtime.
5. **Sharding:** choose the primary shard count up front.
   - Common guidance ~10-50 GB per shard; too many tiny shards waste memory; one hot shard slows every query.
   - For logs, use one index per day / size (rollover) so old data is dropped by deleting whole indices.
6. **Deep pagination:** from + size = 10,000+ makes every shard sort that many hits (the default limit is 10,000) → use `search_after` (a cursor) for "next page", or scroll for exports.
7. **Autocomplete** = edge n-grams or the completion suggester. **Typo tolerance** = fuzzy matching.
8. **Cluster health:** green = all shards allocated | yellow = some replicas missing | red = a primary shard missing. Run 3 dedicated master-eligible nodes so a quorum exists (avoids split brain).
9. **Resources:** memory and disk hungry. Keep the JVM heap under ~31 GB and leave the rest of RAM to the OS file cache. Scale by adding nodes (and replicas for reads).
10. **Avoid for:** small data or a minor search feature → Postgres full-text search (tsvector); lookup by ID → DB / Redis; analytics over huge data → a warehouse. Meaning-based search is possible too (section 10).

---

## 9. CQRS (Command Query Responsibility Segregation) ⭐

**Why this is here:** the Elasticsearch setup in these notes (write to Postgres → sync → search from Elasticsearch) **is** the CQRS pattern. Interviewers often say "use CQRS" for exactly this design.

**Use case, the problem it solves:** one database model is rarely good at both jobs:
- **Writes** need correctness: transactions, constraints, normalized tables (videos, channels, tags joined by IDs).
- **Reads** need speed and flexible queries: full-text search, filters, one ready-made document per result, no joins.
- Tuning one DB for both makes it worse at each, and heavy search queries slow down the DB that handles your writes.

**Definition:** CQRS = Command Query Responsibility Segregation. Separate:
- **Commands** (writes: create / update / delete) → a **write model**: normalized, transactional source of truth (Postgres).
- **Queries** (reads) → one or more **read models**: copies of the data reshaped for fast reading (Elasticsearch for search, Redis for hot lookups).
- The read model is kept up to date **from** the write model, usually through change events (CDC → Kafka: section 17 of `databases.md`).

Example, video search:
```
WRITE: creator uploads / edits a video → INSERT / UPDATE in Postgres (videos, channels, tags tables)
SYNC:  Postgres WAL → Debezium (CDC) → Kafka → indexer builds ONE flat document per video
       { id, title, channel_name, tags, views, ... } → Elasticsearch
READ:  user searches "funny cat" → query Elasticsearch only (no joins, no load on Postgres)
```

**Risk, the trade-off: eventual consistency.** The read side lags the write side a little (usually ~1 s).
- Fine for search, feeds, dashboards.
- **Not** fine for reads that must show a write immediately ("my balance after I paid", "my profile right after I edited it") → read those from the write side (Postgres).

Clarifications:
- CQRS does not **require** two different databases: it can be separate read / write models inside one system. Postgres + Elasticsearch is just the most common large-scale form.
- It is often mentioned with **event sourcing** (storing every change as an event), but you don't need both.

---

## 10. Vector search and hybrid search

RAG needs keyword search and vector search together, and Elasticsearch can do both. The design choice is in section 9.4 of `AI_Integration.md`.

- **Vector field:** a `dense_vector` field holds one embedding per document, and a kNN query returns the nearest ones. The index is HNSW, from Lucene (section 8.3 of `AI_Integration.md`).
- **Embeddings come from outside:** Elasticsearch does not create them. The indexing worker calls the embedding model and writes the vector. Newer versions can call a model through a built-in inference feature, but the model is still a separate service.
- **One chunk, three kinds of field:** `text` (analyzed, for BM25), `dense_vector` (for kNN) and `keyword` metadata such as `user_id` (an exact filter, section 4.1).
- **Hybrid query:** run BM25 and kNN in one request and merge by rank fusion. Recent versions have this built in.
- **Filters:** a filter given inside the kNN query is applied during the search, not after it, so the post-filter trap does not apply (section 8.4 of `AI_Integration.md`).
- **Same limits as before:** a new chunk is searchable after the refresh (about 1 second), a delete must reach the index, and it stays a secondary store (section 8).
- **OpenSearch** has the same features through its k-NN feature (section 11 of `AWS_Basics.md`).

---

## 11. Related notes

- [`databases.md`](databases.md): CDC (section 17) and how one write reaches the search index (section 18)
- [`AI_Integration.md`](AI_Integration.md): RAG, where keyword and vector search meet (section 9)
