# AI Integration Progress (System Design interviews)

## Table of contents

- [1. Module overview](#1-module-overview)
- [2. What each module covers](#2-what-each-module-covers)
	- [2.1 Module 1: The LLM as a dependency](#21-module-1-the-llm-as-a-dependency)
	- [2.2 Module 2: Calling an LLM from the backend](#22-module-2-calling-an-llm-from-the-backend)
	- [2.3 Module 3: Retrieval-augmented generation and vector DB](#23-module-3-retrieval-augmented-generation-and-vector-db)
	- [2.4 Module 4: Tools, workflows, agents and MCP](#24-module-4-tools-workflows-agents-and-mcp)
	- [2.5 Module 5: Safety, quality and operations](#25-module-5-safety-quality-and-operations)
	- [2.6 Module 6: Mock interviews](#26-module-6-mock-interviews)
	- [2.7 Side topics taught in chat](#27-side-topics-taught-in-chat)
- [3. Related notes](#3-related-notes)

---

**Abbreviations**
- **DLQ:** dead-letter queue
- **HNSW:** hierarchical navigable small world, a graph index for vector search
- **MCP:** Model Context Protocol, a standard for exposing tools to an agent
- **RAG:** retrieval-augmented generation
- **SQS:** Simple Queue Service (AWS)
- **SSE:** Server-Sent Events

---

## 1. Module overview

Status values:
- **Done:** taught and written in `AI_Integration.md`.
- **In progress:** a module with some lessons done and others still to teach.
- **Previewed in chat** and **Crash course in chat:** explained in chat only, not taught as a lesson and not in the notes.
- **Parked:** skipped on purpose, to come back to.
- Lessons for Modules 4 to 6 are the plan, and may change.

| Module | Lesson | Topic                                                                   | Status               | Notes section |
|--------|--------|-------------------------------------------------------------------------|----------------------|---------------|
| 1      | 1      | What a large language model (LLM) is                                    | Done                 | 1             |
| 1      | 2      | Tokens, the context window, stateless calls                             | Done                 | 2             |
| 1      | 3      | Varying answers and hallucination                                       | Done                 | 3             |
| 2      | 1      | Slow calls: stream with SSE or queue with SQS                           | Done                 | 4             |
| 2      | 2      | Rate limits, retries, circuit breaker, fallback                         | Done                 | 5             |
| 2      | 3      | Prompt layout, prompt cache, response caches                            | Done                 | 6             |
| 2      | 4      | Cost estimation                                                         | Parked               | none          |
| 3      | 1      | RAG and embeddings                                                      | Done                 | 7             |
| 3      | 2      | Vector search, HNSW, filters, pgvector vs dedicated DB                  | Done                 | 8             |
| 3      | 3      | Chunking, keyword index, hybrid search, reranking                       | Done                 | 9             |
| 3      | 4      | Freshness, permissions, citations, retrieval evaluation                 | Done                 | 10            |
| 4      | 1      | Tool calling and the agent loop                                         | Previewed in chat    | none          |
| 4      | 2      | Workflow vs agent: who picks the next step                              | Not taught           | none          |
| 4      | 3      | Agent guardrails: step limits, allowed tools, argument checks, approval | Not taught           | none          |
| 4      | 4      | MCP: how tool lists reach the agent                                     | Previewed in chat    | none          |
| 4      | 5      | An agent inside a system design (state, queues, long tasks)             | Not taught           | none          |
| 5      | 1      | Security: prompt injection, least privilege, PII, secrets               | Crash course in chat | none          |
| 5      | 2      | Output guardrails: structured output, schema checks, content checks     | Not taught           | none          |
| 5      | 3      | Quality: evals for retrieval, answers and agents                        | Crash course in chat | none          |
| 5      | 4      | Operations: observability, cost levers, fault-tolerance table           | Crash course in chat | none          |
| 6      | 1      | Mock interview: a design question with follow-ups                       | Not started          | none          |
| 6      | 2      | Weak-spot review                                                        | Not started          | none          |

---

## 2. What each module covers

### 2.1 Module 1: The LLM as a dependency

Done, in notes (sections 1 to 3).
- What an LLM is, frozen weights, and parameter count as a cost and speed trade-off.
- Tokens, the context window, and why every call is stateless.
- Where the chat history lives, what breaks as a chat grows, and why answers vary and hallucinate.

### 2.2 Module 2: Calling an LLM from the backend

Done, in notes (sections 4 to 6).
- Streaming with Server-Sent Events (SSE) vs queues with Simple Queue Service (SQS).
- Rate limits: 429, backoff with jitter, circuit breaker, fallback, `maxReceiveCount` and the dead-letter queue (DLQ).
- Prompt layout, the prompt cache and response caches.
- **Parked:** lesson 4, cost estimation.

### 2.3 Module 3: Retrieval-augmented generation and vector DB

Done.
- **Lesson 1, done (section 7):** what RAG is, embeddings, the indexing and query paths, delete paths, re-indexing with a new model.
- **Lesson 2, done (section 8):** exact vs approximate search, hierarchical navigable small world (HNSW) in depth, the post-filter trap, pgvector vs a dedicated vector DB.
- **Lesson 3, done (section 9):** chunking fixes, the keyword index and BM25, hybrid search with reciprocal rank fusion, where the keyword index lives (Postgres, Elasticsearch or both), and reranking.
- **Lesson 4, done (section 10):** freshness (changed documents, out-of-order events, reconciliation), permissions from the JWT, citations checked in code, retrieval evaluation with recall@5.

### 2.4 Module 4: Tools, workflows, agents and MCP

Previewed in chat only.
- **Previewed:** an agent is an LLM called in a loop by your code, a tool is a name, a description and a JSON schema, and the LLM never runs anything.
- **Previewed:** how Model Context Protocol (MCP) tool lists reach the agent through `tools/list` and `tools/call`.
- **To do:** workflow vs agent, agent guardrails (step and token limits, allowed tools, argument validation, idempotent tools, human approval), and where an agent fits in a system design.
- `MCP_Notes.md` is still not learned.

### 2.5 Module 5: Safety, quality and operations

Crash course in chat only.
- **Covered briefly:** prompt injection defences, PII redaction, per-user filters enforced in the backend, secrets, audit log.
- **Covered briefly:** the fault-tolerance table, eval sets for retrieval and generation, cost levers.
- **To do:** output guardrails (structured output, schema validation, content checks), then each topic as a lesson with a design example.

### 2.6 Module 6: Mock interviews

Not started.
- A full design question, such as the job-mail app, with follow-up questions.
- A review of weak spots from the mock.

### 2.7 Side topics taught in chat

Not part of the plan, and not in the notes.
- Database writes from many SQS consumers: direct DB vs a CRUD service, lost updates, atomic updates, optimistic and pessimistic locks, isolation levels, deadlocks.
- Two-phase commit (2PC) vs saga.
- The 14 interview questions with short answers, and the quick terms recap.

---

## 3. Related notes

- [`AI_Integration.md`](AI_Integration.md): the AI integration notes written so far
- [`AWS_SQS.md`](AWS_SQS.md): queues, visibility timeout and DLQ
- [`ElasticSearch.md`](ElasticSearch.md): inverted index, BM25 and vector search in a search engine
