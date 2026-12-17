# Networking and System Design Notes (System Design interviews)

## Table of contents

- [Cheat sheet](#cheat-sheet)
- [1. How to approach a system design problem](#1-how-to-approach-a-system-design-problem)
- [2. Requirements](#2-requirements)
- [3. Core entities](#3-core-entities)
- [4. OSI 7 layers (a quick refresher)](#4-osi-7-layers-a-quick-refresher)
- [5. URL structure](#5-url-structure)
- [6. DNS (Domain Name System)](#6-dns-domain-name-system)
- [7. HTTP headers and body](#7-http-headers-and-body)
- [8. API styles](#8-api-styles)
	- [8.1 REST (Representational State Transfer) ⭐](#81-rest-representational-state-transfer-)
	- [8.2 Making POST idempotent: getting idempotent behavior out of a non-idempotent method ⭐](#82-making-post-idempotent-getting-idempotent-behavior-out-of-a-non-idempotent-method-)
	- [8.3 GraphQL (created by Facebook, now Meta)](#83-graphql-created-by-facebook-now-meta)
	- [8.4 gRPC: Remote Procedure Call](#84-grpc-remote-procedure-call)
	- [8.5 REST vs GraphQL vs gRPC: quick contrast, lock this in ⭐](#85-rest-vs-graphql-vs-grpc-quick-contrast-lock-this-in-)
- [9. CDN (Content Delivery Network): HTTP caching at the network edge ⭐](#9-cdn-content-delivery-network-http-caching-at-the-network-edge-)
	- [9.1 What it is and the problem it solves](#91-what-it-is-and-the-problem-it-solves)
	- [9.2 Where it sits in the HLD: the first hop, in front of everything](#92-where-it-sits-in-the-hld-the-first-hop-in-front-of-everything)
	- [9.3 Do I host the CDN myself? Who keeps the mapping?](#93-do-i-host-the-cdn-myself-who-keeps-the-mapping)
	- [9.4 How a request reaches the CDN: plain DNS, nothing client-side](#94-how-a-request-reaches-the-cdn-plain-dns-nothing-client-side)
	- [9.5 The caching decision: what happens once a request lands at the edge](#95-the-caching-decision-what-happens-once-a-request-lands-at-the-edge)
	- [9.6 On a miss, does the CDN pass the request back to my app server? ⭐](#96-on-a-miss-does-the-cdn-pass-the-request-back-to-my-app-server-)
	- [9.7 How does the CDN know it already has a cached response for this API? ⭐](#97-how-does-the-cdn-know-it-already-has-a-cached-response-for-this-api-)
	- [9.8 What if the endpoint later returns a different response? ⭐](#98-what-if-the-endpoint-later-returns-a-different-response-)
	- [9.9 Which responses do we generally cache at a CDN? ⭐](#99-which-responses-do-we-generally-cache-at-a-cdn-)
	- [9.10 Advantages](#910-advantages)
	- [9.11 Failure cases](#911-failure-cases)
	- [9.12 When not to use it](#912-when-not-to-use-it)
- [10. Real-time communication](#10-real-time-communication)
	- [10.1 How this relates to API styles (section 8): two different axes](#101-how-this-relates-to-api-styles-section-8-two-different-axes)
	- [10.2 Server-Sent Events (SSE): real-time push communication](#102-server-sent-events-sse-real-time-push-communication)
	- [10.3 WebSockets](#103-websockets)
	- [10.4 Webhooks (server → server push over plain HTTP)](#104-webhooks-server--server-push-over-plain-http)
	- [10.5 Long polling vs SSE vs WebSocket: connection mechanics ⭐](#105-long-polling-vs-sse-vs-websocket-connection-mechanics-)
	- [10.6 WebRTC: peer-to-peer communication](#106-webrtc-peer-to-peer-communication)
	- [10.7 The decision rule (carry this into interviews) ⭐](#107-the-decision-rule-carry-this-into-interviews-)
- [11. Load balancers](#11-load-balancers)
	- [11.1 API gateway ⭐](#111-api-gateway-)
- [12. Related notes](#12-related-notes)

---

**Abbreviations**
- **CDN:** content delivery network
- **DNS:** Domain Name System
- **HLD:** high-level design
- **LB:** load balancer
- **OSI:** Open Systems Interconnection (the 7-layer network model)
- **RPC:** Remote Procedure Call
- **SFU:** selective forwarding unit
- **SSE:** Server-Sent Events
- **TLD:** top-level domain
- **TTL:** time to live (how long a cached copy stays valid)
- **UDP:** User Datagram Protocol (no delivery or ordering guarantees, no retransmission)

---

## Cheat sheet

- Interview flow: requirements (functional / non-functional, top 3) → entities → APIs → data model → HLD → deep dives (sections 1–3).
- HTTP message = start line + headers + blank line + optional body. HTTP/1.1 = Host header required + keep-alive by default (section 7).
- REST = resources + verbs. Safe = read-only (GET). Idempotent = repeat-safe (GET, PUT, DELETE). POST is neither (8.1).
- Idempotent POST = the client sends an Idempotency-Key; the server stores the result per key and replays it on retries (8.2).
- CDN = edge caches in front of the origin; cache by key + TTL; versioned URLs instead of invalidation; never per-user data (section 9).
- GraphQL = one endpoint, the client picks the shape (no over / under-fetching), but hard to cache (8.3).
- gRPC = protobuf (binary) + HTTP/2 (multiplexing, streaming) → fast internal service calls; poor browser support (8.4).
- Real-time: rare updates → polling / long polling · one-way push → SSE · two-way → WebSocket (stateful, sticky, pub/sub) (10.7).
- WebSocket = HTTP Upgrade → 101 Switching Protocols → frames both ways on the same TCP connection (10.3).
- A load balancer spreads traffic across identical servers; an API gateway adds routing, auth, rate limits, TLS, caching (section 11).

---

## 1. How to approach a system design problem

**Node:** one machine / server running a piece of your system. It can be physical or a cloud VM (an EC2 instance).
- "Database node" = one server running the database; "cache node" = one server running Redis; "app node" = one server running your application code.

Application types:
1. Data-heavy applications, like Instagram, WhatsApp graph.
2. Computation-intensive apps, like photo editing, video editing.

---

## 2. Requirements

**Functional requirements:** your "Users / Clients should be able to..." statements. These are the core features of your system and should be the first thing you discuss with your interviewer. E.g.:
- Users should be able to post tweets.
- Clients should be able to insert items.

**Non-functional requirements:** statements about the system qualities that are important to your users. These can be phrased as "The system should be able to..." or "The system should be..." statements. E.g.:
- The system should be highly available, prioritizing availability over consistency.
- The system should be able to scale to support 100M+ DAU (daily active users).

- **Keep your requirements targeted.** Many of these systems have hundreds of features, but it's your job to identify and prioritize the top 3.

---

## 3. Core entities

Next, take a moment to identify and list the core entities of your system. A useful question to ask yourself to help identify core entities:
1. Who are the actors in the system? Are they overlapping?

---

## 4. OSI 7 layers (a quick refresher)

The layers, top to bottom:
```
Layer 7 — Application    ← HTTP, REST, GraphQL, gRPC, SSE, WebSockets, DNS, FTP
Layer 6 — Presentation   ← encryption/encoding (TLS/SSL, protobuf serialization)
Layer 5 — Session        ← session management
Layer 4 — Transport      ← TCP, UDP   (ports, reliable delivery)
Layer 3 — Network        ← IP         (routing, IP addresses)
Layer 2 — Data Link      ← Ethernet, MAC, Wi-Fi
Layer 1 — Physical       ← cables, radio, electrical signals
```

---

## 5. URL structure

Example: `https://www.amazon.in/electronics/laptops?brand=dell&price=50000#reviews`

| Part                  | Meaning                                                   |
|-----------------------|-----------------------------------------------------------|
| https://              | Protocol / scheme: how to communicate with the server     |
| www                   | Subdomain                                                 |
| amazon                | Domain name: the main website identifier                  |
| .in                   | Top Level Domain (TLD) (DNS root: 13 root server names)   |
| /electronics/laptops  | Path                                                      |
| ?brand=dell&price=... | Query parameters                                          |
| #reviews              | Fragment (handled by the browser, not sent to the server) |

---

## 6. DNS (Domain Name System)

DNS turns website names into IP addresses, so you remember website names instead of IP addresses.

---

## 7. HTTP headers and body

Structure of every HTTP message:
```
START LINE
HEADERS   (key: value, one per line)
(blank line)
BODY      (optional)
```

- **Headers** = metadata **about** the message (who, what format, auth, caching).
- **Body** = the actual payload / data being sent (JSON, HTML, file bytes, etc.). GET / DELETE usually have no body; POST / PUT / PATCH usually do.

Required headers (very few actually are):
- **Host:** the **only** header the HTTP/1.1 spec strictly requires on every request. Needed because one IP / server can host multiple domains (virtual hosting): the server needs to know which site you want.
- **Content-Length** (or `Transfer-Encoding: chunked`): required whenever a body exists, so the receiver knows where the body ends.
- **Content-Type:** not spec-mandatory, but needed so the receiver knows how to parse the body.

Request example:
```
GET /api/users/42 HTTP/1.1         ← start line (method, path, version) — NOT a header

Host: api.example.com              ┐
Accept: application/json           │
Authorization: Bearer eyJhbGc...   ├─ ALL of these lines are HEADERS
User-Agent: Mozilla/5.0            │  (key: value, one per line, until the blank line)
Accept-Encoding: gzip, deflate     │
Connection: keep-alive             ┘

(empty body — GET usually has none)
```

Common GET request headers (reference table):

| Header                            | Purpose                                                                               |
|-----------------------------------|---------------------------------------------------------------------------------------|
| Host                              | Required by the HTTP/1.1 spec. Which domain you want (virtual hosting)                |
| Accept                            | What response format the client wants back (application/json, text/html)              |
| Authorization                     | Auth credentials (Bearer <token>, Basic <base64>)                                     |
| User-Agent                        | Identifies the client (browser / app / version)                                       |
| Accept-Encoding                   | Compression formats the client can decompress (gzip)                                  |
| Connection                        | keep-alive (default, reuse TCP) or close                                              |
| If-None-Match / If-Modified-Since | Conditional GET: caching validators; the server returns 304 Not Modified if unchanged |
| Cookie                            | Session / auth data stored client-side, sent back to the server                       |

Response example:
```
HTTP/1.1 200 OK                   ← status line (version, status code, reason)
Content-Type: application/json    ← headers
Content-Length: 128

{"id": 42, "name": "Ash"}         ← body (the actual data)
```

**HTTP/1.0 vs HTTP/1.1:**
- **HTTP/1.0:** no Host header required, no persistent connections → a new TCP handshake for **every** request (even for the same page's CSS / images).
- **HTTP/1.1:** Host header **required** (enables virtual hosting) + persistent connections (keep-alive) **by default** → one TCP connection reused for many requests → this is why HTTP/1.1 is still the baseline today.

**Connection header** (controls whether the TCP connection is kept or dropped):
- `Connection: keep-alive` → (the HTTP/1.1 default, usually omitted) reuse this same TCP connection for the next request instead of closing it.
- `Connection: close` → explicitly tells the other side to close the TCP connection after this response (opt **out** of the 1.1 default).
- `Connection: Upgrade` → paired with the Upgrade header (below): tells the server "I want to switch this connection to a different protocol", not just keep it alive.

**Upgrade header** (the WebSocket handshake; ties directly to the table in 10.5). Sent by the **client**, in the request:
```
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket        ← "I want to switch protocols to this one"
Connection: Upgrade       ← "...and yes, this is a protocol-switch request,
                              not just a keep-alive request"
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==   ← random value, proves this
                                                  is a genuine handshake
                                                  (not a cached/replayed one)
```

Sent by the **server**, in the response, if it agrees to switch:
```
HTTP/1.1 101 Switching Protocols   ← special status code just for this
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=   ← derived from the
                                                         client's key, proves the server understood
```

- **What happens after 101:** HTTP is done. The same TCP connection is now repurposed to speak the WebSocket protocol (RFC 6455): no more HTTP request / response lines, just binary / text frames either side can send at any time. This is exactly the "connection starts" mechanic described in the WebSocket column of 10.5.
- **Contrast:** SSE and long polling **never** send Upgrade / `Connection: Upgrade` at all. They stay plain HTTP the entire time (SSE = one never-ending chunked response, long polling = repeated normal request / response cycles): no protocol switch, no 101 status code, no Sec-WebSocket-* headers. That's the single header-level tell for "is this a WebSocket or not" when reading raw HTTP traffic.

---

## 8. API styles

### 8.1 REST (Representational State Transfer) ⭐

An architectural style built on top of HTTP. You model your system as resources (nouns) identified by URLs, and you act on them with HTTP verbs.

| Method | Purpose                                       | Has request body? | Example                                  |
|--------|-----------------------------------------------|-------------------|------------------------------------------|
| GET    | Read a resource. Never changes data.          | No                | GET /users/123 → fetch user              |
| POST   | Create a new resource (or trigger an action). | Yes               | POST /users → create a user              |
| PUT    | Replace a resource entirely (full update).    | Yes               | PUT /users/123 → overwrite user 123      |
| PATCH  | Partially update a resource (some fields).    | Yes               | PATCH /users/123 → update just the email |
| DELETE | Remove a resource.                            | Usually no        | DELETE /users/123 → delete user 123      |

Common status codes:
```
Success (2xx)
    200 OK: The request was successful
    201 Created: The request was successful and a new resource was created
    202 Accepted: Accepted, but processed later (a queued job)
    204 No Content: Successful, nothing to return
Moved (3xx)
    301 Moved Permanently: The requested resource has been moved permanently
    302 Found: The requested resource has been moved temporarily
    304 Not Modified: The cached copy is still valid
Client Error (4xx)
    400 Bad Request: Malformed request (bad JSON, missing field)
    404 Not Found: The requested resource was not found
    401 Unauthorized: The request requires authentication
    403 Forbidden: The server understood the request but refuses to authorize it
    408 Request Timeout: The client was too slow sending the request
    409 Conflict: The request clashes with the current state (a duplicate create)
    413 Payload Too Large: The body is over the size limit
    422 Unprocessable Content: Well-formed, but the values are invalid
    429 Too Many Requests: The client has sent too many requests in a given amount of time
Server Error (5xx)
    500 Server Error: The server encountered an error
    502 Bad Gateway: The server received an invalid response from the upstream server
    503 Service Unavailable: Overloaded or down for maintenance (may send Retry-After)
    504 Gateway Timeout: A proxy gave up waiting for the server behind it
```
- **The first digit says who failed:** 4xx the caller, so sending the same request again fails again (except 429, after waiting). 5xx the server, so a retry with backoff may work.
- **401 vs 403:** 401 is "who are you?" (log in, then retry). 403 is "I know who you are, and you cannot do this" (logging in again does not help).

**The two properties interviewers test: safe and idempotent (important).** This is the SDE2-level part.
- **Safe** = doesn't modify data (read-only).
- **Idempotent** = calling it N times has the same effect as calling it once.

| Method | Safe? | Idempotent?    | Why it matters                                       |
|--------|-------|----------------|------------------------------------------------------|
| GET    | Yes   | Yes            | Read-only, can cache and retry freely                |
| PUT    | No    | Yes            | "Set name to Asha" 5 times = same result             |
| DELETE | No    | Yes            | Deleting an already-deleted resource = still deleted |
| PATCH  | No    | Not guaranteed | Depends ("increment by 1" is not idempotent)         |
| POST   | No    | No             | "Create order" 3 times = 3 orders                    |

**Why this is a big deal (the real-world hook):** networks fail and clients retry. If a request times out, the client doesn't know if it succeeded, so it resends.
- Retrying a GET, PUT or DELETE is safe: the same outcome.
- Retrying a POST is dangerous: you might double-charge a customer or create duplicate orders.

**Gives, the strengths of REST:** simple, universally understood, great tooling, cacheable, works perfectly with the web's infrastructure.

**Risk, the weaknesses of REST:**
- **Over-fetching:** you get the whole user object even if you only need the name.
- **Under-fetching / N+1:** to build one screen you may call /user, then /user/orders, then /orders/items... multiple round trips.

E.g. Amazon S3, Twitter/X.

### 8.2 Making POST idempotent: getting idempotent behavior out of a non-idempotent method ⭐

POST is not idempotent by spec: calling it N times creates N resources. But production systems (payments, order creation) can't tolerate that when a client retries after a timeout. So the **application** layer has to manufacture idempotent behavior on top of a method that doesn't give it for free.

**Core mental model:** the server needs a way to recognize "I've seen this exact logical request before". That's the whole problem.
- GET / PUT / DELETE get this for free, because the request itself **is** the full description of the desired state (fetch this URL, set this resource to this value, remove this resource): replaying it changes nothing.
- POST has no such natural fingerprint: "create an order" carries no built-in signal that says "this is the **same** create, not a new one". Every strategy for fixing POST is really just a different way of giving the server that missing recognition signal.

**Solution, an idempotency key** (the standard, most widely used fix): the client generates a unique key **once** per logical operation (typically a UUID), and sends it as a header on the original request **and** every retry of that same operation:
```
POST /payments HTTP/1.1
Idempotency-Key: 7d3f9a2e-1234-4a5b-9c3d-abc123456789
Content-Type: application/json

{"amount": 500, "currency": "USD"}
```

Server-side handling:
1. **First request with a given key** → process normally, then **store** the result (status code + response body) keyed by that Idempotency-Key (e.g. in Redis, or a DB table with a unique constraint on the key column).
2. **Any retry with the same key** → the server sees the key already exists → does **not** reprocess → just returns the **stored** result from step 1.
3. Keys are scoped with a TTL (e.g. 24h): no need to remember them forever, just long enough to cover the realistic retry window.

This is exactly what Stripe, PayPal and most payment APIs do in practice: it's the industry-standard answer to "how do you make POST safe to retry".

### 8.3 GraphQL (created by Facebook, now Meta)

A query language for APIs (created by Facebook). Instead of many fixed endpoints, you have one endpoint, and the client specifies exactly what data it wants in a query:
```
query {
  user(id: "123") {
    name
    orders(last: 3) {
      total
      items { name }
    }
  }
}
```

Companies using it: Facebook / Instagram (GraphQL's birthplace; feed / profile data), Airbnb.

**Gives:**
- Solves over / under-fetching: the client asks for precisely what it needs.
- One round trip for complex, nested data (great for mobile, where round trips are expensive).
- A strongly typed schema = self-documenting.

**Risk:**
- Caching is hard: everything is a POST to one URL, so HTTP / CDN caching doesn't work out of the box.
- Complexity on the server; a malicious deep query can be expensive (needs query-cost limits).

**GraphQL vs REST, a clean one-liner:** "REST endpoints return server-defined shapes, so you over-fetch fields and under-fetch relationships, forcing multiple round trips. GraphQL lets the client define the response shape and fetch nested data in one request, at the cost of harder caching and server-side query complexity."

- We recommend bringing up GraphQL in cases where the problem is clearly focused on flexibility (e.g. the interviewer tells us we need to be able to adapt our apps quickly to changing requirements).

### 8.4 gRPC: Remote Procedure Call

**RPC (Remote Procedure Call)** = making a function call to code running on another machine look exactly like calling a normal local function.

**gRPC** = a high-performance RPC framework open-sourced by Google in 2015 (the "g" originally stood for Google; now it's recursive / varies per release). The big idea: call a function on a remote server as if it were local: you write `getUser(123)`, not "build a URL, serialize JSON, parse the response".

It stands on two pillars:
1. Protocol Buffers (protobuf): the data format and contract language.
2. HTTP/2: the transport.

Everything good about gRPC comes from these two choices.

**Pillar 1, Protocol Buffers (contract + serialization).** Protobuf is two things at once:

(a) An Interface Definition Language (IDL). You describe your service and data in a `.proto` file, the single source of truth shared by client and server:
```
syntax = "proto3";

service UserService {
  rpc GetUser (GetUserRequest) returns (UserResponse);
}

message GetUserRequest {
  int32 id = 1;
}

message UserResponse {
  int32 id = 1;
  string name = 2;
  string email = 3;
}
```

(b) A binary serialization format. Those numbers (= 1, = 2) are field tags: the field's **position** in the binary encoding, not a value. Instead of sending field names like JSON does:
```
JSON:      {"id": 123, "name": "Asha"}     ← keys sent as text, every time
Protobuf:  08 7B  12 04 41 73 68 61         ← just tag + value, packed bytes
```

Tag and wire type, how each field gets encoded:
```
Every field on the wire = [TAG BYTE] + [VALUE]
  TAG BYTE = (field_number << 3) | wire_type   — one byte encodes BOTH:
    field_number → WHICH schema field this is (looked up in the shared .proto)
    wire_type    → HOW to read the value that follows

Wire types (only 3 you'll actually use):
  0 = varint            int32/int64/bool/enum   → read until high-bit-unset byte
  2 = length-delimited  string/bytes/nested msg → next byte = length, then read N bytes
  5 = 32-bit            float/fixed32           → read exactly 4 bytes

Decode "08 7B":
  08 = binary 00001000 → field_number=1, wire_type=0 (varint)
  7B = 123 (high bit unset → stop reading)
  → field #1 = 123 → schema: field 1 = "id" → id = 123

Decode "12 04 41 73 68 61":
  12 = binary 00010010 → field_number=2, wire_type=2 (length-delimited)
  04 = length prefix → read next 4 bytes: 41 73 68 61 = ASCII "Asha"
  → field #2 = "Asha" → schema: field 2 = "name" → name = "Asha"
```

- **Why this matters:** field **names** never travel over the wire, only numeric tags. The shared .proto schema supplies the name / type mapping; the wire only carries [field number + wire type + raw value]. This is the entire reason protobuf payloads are so much smaller than JSON.

**Pillar 2, HTTP/2 (the transport).** gRPC runs over HTTP/2, not HTTP/1.1, and this unlocks its key features:

| HTTP/1.1 limitation                                | HTTP/2 fix gRPC exploits                                          |
|----------------------------------------------------|-------------------------------------------------------------------|
| One request per connection (head-of-line blocking) | Multiplexing: many concurrent calls on a single TCP connection    |
| Text headers, repeated every request               | HPACK header compression                                          |
| Request → response only                            | Bidirectional streaming: both sides can send a stream of messages |
|                                                    | Binary framing: efficient binary frames instead of text           |

**Gives:**
- **Fast and compact:** binary protobuf + HTTP/2 multiplexing; the best raw performance of the three protocols (~10x REST in some benchmarks).
- **Strict typed contract:** .proto prevents client / server drift; codegen kills a whole class of bugs.
- **Streaming:** native bidirectional, which REST lacks.
- **Polyglot:** generate clients / servers in many languages from one .proto. Perfect for a microservice org where teams use different languages.

**Risk:**
- **Not human-readable:** binary; harder to debug, can't eyeball it.
- **Poor browser support:** browsers can't speak raw gRPC; it needs a gRPC-Web proxy (e.g. Envoy) to translate. This is why gRPC stays internal.
- **No native HTTP caching:** unlike REST's cacheable GETs.
- **Steeper learning curve:** .proto, codegen, tooling, HTTP/2 setup.

gRPC shines in microservices architectures where services need to communicate efficiently. Strong typing catches errors at compile time rather than runtime, and the binary protocol is more efficient than JSON over HTTP.

When to use which:
- **Use gRPC when:**
  - you need high performance, especially for systems with many RPCs,
  - you're in a microservices architecture where low latency matters most,
  - you need to support streaming,
  - you're in a polyglot environment with multiple programming languages,
  - you need strong typing and contract-based development.
- **Use REST when:**
  - you need wide client support, especially for web browsers,
  - you want your API to be easily explorable by humans,
  - you need to support caching on the client side or on intermediary servers,
  - you're building a public API accessible to a wide range of clients.

### 8.5 REST vs GraphQL vs gRPC: quick contrast, lock this in ⭐

|                        | REST                     | GraphQL                            | gRPC                                     |
|------------------------|--------------------------|------------------------------------|------------------------------------------|
| Endpoints              | Many, resource-based     | One                                | Many RPC methods, one service definition |
| Format                 | JSON (text)              | JSON (text)                        | Protobuf (binary)                        |
| Transport              | HTTP/1.1 typically       | HTTP (POST)                        | HTTP/2                                   |
| Client controls shape? | No (server-defined)      | Yes                                | No (server-defined, but strongly typed)  |
| Caching                | Native (GET)             | Hard                               | None native                              |
| Browser-friendly       | Yes                      | Yes                                | No (needs a proxy)                       |
| Streaming              | No                       | Subscriptions (separate mechanism) | Native, 4 patterns                       |
| Best for               | Public APIs, simple CRUD | Flexible / nested client needs     | Internal microservice-to-microservice    |

---

## 9. CDN (Content Delivery Network): HTTP caching at the network edge ⭐

Questions this section answers; read top → down, each answer builds on the previous one:
- What is a CDN, and why add one? → 9.1
- Where does it sit in the HLD? → 9.2
- Do I host the CDN myself? Who keeps the path → origin mapping? → 9.3
- How does a user's request reach the CDN? → 9.4
- What happens at the edge: hit vs miss? → 9.5
- On a miss, does the CDN pass the request to my app server? → 9.6
- How does the CDN know it already has this response cached? → 9.7
- What if the endpoint later returns a different response? → 9.8
- Which responses do we generally cache at a CDN? → 9.9
- Then: 9.10 advantages · 9.11 failure cases · 9.12 when not to use

### 9.1 What it is and the problem it solves

**CDN** = a network of geographically distributed cache servers ("edge servers" / PoPs, points of presence) placed **between** users and your origin (S3, or an ALB, Application Load Balancer → app servers). Without one:
- every user worldwide pays cross-continent latency (~100–150 ms, section 8 of `numbers.md`) to **one** origin,
- that origin serves every request itself, even identical, repeatable ones.

A CDN fixes both: latency (the nearest edge answers) + origin load (the edge absorbs repeat traffic, so the origin never sees it).

### 9.2 Where it sits in the HLD: the first hop, in front of everything

Not "inside" your architecture: the whole architecture sits **behind** it.
```
                    ┌───────────────────────────────────────┐
                    │          CDN Edge Network             │
                    │   (Mumbai edge, Tokyo edge, ...)      │
                    │   each edge has its OWN cache store   │
                    └───────────────┬───────────────────────┘
                                    │  cache MISS only — a HIT never goes further
                                    │  which origin? → decided by PATH (see 9.6)
                    ┌───────────────┴────────────────┐
                    ▼ /static/*, /videos/*           ▼ /api/*
             ┌─────────────┐               ┌───────────────────┐
             │  S3 bucket  │               │   Load Balancer   │
             └─────────────┘               └─────────┬─────────┘
                                           ┌─────────┴─────────┐
                                           ▼                   ▼
                                     App Server 1        App Server 2
                                           └─────────┬─────────┘
                                                     ▼
                                                 Database
```

### 9.3 Do I host the CDN myself? Who keeps the mapping?

> [!NOTE]
> **Q:** Do I host the CDN myself? Who keeps the mapping?
>
> **A:** No. You **onboard** onto a provider's ready-made servers (CloudFront, Cloudflare, Akamai).
> - The provider runs the edge servers (600+ locations), shared by thousands of apps.
> - You own only the config (the "distribution"): which origin to fetch from (the mapping, see 9.6), caching rules (TTL), and DNS pointing your domain at it (see 9.4).
> - Only giants build their own (Netflix Open Connect). In interviews, assume a managed CDN.

### 9.4 How a request reaches the CDN: plain DNS, nothing client-side

Step 1, update DNS:
```
cdn.x.com : CNAME → the CDN's own domain (e.g. d123.cloudfront.net)
(replaces the old A record that pointed straight at your origin IP)
```

Step 2 (every request, automatic): the browser resolves cdn.x.com like any DNS query → gets a CDN edge IP, not your origin.
- **Geo-aware DNS:** the **same** hostname resolves to a **different** IP depending on where the query came from → each user is handed their nearest edge automatically.
- The browser never knows a CDN exists: it just did ordinary DNS resolution.

Where the app gets CDN URLs from: the API response itself. E.g. video metadata returns `https://cdn.x.com/v/123/720p/seg1.ts` (signed if private) → the client fetches it from the CDN.

### 9.5 The caching decision: what happens once a request lands at the edge

The origin tags its responses: `Cache-Control: max-age=60` (valid 60 s). At the edge:
```
Request arrives → edge checks ITS OWN local cache for this cache key (see 9.7):
  HIT  → return the stored response immediately. Origin NEVER contacted.

  MISS → edge itself (not the browser) fetches from the origin (see 9.6)
         (address only the CDN knows, from setup — never exposed to the client)
         → origin responds with a Cache-Control header
         → edge stores it per that header (TTL, see 9.8), then returns it to the user
         → every OTHER nearby user, within the TTL, now gets a HIT
```

### 9.6 On a miss, does the CDN pass the request back to my app server? ⭐

> [!NOTE]
> **Q:** On a miss, does the CDN pass the request back to my app server?
>
> **A:** Only if the app server is the origin you mapped for that URL path. You tell the CDN, per path, where to fetch from on a miss:
>
> | Request path         | On a miss, the CDN fetches from                  |
> |----------------------|--------------------------------------------------|
> | /static/*, /videos/* | S3 bucket (app servers never see these requests) |
> | /api/*               | Load Balancer → app servers                      |
>
> For example:
> ```
> GET cdn.x.com/videos/123.mp4 → edge MISS → CDN fetches from S3 → caches it → returns it
> GET cdn.x.com/api/feed       → CDN forwards to LB → app server (not cached)
> ```
>
> - Most common setup: only static / media go via the CDN; the app calls the API directly (api.x.com → LB).
>
> At scale, two extras protect the origin on a miss:
> - **Origin Shield:** edges first ask one bigger regional cache → the origin is hit ~once per file.
> - **Request collapsing:** 1000 users miss the same file at once → only 1 request goes to the origin (the same idea as the cache-stampede lock, section 9.7 of `Redis_Cache.md`).

### 9.7 How does the CDN know it already has a cached response for this API? ⭐

> [!NOTE]
> **Q:** How does the CDN know it already has a cached response for this API?
>
> **A:** By the **cache key** = a hash of the request parts **you** choose in the cache policy. Default = method + host + path. Optional = + chosen query params + chosen headers + chosen cookies:
> ```
> GET /api/products/42?lang=en  → K1
> GET /api/products/42?lang=fr  → K2   (only if lang is in the key)
> GET /api/products/42?utm=abc  → K1   (utm not in the key → ignored)
> ```
>
> - Exact key match only: the CDN never compares response bodies.
> - Only GET / HEAD are cached; POST / PUT / DELETE always go to the origin.
> - It works only because HTTP requests are repeatable / addressable (same method + URL = same key). GraphQL / gRPC / WebSocket have no stable request identity to cache against (see 8.5).
> - **Risk:** more params / headers / cookies in the key → more distinct objects → a lower hit ratio.

### 9.8 What if the endpoint later returns a different response? ⭐

> [!NOTE]
> **Q:** What if the endpoint later returns a different response?
>
> **A:** The CDN does **not** know. It keeps serving the old cached copy until its TTL ends.
> - TTL = how long stale data is OK. Data that must always be fresh → don't cache it at the CDN.
> - Need the new version sooner?
>   - Files: change the URL (app.v2.js) → a new cache key → no stale copy (the best option).
>   - APIs: keep the TTL short (seconds to minutes).
>   - Urgent fix: invalidate (purge) the path on the CDN: takes minutes and costs money.

### 9.9 Which responses do we generally cache at a CDN? ⭐

> [!NOTE]
> **Q:** Which responses do we generally cache at a CDN?
>
> **A:** Cache what is the **same** for every user **and** OK to be a little old.
> - **Cache:** static files and public, same-for-everyone data. E.g. product images · YouTube video segments · trending list (short TTL).
> - **Don't cache:** per-user data (profile, cart), must-be-fresh data (the price at checkout), writes.
> - **Trap:** GET /api/users/me/profile = the same URL for a different user → if cached, B sees A's data. Fix: the origin sends `Cache-Control: private` / `no-store` (per-user data → Redis).

### 9.10 Advantages

- **Lower latency:** a nearby edge answers, not a cross-continent origin.
- **Massive origin load reduction:** the edge absorbs repeat / viral traffic.
- **Higher availability:** the origin is briefly down → cached content still serves.
- **Cost savings:** less origin compute + egress bandwidth.
- **Security at the edge:** DDoS absorbed (AWS Shield), WAF (web application firewall) rules before traffic reaches you.

### 9.11 Failure cases

| Failure                                 | Fix                                                                     |
|-----------------------------------------|-------------------------------------------------------------------------|
| Stale content after a deploy            | Versioned file names, not invalidations (9.8)                           |
| Low hit ratio                           | Too much in the cache key (9.7), or a long-tail catalogue               |
| Thundering herd (cold cache / expiry)   | Origin Shield + request collapsing (9.6)                                |
| Origin down                             | stale-if-error + an origin failover group (secondary origin)            |
| Personalised response cached by mistake | User B sees user A's data → `Cache-Control: private` / `no-store` (9.9) |

### 9.12 When not to use it

- Writes, strongly consistent reads, per-user data that is never reused.
- Small internal / single-region services: adds cost + complexity for no gain.

---

## 10. Real-time communication

### 10.1 How this relates to API styles (section 8): two different axes

REST / GraphQL / gRPC (section 8) and SSE / WebSocket / long polling (this section) are **not** competitors on the same axis: they answer two completely different questions about a network call:
- **Axis 1: how is the request / response shaped?** (REST vs GraphQL vs gRPC) → one ask, one answer; they differ in how you structure that exchange (URL + verb vs query language vs typed RPC call).
- **Axis 2: does the connection stay open, and who can push data, and when?** (request / response vs SSE vs WebSocket vs long polling) → an orthogonal question: does the server keep pushing after the first response, or does the connection close once answered?

You can **mix** axes; a system doesn't pick just one:
- **REST + a one-shot request** → the classic REST API call (the most common combo).
- **Plain HTTP + SSE** → a long-lived GET that streams chunks (e.g. ChatGPT-style token streaming).
- **gRPC + streaming** → a native gRPC server-streaming RPC: does what SSE does, but binary / protobuf over HTTP/2.
- **GraphQL + subscriptions** → GraphQL's own real-time mechanism, typically delivered over WebSocket.

### 10.2 Server-Sent Events (SSE): real-time push communication

So far everything was client asks → server answers. SSE flips part of that: it lets the server push data to the client continuously over time, without the client asking again.

**The core idea:** SSE = a one-way stream from server → client over a single long-lived HTTP connection. The client opens one connection, and the server keeps sending updates whenever it has them: the connection stays open instead of closing after one response.
```
Normal HTTP:   client ──request──▶ server
               client ◀─response── server     (done, connection closes)

SSE:           client ──request──▶ server
               client ◀──event──── server
               client ◀──event──── server      (stays open, server keeps pushing)
               client ◀──event──── server
```

The defining traits:
- **One-directional:** server → client only. (The client can't send data back on the same channel: it would make a separate normal request for that.)
- **Long-lived:** one HTTP connection held open.
- **Text-based** over plain HTTP, and auto-reconnects if dropped (built into the browser).

### 10.3 WebSockets

You just saw SSE give you a one-way server → client stream. WebSockets give you the full thing: a persistent, two-way (full-duplex) connection where both client and server can send messages to each other at any time.

**The core idea:** a WebSocket is a single, long-lived TCP connection over which both sides can push messages freely, in real time, in both directions.
```
SSE:        client ◀────── server   (server pushes; one-way)

WebSocket:  client ◀─────▶ server   (either side sends anytime; two-way)
            client ──msg──▶ server
            client ◀──msg── server
            client ──msg──▶ server
            client ◀──msg── server   (connection stays open the whole time)
```

**Risk, the disadvantages of WebSocket** (why not just always use it over one-way / REST): two-way capability isn't free: you pay for **maintaining** it, whether you use the "client can push at any time" feature or not. Key costs:
1. **Resource cost:** a WebSocket stays open for the **entire** session (hours), holding memory / buffers / state per connection even when idle. A short-lived HTTP request frees resources almost immediately after responding; a WebSocket doesn't. → An app server's real capacity for concurrent WebSocket connections is much lower than its request/sec capacity for plain HTTP (see section 5 of `numbers.md`).
2. **Stateful = hard to load balance:** plain HTTP is stateless, so any request can go to any server. A WebSocket connection is **pinned** to whichever server accepted it. Consequences:
   - It needs sticky sessions at the load balancer.
   - If client A (on server 1) needs to reach client B (on server 3), server 1 has no direct path to server 3's socket: it requires a shared pub/sub layer (Redis Pub/Sub, Kafka) just to route messages between servers.
   - Deployments / rolling restarts are disruptive: replacing a server means dropping every WebSocket connection it holds (all those clients reconnect), vs a stateless REST server that can be swapped instantly.
3. **No native HTTP caching:** REST's GETs are cacheable at the browser / CDN / proxy layers; a WebSocket has no discrete "request" to cache, so this scalability lever is unavailable.
4. **Infra compatibility:** the Upgrade handshake can be blocked or mishandled by strict corporate proxies / firewalls / older load balancers. (This is why Socket.IO defaults to long polling **first** and tries to upgrade to WebSocket only if the environment allows it: you can't assume it'll always work.)
5. **Operational / debugging complexity:** a WebSocket session is a long stream of arbitrary frames: harder to log, replay and reason about than a one-shot request you can curl and inspect. Reconnection logic is also on you to build (unlike SSE, which gets auto-reconnect for free via the browser's EventSource).

**The takeaway:** if an app only ever needs **server → client** push (AI streaming, notifications, price tickers), paying WebSocket's stateful-connection tax for a bidirectional capability it never uses is pure waste: SSE or polling is cheaper and simpler. Choose the cheapest mechanism that satisfies the actual requirement, not the most powerful one available (the same principle as the caching strategy trade-offs in section 9.1 of `Redis_Cache.md`).

### 10.4 Webhooks (server → server push over plain HTTP)

**What:** an HTTP endpoint **you** expose so another system calls you when an event happens, instead of you polling it. Normal API = you call them. Webhook = **they** call you (a "reverse API" / HTTP callback), usually a POST with a JSON body.

**Where used:** payment results (NPCI / Stripe / Razorpay → our /payment/result), GitHub push → CI build, Twilio / Slack events.

**Gives:**
- No polling → no wasted calls, and the result arrives the moment the event happens.
- Simple: plain HTTPS, no long-lived connection like SSE / WebSocket, and the sender keeps no state per receiver.

**Risk, the rules:** it is a public URL → authenticate the sender (signature header + mTLS, not a user JWT); the sender retries → make it idempotent; return 200 only after committing; keep a fallback status check, because webhooks can be lost.

See also: the worked example in §2.3 of `Designs/Payments/Payments-notes.txt` (the NPCI callback).

### 10.5 Long polling vs SSE vs WebSocket: connection mechanics ⭐

All three eventually sit on top of **one** underlying TCP connection. What differs is what's happening at the HTTP / application layer on top of that TCP pipe: how the connection is opened, whether HTTP itself continues to apply, and how / when it ends.

**Long polling:**
- **How the connection starts:** a normal HTTP GET request (the client asks "any updates?").
- **Protocol used:** a plain HTTP/1.1 request / response cycle, repeated.
- **Special headers, client → server:** none required: it looks like any normal request (maybe a long client-side timeout config only).
- **Special headers, server → client:** none special: normal status / headers like any ordinary JSON response.
- **How the connection stays open:** the server holds the request open (up to a server-set cap, e.g. ~30 s), waiting for data or the timeout.
- **How the connection ends:** every cycle (the server responds with data or "nothing yet") → the client immediately reopens a **new** request.
- **Directionality:** request / response each cycle (the client asks, the server answers).
- **When to use it:** simplicity > efficiency; infra (old proxies / firewalls) blocks both SSE and WebSocket upgrades; updates are rare / latency-tolerant (e.g. "check for new email every 30 s").
- **Cons:** reopens a new HTTP request every cycle → repeated header overhead, connection setup churn, a higher latency floor, reconnection storms on a server restart; doesn't scale well for high-frequency updates.

**SSE:**
- **How the connection starts:** a normal HTTP GET request (`Accept: text/event-stream`).
- **Protocol used:** plain HTTP/1.1: one ongoing chunked response (it never finishes).
- **Special headers, client → server:** `Accept: text/event-stream`.
- **Special headers, server → client:** `Content-Type: text/event-stream`, `Transfer-Encoding: chunked`, **no** Content-Length.
- **How the connection stays open:** the server never sends a terminating zero-length chunk; it keeps streaming `data: ...\n\n` chunks.
- **How the connection ends:** only if the server closes the stream, the client aborts, or the network drops it; the browser's EventSource auto-reconnects if dropped.
- **Directionality:** server → client only (the client must use a separate normal request to send data).
- **When to use it:** one-way server push is enough (notifications, live feeds, AI token streaming); you want auto-reconnect for free and plain-HTTP infra compatibility (no Upgrade handshake to worry about).
- **Cons:** one-directional only: the client must use a separate normal request to send data back; it still needs its own heartbeat to survive idle proxy timeouts; text-only payloads (no native binary frames, needs base64 for binary data).

**WebSocket:**
- **How the connection starts:** an HTTP GET request with Upgrade headers; the server replies 101 Switching Protocols → a TCP handoff to the WebSocket protocol.
- **Protocol used:** starts as HTTP, then switches to the WebSocket wire protocol (RFC 6455): HTTP is discarded after the handshake.
- **Special headers, client → server:** `Upgrade: websocket`, `Connection: Upgrade`, `Sec-WebSocket-Key: ...`.
- **Special headers, server → client:** `HTTP/1.1 101 Switching Protocols`, `Upgrade: websocket`, `Connection: Upgrade`, `Sec-WebSocket-Accept: ...`.
- **How the connection stays open:** the TCP connection stays open indefinitely once "switched": no HTTP request / response cycle any more, just raw frames sent whenever either side wants.
- **How the connection ends:** only via an explicit close frame or the underlying TCP connection dropping; otherwise it stays open for the whole session.
- **Directionality:** both directions, at any time, independently (full-duplex).
- **When to use it:** true two-way, real-time, high-frequency updates (chat, live cursors / collaboration, multiplayer / gaming, presence); you need client → server push without a fresh HTTP request each time; you're willing to handle the Upgrade handshake and any proxy / firewall issues with it.
- **Cons:** it needs the Upgrade handshake (some strict corporate proxies / firewalls block it, requiring a fallback); a stateful connection = harder load balancing (needs sticky sessions or a shared pub/sub layer across servers); holding many open sockets is more server resource-intensive than plain request / response.

Which one to pick (important): how many updates does the client need, and for how long?

| Pattern                        | Updates per session                      | Use it for                  | Examples                                                        |
|--------------------------------|------------------------------------------|-----------------------------|-----------------------------------------------------------------|
| WebSocket                      | Many, continuous, both ways              | A live two-way event stream | Chat (WhatsApp), live driver location (Uber), multiplayer games |
| SSE                            | Many, server → client only               | A live one-way feed         | Stock tickers, live scores, LLM token streaming                 |
| Polling (with backoff)         | **One** final result, a few seconds away | A job / payment status      | UPI apps, Stripe, Razorpay, order status                        |
| Push notification (FCM / APNs) | One event; the app may be closed         | Alert the user              | "Payment received", "order shipped"                             |

- FCM = Firebase Cloud Messaging (Android), APNs = Apple Push Notification service (iOS).
- **Use for:** one final result → polling (+ a push notification). A continuous one-way feed → SSE. Continuous two-way → WebSocket.
- **Avoid:** opening a stateful WebSocket (connection registry, reconnects) just to deliver **one** message.

See also: the worked example (payment status after a slow bank) in §5 of `Designs/Payments/Payments-notes.txt`.

### 10.6 WebRTC: peer-to-peer communication

**WebRTC (Web Real-Time Communication):** a browser / mobile API plus a set of protocols that send audio, video and data **directly between two clients** (peer-to-peer), with very low latency. SSE and WebSocket always go through your server; WebRTC media normally does not.

**Why:** a live call needs latency under ~150–200 ms. Relaying every video frame through your servers adds a hop and huge bandwidth cost. Sending it peer-to-peer cuts both.

**How:** a call is set up in three steps:
1. **Signaling (your server, usually over WebSocket):** the peers exchange an **SDP** (Session Description Protocol) offer and answer: which codecs, which media, which encryption keys. WebRTC does not define signaling; you build it.
2. **NAT traversal:** most devices sit behind a NAT (network address translation: a router that hides private IPs), so they don't know their public address. ICE (Interactive Connectivity Establishment) gathers candidate addresses and tries them:
   - **STUN** server: tells a client its public IP:port. Cheap; works for most connections.
   - **TURN** server: relays the media when a direct path is impossible (strict NAT / corporate firewall). Expensive: all traffic passes through it.
3. **Media + data flow peer-to-peer:** audio / video over SRTP (Secure Real-time Transport Protocol), arbitrary data over **data channels**. Both run over **UDP** and are always encrypted (DTLS, Datagram TLS).

Signaling and media take different paths:
```
Peer A ──signaling (WebSocket)──▶ Your server ◀──signaling (WebSocket)── Peer B
Peer A ◀═════════ media / data, peer-to-peer over UDP ═════════▶ Peer B
          (via a TURN relay only if a direct path fails)
```

- **Why UDP:** in a live call, a late packet is useless. It is better to drop it and play the next frame than to wait for a TCP retransmission.
- **Data channels** can be reliable or unreliable, ordered or unordered: e.g. unreliable for game state, reliable for file transfer.

Group calls: peer-to-peer does not scale, because each peer must upload its stream to every other peer:

| Topology | How                                                       | Scales to                       | Cost                                         |
|----------|-----------------------------------------------------------|---------------------------------|----------------------------------------------|
| Mesh     | Every peer sends to every other peer                      | ~4–6 people                     | No server media cost; client upload explodes |
| SFU      | Each peer sends **once** to the server, which forwards it | Large calls (Zoom, Google Meet) | Server forwards streams, no decoding         |
| MCU      | The server decodes and mixes everything into one stream   | Many, on weak clients           | Very CPU-heavy on the server                 |

- SFU = selective forwarding unit; MCU = multipoint control unit. SFU is the usual interview answer for group video.

**When:**
- **Use for:** 1:1 or group voice / video calls, screen sharing, low-latency peer-to-peer file transfer, cloud gaming, live streams that need sub-second latency.
- **Avoid for:** chat messages and notifications (WebSocket / SSE are simpler); broadcasting one stream to millions of viewers (use HLS / DASH through a CDN, which trades a few seconds of latency for massive scale).

### 10.7 The decision rule (carry this into interviews) ⭐

1. Updates rare / simplicity matters? → polling (or long polling).
2. One-way server → client stream? → SSE (simpler, auto-reconnect; e.g. notifications, ChatGPT streaming).
3. Two-way real-time? → WebSockets (chat, gaming, collaborative editing).

---

## 11. Load balancers

Algorithms:
- **Round robin:** requests are distributed sequentially across servers.
- **Least connections:** requests go to the server with the fewest active connections.
- **Least response time:** requests go to the server with the fastest response time.

### 11.1 API gateway ⭐

**API (Application Programming Interface) gateway:** the single entry point ("front door") between clients and backend services. Every request hits it first; it routes to the right service after handling shared concerns. Placed: Client → DNS (Domain Name System) → Load Balancer (LB) → API Gateway → services.

What it does (centralizes cross-cutting concerns, so services don't each redo them):
- **Routing** → /users → User Service, /orders → Order Service.
- **Authentication** → verify the token / API key **once** before reaching services.
- **Rate limiting** → throttle abusive clients (429 Too Many Requests).
- **SSL termination** → handles HTTPS (HyperText Transfer Protocol Secure) / SSL (Secure Sockets Layer) so backends don't have to.
- **Transformation** → reshape / aggregate requests and responses.
- **Caching** → cache common responses.
- **Logging / metrics** → one place to observe all traffic.

**Gives:**
- One stable public endpoint: clients don't track many service addresses.
- Security: backend services stay on **private** IPs (Internet Protocol addresses), hidden from the internet.
- Auth + rate limiting done **once** centrally (not re-implemented per service).
- Decouples clients from services (services can change / move behind it).
- Cross-cutting features (caching, logging, SSL) in one place.
- Can aggregate multiple service calls into one client response.

**Use for:**
- Microservices → a single door in front of many services (the most common).
- An authentication / authorization gateway for all APIs.
- Rate limiting / throttling / quota enforcement.
- Request routing + versioning (/v1, /v2).
- Protocol translation (e.g. a REST client → a gRPC backend).
- Response caching for common GETs.

**API gateway vs load balancer (don't confuse them):**
- **Load balancer** → spreads traffic across identical servers (**scaling** / availability).
- **API gateway** → smart routing + auth + rate limiting + transformation (**API logic**).
- The LB spreads load; the gateway adds intelligence. Often **both** are present.

Examples: AWS API Gateway | Kong | Apigee | NGINX | Zuul (Netflix).

---

## 12. Related notes

- [`Redis_Cache.md`](Redis_Cache.md): caching (section 9): strategies, eviction, invalidation, and the penetration / avalanche / stampede deep dive
- [`TLS_JWT_Security.md`](TLS_JWT_Security.md): TLS and auth
- [`numbers.md`](numbers.md): latency numbers
