# Numbers and Capacity Estimation Notes (System Design interviews)

## Table of contents

- [1. Number scale (zeros)](#1-number-scale-zeros)
- [2. Data sizes](#2-data-sizes)
- [3. Typical field sizes (for "bytes per record")](#3-typical-field-sizes-for-bytes-per-record)
- [4. Time and peak constants](#4-time-and-peak-constants)
- [5. Per-resource capacity (what one unit handles)](#5-per-resource-capacity-what-one-unit-handles)
- [6. Estimation recipe, in order ⭐](#6-estimation-recipe-in-order-)
- [7. The two formulas that tie it together](#7-the-two-formulas-that-tie-it-together)
- [8. Latency numbers (order of magnitude) ⭐](#8-latency-numbers-order-of-magnitude-)
- [9. Decision rules: load → architecture ⭐](#9-decision-rules-load--architecture-)
- [10. Worked example (bit.ly style, fill in the blanks)](#10-worked-example-bitly-style-fill-in-the-blanks)
- [11. Throughput, latency, bandwidth and Little's Law](#11-throughput-latency-bandwidth-and-littles-law)
- [12. Related notes](#12-related-notes)

---

**Abbreviations**
- **CDN:** content delivery network
- **QPS:** queries per second
- **RCU:** read capacity unit (DynamoDB)
- **RPS:** requests per second
- **WCU:** write capacity unit (DynamoDB)

---

## 1. Number scale (zeros)

| Name     | Number            | Power | Zeros    |
|----------|-------------------|-------|----------|
| Thousand | 1,000             | 10^3  | 3 zeros  |
| Million  | 1,000,000         | 10^6  | 6 zeros  |
| Billion  | 1,000,000,000     | 10^9  | 9 zeros  |
| Trillion | 1,000,000,000,000 | 10^12 | 12 zeros |

- Pattern: each step up = +3 zeros (×1000). Million → billion → trillion = 6 → 9 → 12.

---

## 2. Data sizes

| Unit          | Size                                                  |
|---------------|-------------------------------------------------------|
| bit           | smallest unit (0 or 1)                                |
| byte          | 8 bits                                                |
| 1 char        | 1 byte (ASCII; UTF-8 = 1–4 B, use 1 B for estimation) |
| string        | N chars ≈ N bytes                                     |
| KB (kilobyte) | 1,000 bytes = 10^3 B                                  |
| MB (megabyte) | 1,000 KB = 10^6 B                                     |
| GB (gigabyte) | 1,000 MB = 10^9 B                                     |
| TB (terabyte) | 1,000 GB = 10^12 B                                    |
| PB (petabyte) | 1,000 TB = 10^15 B                                    |

- Technically 1 KB = 1024 B, but use 1000 for back-of-envelope math (clean 10^x).

---

## 3. Typical field sizes (for "bytes per record")

| Field               | Size                                            |
|---------------------|-------------------------------------------------|
| int                 | 4 bytes                                         |
| long / timestamp    | 8 bytes                                         |
| UUID                | 16 bytes (or 36 chars if stored as a string)    |
| 1 DB row + metadata | ≈ 0.5–1 KB (a good default per-record estimate) |
| short URL code      | 7 bytes                                         |

---

## 4. Time and peak constants

| Constant | Value               | Use                            |
|----------|---------------------|--------------------------------|
| 1 day    | ≈ 86,400 s ≈ 10^5 s | per-day ÷ 100,000 = per-second |
| Peak     | ≈ 2 × average       |                                |
| base62^7 | ≈ 3.5 trillion      | short codes / IDs              |

> [!NOTE]
> **Q:** What does base62^7 actually mean?
>
> **A:** "Base62" describes the alphabet: how many distinct symbols each character position can be. Base62 uses:
> ```
> 0–9  (10 digits)  +  a–z  (26 lowercase)  +  A–Z  (26 uppercase)  =  62 symbols
> ```
>
> The "^7" is the length: 7 character positions. Each of the 7 positions can independently be any of the 62 symbols, so the total number of unique strings is:
> ```
> 62 × 62 × 62 × 62 × 62 × 62 × 62  =  62^7  ≈  3.5 trillion unique codes
> ```
>
> Example: 3,009 ("three thousand nine") in both bases. Base 10:
> ```
> 3009  =  3×10³ + 0×10² + 0×10¹ + 9×10⁰
>       =  3000  +   0    +   0   +   9
>       =  3009
> ```
>
> Base62 symbol values:
> ```
> 0–9  → values  0–9
> a–z  → values 10–35
> A–Z  → values 36–61
> ```
>
> Convert by repeated division by 62 (collect the remainders):
> ```
> 3009 ÷ 62 = 48  remainder 33
>   48 ÷ 62 =  0  remainder 48
> ```
>
> - Read the remainders bottom-up: 48, 33.
> - Map each value to its symbol: 48 → 'M' (A = 36, so 36 + 12 = 48 → M), and 33 → 'x' (a = 10, so 10 + 23 = 33 → x).
> - So 3009 in base62 = "Mx".
>
> Verify by decoding it back:
> ```
> "Mx" = M×62¹ + x×62⁰
>      = 48×62 + 33×1
>      = 2976  + 33
>      = 3009   ✓
> ```

---

## 5. Per-resource capacity (what one unit handles)

Size each tier against these:
- **App instance (4–8 vCPUs):** ~5k–10k RPS (requests per second; simple / cache-backed); ~hundreds RPS (CPU-heavy); network up to 10–25 Gbps on larger sizes.
- **Redis node:** ~100k ops/sec, <1 ms latency, up to ~hundreds of GB RAM.
- **SQL primary (Postgres):** ~few thousand writes/sec; reads scale via 5–15 read replicas.
- **DynamoDB:** ~infinite if keys are well spread; single-digit ms; 3,000 RCU (read capacity units) / 1,000 WCU (write capacity units) per partition (the hot-partition limit).

- DynamoDB units: RCU = 4 KB read/s, WCU = 1 KB write/s.

---

## 6. Estimation recipe, in order ⭐

Memorize orders of magnitude, not exact specs.

| # | Step          | How                                                            |
|---|---------------|----------------------------------------------------------------|
| 1 | QPS           | writes/sec = daily writes ÷ 10^5; reads/sec = writes × ratio   |
| 2 | Peak QPS      | × 2                                                            |
| 3 | Storage       | records × bytes/record × retention (years)                     |
| 4 | Bandwidth     | QPS × response size (bytes)                                    |
| 5 | Cache hot set | 20% of distinct daily items × bytes/item (80/20 rule)          |
| 6 | # instances   | peak RPS ÷ per-instance RPS, then +N for redundancy / headroom |
| 7 | DB decision   | writes > one primary? → shard. High reads? → cache + replicas  |
| 8 | Sanity check  | keep every tier < ~70% utilization; autoscale before the knee  |

---

## 7. The two formulas that tie it together

**Little's Law:** concurrent requests in flight = throughput (RPS) × latency (sec).
- Low latency → few connections. High latency → connection-pool exhaustion.

For example:
```
100k RPS × 1 ms   = 100 in flight       easy
100k RPS × 100 ms = 10,000 in flight    disaster
```

**Utilization:** latency stays flat until ~70–80% load, then explodes (the "knee"). So always leave headroom, and never run at 100%.

---

## 8. Latency numbers (order of magnitude) ⭐

| Operation                   | Latency     |
|-----------------------------|-------------|
| Memory reference            | ~100 ns     |
| SSD random read             | ~100 µs     |
| Round trip, same datacenter | ~0.5 ms     |
| Redis GET                   | <1 ms       |
| Indexed DB query            | ~1–10 ms    |
| Disk seek (HDD)             | ~10 ms      |
| Cross-continent round trip  | ~100–150 ms |

- Hierarchy: memory ≪ SSD ≪ network ≪ disk seek ≪ cross-region. This justifies **every** caching decision.
- Report p99, not the average. Tail latency = what users feel + what causes timeouts.

---

## 9. Decision rules: load → architecture ⭐

| Load                                 | Architecture                                                                      |
|--------------------------------------|-----------------------------------------------------------------------------------|
| Reads ≫ writes (e.g. 100:1)          | cache-first; CDN (content delivery network) for static content; DB barely touched |
| Writes > what 1 primary can take     | shard (hash key); replicate each shard                                            |
| Data > 1 machine (~TBs)              | shard (mandatory, not optional)                                                   |
| Need fast reads at scale             | cache (Redis) + read replicas                                                     |
| Need write scale + high availability | shard + leader-follower per shard                                                 |
| Latency-sensitive globally           | edge / CDN + regional replicas                                                    |

---

## 10. Worked example (bit.ly style, fill in the blanks)

Given: 100M writes/day, 100:1 read:write, 500 B/record, 5-year retention.

|             | Calculation                                 | Result                                          |
|-------------|---------------------------------------------|-------------------------------------------------|
| Writes      | 100M / 10^5 = 1k/s                          | peak ~2k/s                                      |
| Reads       | 1k × 100 = 100k/s                           | peak ~200k/s                                    |
| Storage     | 100M × 365 × 5 × 500 B ≈ 91 TB              | must shard                                      |
| Cache       | ~20M hot × 500 B ≈ 10 GB                    | 1 Redis node                                    |
| Instances   | 200k ÷ ~8k ≈ 25 + headroom                  | behind an Application Load Balancer + autoscale |
| DB          | 1k writes/s → 1 primary OK (shard for peak) | reads → cache + replicas                        |
| Code length | 62^7 ≈ 3.5T > 182B total URLs               | 7-char base62 code                              |

---

## 11. Throughput, latency, bandwidth and Little's Law

Three measures of a system that are easy to mix up, and the law that ties them together.

**Throughput:** work actually done per second: requests/sec, writes/sec, messages/sec. **Capacity** is the maximum throughput a server or system can reach. A server with a capacity of 3,000 req/sec running at 60% has a throughput of 1,800 req/sec.

**Latency:** the time for one request as the caller sees it, from sending to getting the answer: network, waiting in queues, and processing. Under load it grows even when the code is just as fast, because requests wait in line (the knee in section 7). Quote p99 (section 8).

**Bandwidth:** the maximum **data** per second a link or device can move, such as a 10 Gbit/sec network or a 125 MB/sec disk volume. Throughput counts requests, bandwidth counts bytes, and anything that moves data has a bandwidth:
- **Network:** an instance's network speed, and data leaving the cloud. Estimate it as QPS x response size (section 6, step 4).
- **Disk:** a database's storage volume has a MB/sec limit, and a limit on disk operations per second, which is its own throughput limit.
- A query that scans large tables can run out of disk bandwidth long before CPU.

Low throughput can still need high bandwidth:
```
1,000 req/sec x 1 MB per response = 1 GB/sec = 8 Gbit/sec      -> limited by bandwidth, not by requests
```

**Little's Law:** requests in flight = throughput x latency. It is how latency turns into the threads, connections or copies a system must hold at once:
```
3,000 req/sec x 0.1 s   = 300 requests in flight            -> threads or connections needed
200 events/sec x 0.5 s  = 100 Lambda copies running          (section 6.2 of AWS_Basics.md)
same throughput, latency doubles -> twice as many in flight  -> how a slow database exhausts a connection pool
```

- Rearranged, it gives capacity: a server that can hold 200 requests at once, at 0.1 s each, handles at most 200 / 0.1 = 2,000 req/sec.

> [!TIP]
> **Rule:** when latency rises, work in flight rises with it, and connection pools and Lambda concurrency are where it breaks first.

---

## 12. Related notes

- [`AWS_Basics.md`](AWS_Basics.md): Lambda concurrency (section 6.2)
- [`networking.md`](networking.md): where these numbers are used in a design
