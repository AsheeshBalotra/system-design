# System Design

My system design notes from preparing for software engineering interviews, revised and built up over time.

- **[Concepts](Concepts/)** explain the building blocks, such as Kafka, Redis and JWT.
- **[Designs](Designs/)** apply those building blocks to real systems, such as WhatsApp and Uber.

## Where to start

| If you want to... | Go to |
|---|---|
| Work out how to approach an interview question | [HLD-Category](Concepts/HLD-Category.md) |
| Estimate scale and capacity | [numbers](Concepts/numbers.md) |
| Understand one technology | Its file in the [Concepts](#concepts) table |
| See a full design worked through | [Payments](Designs/Payments/) or [WhatsApp](Designs/WhatsApp/) |
| Revise quickly | The "Cheat sheet" section at the top of most Concepts files |

## Repo structure

```
system-design/
├── Concepts/                 One file per topic
├── Designs/                  One folder per system, with its notes and diagrams
├── AWS-local.md              Roadmap for learning AWS on localhost with one project
└── CLAUDE.md                 Context for AI-assisted prep: note style, workflow, progress (personal)
```

## Reading the notes

The Concepts files are Markdown, and use plain labels instead of symbols:

| Label | Meaning |
|---|---|
| Contents | Numbered table of contents |
| Cheat sheet | One-page summary; each line names the section it comes from |
| (important) | Important topic |
| **Interview one-liner:** | A short answer to give in an interview |
| **Q:** / **A:** | Question and answer |
| **Gives:** / **Risk:** / **Avoid for:** | What it gives, the risk, when not to use it |
| See also: | Where else this is covered |

Some Designs notes still use the older symbols: 📚 contents, 🔥 cheat sheet, 🌟 important (more stars means more important), 🎯 interview one-liner, 🤔 💡 question and answer, ✅ ⚠️ ❌ gives / risk / when not to use, 📍 where else this is covered.

## Concepts

A suggested reading order, from top to bottom.

| Area | File | What it covers |
|---|---|---|
| Approach | [HLD-Category](Concepts/HLD-Category.md) | 10 common problem types and the techniques for each |
| Approach | [numbers](Concepts/numbers.md) | Capacity estimation, latency numbers, base62, throughput vs bandwidth, Little's Law |
| Networking | [networking](Concepts/networking.md) | How to approach a design, HTTP, REST, CDN, GraphQL, gRPC, SSE, WebSockets, load balancers, API gateways |
| Storage | [databases](Concepts/databases.md) | ACID, indexes, SQL vs NoSQL, S3, replication, sharding, 2PC, CDC |
| Storage | [Cassandra](Concepts/Cassandra.md) | Wide-column databases, key design, consistency, Cassandra vs DynamoDB |
| Caching | [Redis_Cache](Concepts/Redis_Cache.md) | Redis data types, cluster, failover, distributed locks, caching strategies |
| Messaging | [Kafka](Concepts/Kafka.md) | Partitions, consumer groups, durability, delivery guarantees, idempotency |
| Messaging | [AWS_SQS](Concepts/AWS_SQS.md) | Visibility timeout, FIFO queues, dead-letter queues, failure scenarios |
| Search | [ElasticSearch](Concepts/ElasticSearch.md) | Inverted indexes, relevance scoring, vector search, keeping search in sync, CQRS |
| Security | [TLS_JWT_Security](Concepts/TLS_JWT_Security.md) | Encryption, hashing, signatures, the TLS handshake, login flow, JWT, refresh tokens |
| AWS | [AWS_Basics](Concepts/AWS_Basics.md) | Region vs AZ, Docker image vs container vs VM, ECS tasks and services, stateless vs stateful, ALB, auto scaling, EC2 vs Fargate, Lambda vs ECS, API Gateway, CloudFront, RDS / Aurora vs DynamoDB, SNS / EventBridge / Kinesis / Step Functions, outbox, idempotency, VPC, security groups, IAM roles and ARNs, OpenSearch |
| AI | [AI_Integration](Concepts/AI_Integration.md) | LLM basics, calling an LLM, RAG, vector search, hybrid search and reranking (grows as lessons are added) |
| AI | [AI_Integration_Progress](Concepts/AI_Integration_Progress.md) | Module and lesson progress for the AI notes |
| Servers | [Servers_Connections](Concepts/Servers_Connections.md) | Ports, sockets, threads, blocking vs event loop, Tomcat / Spring / Node, connection pools, SSE streaming, sizing a chat server |

## Designs

Each design is worked through in the same order:

**Requirements → Estimates → Core entities → APIs → Data model → HLD diagram → Deep dives**

### In depth

These have detailed notes on the hardest parts of the problem.

| System | Main focus | Files |
|---|---|---|
| [Payments](Designs/Payments/) (UPI-style, like Google Pay) | No double payments, slow bank responses, reconciliation, audit, sharding | [Requirements](Designs/Payments/Payments-req.txt) · [Notes](Designs/Payments/Payments-notes.txt) · [Diagram](Designs/Payments/Payments-HLD.png) |
| [WhatsApp](Designs/WhatsApp/) | WebSocket connections, cross-server delivery, offline messages, push notifications, Cassandra | [Requirements](Designs/WhatsApp/whatsapp.txt) · [Notes](Designs/WhatsApp/whatsapp-notes.txt) · [Diagram](Designs/WhatsApp/Whatsapp-hld.png) |
| [YouTube](Designs/YouTube/) | Video storage, transcoding pipeline, codecs, adaptive bitrate streaming, CDN | [Requirements](Designs/YouTube/Youtube-requirement.txt) · [Notes](Designs/YouTube/youtube-concepts.txt) · [Diagram](Designs/YouTube/YT-HLD.png) |
| [Uber](Designs/Uber/) | Finding nearby drivers: geohash, quadtree, PostGIS, Redis GEO | [Requirements](Designs/Uber/uber-requirements.txt) · [Notes](Designs/Uber/Uber-notes.txt) · [Diagram](Designs/Uber/uber-screenshot.png) |
| [Facebook / Instagram feed](Designs/Facebook-Instagram/) | Push vs pull feeds, the celebrity problem, sharding, Kafka fan-out workers | [Requirements](Designs/Facebook-Instagram/Facebook-feed.txt) · [Notes](Designs/Facebook-Instagram/Feed-notes.txt) · [Excalidraw](Designs/Facebook-Instagram/facebook-feed.excalidraw) |
| [Rate Limiter](Designs/Rate-Limiter/) | Five limiting algorithms compared, key scoping, what happens when Redis fails | [Requirements](Designs/Rate-Limiter/RateLimiter-design.txt) · [Algorithms](Designs/Rate-Limiter/RateLimiter-algorithms.txt) · [Notes](Designs/Rate-Limiter/RateLimiter-discussion-notes.txt) · [Diagram](Designs/Rate-Limiter/RateLimiter-hld.png) |

### First pass

These cover the requirements, APIs and data model, with some HLD notes.

| System | Main focus | Files |
|---|---|---|
| [TicketMaster](Designs/TicketMaster/) | Preventing double booking, reservations, distributed locks | [Design](Designs/TicketMaster/ticketmaster.txt) |
| [Dropbox](Designs/Dropbox/) | Large file uploads: chunks, multipart upload, presigned URLs | [Design](Designs/Dropbox/dropbox.txt) |
| [Tinder](Designs/Tinder/) | Profiles, swipes, matches, nearby users | [Design](Designs/Tinder/tinder.txt) · [Excalidraw](Designs/Tinder/tinder.excalidraw) |
| [LeetCode](Designs/LeetCode/) | Problem listing, code submission, rankings | [Design](Designs/LeetCode/leetcode.txt) · [Excalidraw](Designs/LeetCode/leetcode.excalidraw) |

**Not designed yet:** distributed cache or key-value store, search and autocomplete, notifications, URL shortener.

**Viewing diagrams:** "Diagram" links open a PNG on GitHub. To open an `.excalidraw` file, download it and load it at [excalidraw.com](https://excalidraw.com). The editable source for each PNG is in the same folder.
