# Problem Category Notes (System Design interviews)

## Table of contents

- [Which category is this prompt?](#which-category-is-this-prompt)
- [1. Feed / timeline / social graph systems](#1-feed--timeline--social-graph-systems)
- [2. Real-time messaging / chat systems](#2-real-time-messaging--chat-systems)
- [3. Media storage / streaming / delivery systems](#3-media-storage--streaming--delivery-systems)
- [4. Distributed storage / key-value / caching layer systems](#4-distributed-storage--key-value--caching-layer-systems)
- [5. Search / indexing systems](#5-search--indexing-systems)
- [6. Rate limiters / traffic control systems](#6-rate-limiters--traffic-control-systems)
- [7. Ride-sharing / location-based systems](#7-ride-sharing--location-based-systems)
- [8. Notification systems](#8-notification-systems)
- [9. Payments / transactional systems](#9-payments--transactional-systems)
- [10. URL shorteners / ID generation systems](#10-url-shorteners--id-generation-systems)
- [11. Related notes](#11-related-notes)

---

**Abbreviations**
- **CDN:** content delivery network

---

## Which category is this prompt?

**Note:** there is no single universally agreed number of categories across prep resources (different sources propose 4, 5 or 10 buckets). What is consistent is the same recurring dozen-ish underlying **problem shapes**, just sliced differently. The 10 below are a working synthesis: useful for recognizing which techniques to reach for, not a rigid taxonomy to memorize as gospel.

Recognize the **category** a prompt belongs to before designing. "Design Instagram" and "Design Twitter's timeline" are the **same** category (feed / timeline) even though the app names differ; the same core techniques apply to both.

The `#` column is the section below:

| Prompt                                  | #  | Category                        | My design notes               |
|-----------------------------------------|----|---------------------------------|-------------------------------|
| "Design Instagram / Twitter feed"       | 1  | Feed / timeline                 | `Designs/Facebook-Instagram/` |
| "Design WhatsApp / Slack"               | 2  | Messaging                       | `Designs/WhatsApp/`           |
| "Design YouTube / Netflix"              | 3  | Media storage / streaming       | `Designs/YouTube/`            |
| "Design Redis / a distributed cache"    | 4  | Distributed storage / key-value | —                             |
| "Design a search engine / autocomplete" | 5  | Search / indexing               | —                             |
| "Design an API rate limiter"            | 6  | Rate limiting                   | `Designs/Rate-Limiter/`       |
| "Design Uber / food delivery"           | 7  | Ride-sharing / location         | `Designs/Uber/`               |
| "Design a notification system"          | 8  | Notifications                   | —                             |
| "Design a payment / banking system"     | 9  | Payments / transactional        | `Designs/Payments/`           |
| "Design bit.ly / a URL shortener"       | 10 | URL shortener / ID generation   | —                             |

---

## 1. Feed / timeline / social graph systems

- **Examples:** Instagram, Twitter/X, Facebook News Feed.
- **Core techniques:** fan-out-on-write (push) vs fan-out-on-read (pull), the celebrity / hot-key problem, feed ranking, follower-graph sharding, precomputed per-user feed caches.
- **See also:** the feed-generation deep dive in `Designs/Facebook-Instagram/Feed-notes.txt` (sections 3–8).

---

## 2. Real-time messaging / chat systems

- **Examples:** WhatsApp, Slack, Discord.
- **Core techniques:** WebSocket connection management, the connection registry (user_id -> server_id) + pub/sub for cross-server message routing, delivery guarantees (at-most / at-least / exactly-once), offline message queuing.
- **See also:** WebSockets in section 10.3 of `networking.md`; the WhatsApp design in `Designs/WhatsApp/whatsapp-notes.txt`.

---

## 3. Media storage / streaming / delivery systems

- **Examples:** YouTube, Netflix, Spotify.
- **Core techniques:** blob / object storage, CDN (content delivery network) edge caching (section 9 of `networking.md`), video transcoding / chunking into segments, adaptive bitrate streaming, storage tiering (hot vs cold).
- **See also:** `Designs/YouTube/youtube-concepts.txt`.

---

## 4. Distributed storage / key-value / caching layer systems

- **Examples:** designing a key-value store itself, a distributed file system, a Redis / Memcached-style cache **as** the system (not just a component of another design).
- **Core techniques:** consistent hashing / hash slots (Redis Cluster, sections 2–6 of `Redis_Cache.md`), replication, quorum-based consensus, partitioning strategies, eviction policies (least recently used / least frequently used), CAP theorem (consistency, availability, partition tolerance) trade-offs.

---

## 5. Search / indexing systems

- **Examples:** search autocomplete, full-text search engines, product search.
- **Core techniques:** inverted indexes, ranking / relevance scoring, sharding an index, handling fuzzy / typo-tolerant queries.
- **See also:** `ElasticSearch.md`.

---

## 6. Rate limiters / traffic control systems

- **Examples:** API rate limiting, quota enforcement, abuse / bot protection.
- **Core techniques:** token bucket / sliding window / fixed window algorithms, distributed rate limiting (a shared counter across servers: the same coordination problem as the distributed lock in section 7.4 of `Redis_Cache.md`).
- **See also:** `Designs/Rate-Limiter/` (algorithms, design, discussion notes).

---

## 7. Ride-sharing / location-based systems

- **Examples:** Uber, Lyft, food delivery matching.
- **Core techniques:** geospatial indexing (geohashing, quad-trees), proximity matching, real-time location updates (a WebSocket / streaming use case layered on top of geospatial queries).
- **See also:** `Designs/Uber/Uber-notes.txt` (geohash, quadtree, PostGIS, Redis GEO).

---

## 8. Notification systems

- **Examples:** push notifications at scale (app notifications, email / SMS alerts).
- **Core techniques:** fan-out to many devices (related to, but distinct from, feed fan-out: delivery is push-only, with no read-time merge), retry / delivery guarantees, batching, per-user notification preferences / throttling.

---

## 9. Payments / transactional systems

- **Examples:** payment processing, banking transfers, order checkout.
- **Core techniques:** idempotency keys (section 8.2 of `networking.md`, "Making POST idempotent"), distributed transactions, double-entry ledgers, strict consistency over availability (the opposite trade-off from most other categories here).
- **See also:** `Designs/Payments/Payments-notes.txt`.

---

## 10. URL shorteners / ID generation systems

- **Examples:** bit.ly-style shorteners, distributed unique ID generation.
- **Core techniques:** base62 encoding (section 4 of `numbers.md`), Snowflake-style distributed ID generation (section 14.4 of `databases.md`), read-heavy caching (CDN: section 9 of `networking.md`; cache stampede: section 9.7 of `Redis_Cache.md`), collision avoidance.

---

## 11. Related notes

- [`networking.md`](networking.md): HTTP, API styles, CDN, real-time communication, load balancers
- [`Redis_Cache.md`](Redis_Cache.md): Redis and caching
- [`databases.md`](databases.md): replication, sharding, distributed IDs, CDC
- [`ElasticSearch.md`](ElasticSearch.md): search and indexing
- [`numbers.md`](numbers.md): capacity estimation and base62
