# AI Integration Notes (System Design interviews)

## Table of contents

Module 1, the LLM as a dependency:
- [1. What a large language model (LLM) is ⭐](#1-what-a-large-language-model-llm-is-)
	- [1.1 From hand-written rules to a learned model](#11-from-hand-written-rules-to-a-learned-model)
	- [1.2 Frozen weights: what they mean for a system](#12-frozen-weights-what-they-mean-for-a-system)
	- [1.3 Parameter count: quality, memory, speed and cost ⭐](#13-parameter-count-quality-memory-speed-and-cost-)
- [2. What an LLM call is: tokens and the context window ⭐](#2-what-an-llm-call-is-tokens-and-the-context-window-)
	- [2.1 Tokens: the unit of latency and cost](#21-tokens-the-unit-of-latency-and-cost)
	- [2.2 Stateless: every turn resends the conversation](#22-stateless-every-turn-resends-the-conversation)
	- [2.3 Where the history lives and who builds the request ⭐](#23-where-the-history-lives-and-who-builds-the-request-)
	- [2.4 What breaks as a chat grows ⭐](#24-what-breaks-as-a-chat-grows-)
- [3. Varying answers and hallucination ⭐](#3-varying-answers-and-hallucination-)
	- [3.1 Same request, different answers](#31-same-request-different-answers)
	- [3.2 Hallucination: confidently wrong](#32-hallucination-confidently-wrong)

Module 2, calling an LLM from the backend:
- [4. A slow LLM call: stream it or queue it ⭐](#4-a-slow-llm-call-stream-it-or-queue-it-)
	- [4.1 Stream when a user is waiting](#41-stream-when-a-user-is-waiting)
	- [4.2 Queue when nobody is waiting](#42-queue-when-nobody-is-waiting)
	- [4.3 Visibility timeout shorter than the LLM call](#43-visibility-timeout-shorter-than-the-llm-call)
	- [4.4 Answering before the background work is done](#44-answering-before-the-background-work-is-done)
- [5. Rate limits, retries and fallback ⭐](#5-rate-limits-retries-and-fallback-)
	- [5.1 Rate limits: the provider limits my account](#51-rate-limits-the-provider-limits-my-account)
	- [5.2 Which errors to retry, and how](#52-which-errors-to-retry-and-how)
	- [5.3 Circuit breaker: failing fast when the provider is down](#53-circuit-breaker-failing-fast-when-the-provider-is-down)
	- [5.4 Fallback: only if I add one](#54-fallback-only-if-i-add-one)
- [6. Prompt structure and caching ⭐](#6-prompt-structure-and-caching-)
	- [6.1 Prompt layout: stable parts first](#61-prompt-layout-stable-parts-first)
	- [6.2 Prompt cache: skipping the re-reading ⭐](#62-prompt-cache-skipping-the-re-reading-)
	- [6.3 Response caches: skipping the call](#63-response-caches-skipping-the-call)

Module 3, RAG and vector DBs:
- [7. RAG and embeddings ⭐](#7-rag-and-embeddings-)
	- [7.1 When to use RAG](#71-when-to-use-rag)
	- [7.2 Embeddings: searching by meaning ⭐](#72-embeddings-searching-by-meaning-)
	- [7.3 Indexing: extract, then chunk](#73-indexing-extract-then-chunk)
	- [7.4 The vector DB is a stored copy ⭐](#74-the-vector-db-is-a-stored-copy-)
- [8. Vector search: exact, approximate and HNSW ⭐](#8-vector-search-exact-approximate-and-hnsw-)
	- [8.1 Exact search, and the B-tree on `user_id`](#81-exact-search-and-the-b-tree-on-user_id)
	- [8.2 ANN: skip vectors, not dimensions](#82-ann-skip-vectors-not-dimensions)
	- [8.3 HNSW ⭐](#83-hnsw-)
	- [8.4 Filters: HNSW can return nothing ⭐](#84-filters-hnsw-can-return-nothing-)
	- [8.5 pgvector or a dedicated vector DB](#85-pgvector-or-a-dedicated-vector-db)
- [9. Better retrieval: hybrid search and reranking ⭐](#9-better-retrieval-hybrid-search-and-reranking-)
	- [9.1 Hybrid search: two searches, one merged list ⭐](#91-hybrid-search-two-searches-one-merged-list-)
	- [9.2 Reranking: re-score the top candidates ⭐](#92-reranking-re-score-the-top-candidates-)
	- [9.3 Keyword index: what keyword search runs on](#93-keyword-index-what-keyword-search-runs-on)
	- [9.4 Where the indexes live: one store or two ⭐](#94-where-the-indexes-live-one-store-or-two-)
	- [9.5 Chunking: bad chunks make bad vectors](#95-chunking-bad-chunks-make-bad-vectors)
- [10. Keeping RAG correct: freshness, permissions, citations, evaluation ⭐](#10-keeping-rag-correct-freshness-permissions-citations-evaluation-)
	- [10.1 Freshness: every change must reach the index](#101-freshness-every-change-must-reach-the-index)
	- [10.2 Permissions: filter at retrieval, from the login ⭐](#102-permissions-filter-at-retrieval-from-the-login-)
	- [10.3 Citations: show the source and check it](#103-citations-show-the-source-and-check-it)
	- [10.4 Retrieval evaluation: knowing it works](#104-retrieval-evaluation-knowing-it-works)

- [11. Related notes](#11-related-notes)

---

**Abbreviations**
- **ANN:** approximate nearest neighbour
- **BM25:** Best Matching 25, a keyword relevance score
- **GPU:** graphics processing unit
- **HNSW:** hierarchical navigable small world
- **IVF:** inverted file
- **JWT:** JSON Web Token
- **LLM:** large language model
- **ML:** machine learning
- **OCR:** optical character recognition, reading text from an image
- **QPS:** queries per second
- **RAG:** retrieval-augmented generation
- **RRF:** reciprocal rank fusion
- **SQS:** Simple Queue Service
- **SSE:** Server-Sent Events
- **TTFT:** time to first token
- **TTL:** time to live, how long a cache entry is kept

---

## 1. What a large language model (LLM) is ⭐

Running example: the job-mail app. It labels mails (rejection, interview, offer), answers "which companies rejected me?" and drafts replies.

### 1.1 From hand-written rules to a learned model

- **Rules** (`if "rejected" in subject`) miss "moving forward with other candidates".
- **Machine learning (ML):** training finds the rules as numbers (weights) from labelled examples, one task per model.
- **LLM:** a model trained on huge amounts of text (web pages, books, code) to predict the next token. Training gives it general language skill, so one model does many tasks, and the prompt chooses which.

A tiny ML rejection model:
```
score = w1 × (has "unfortunately") + w2 × (has "interview") + b
score > 0  ->  rejection
```
- **Design:** the formula, written by a person.
- **Weights (parameters):** `w1`, `w2` and `b`, found by training: it nudges each weight again and again to lower the error on the labelled examples (gradient descent).

**Model:** the design plus its trained weights, stored as a file (7 billion weights × 2 bytes = 14 GB).

**Inference:** running the model on new input.

> [!WARNING]
> A model is not the training algorithm. Training (algorithm + data) produces the weights, and the model is what is left.

**How an LLM answers:** predicting the next token is all it does.
- **One token at a time:** each step reads the prompt plus the answer so far and adds one token. Each step is a classifier over the whole vocabulary (about 100,000 tokens), run in a loop.
- **Why this answers questions:** an answer is the likely continuation of a text that starts with the question, and extra training on instructions and human ratings makes a helpful answer the likely one.
- **What follows:** latency grows with answer length, answers can stream (section 4.1), and each token is likely, not checked for truth (section 3).

### 1.2 Frozen weights: what they mean for a system

After training the weights are fixed, and a call only reads them:
- **Stateless:** it learns nothing from a call, so the system resends the conversation every turn (section 2).
- **No private knowledge:** it knows only its training data up to a cutoff, so my mails go into each request that needs them (section 7).
- **Hallucination:** it looks nothing up, so it can be fluent and wrong (section 3.2).

> [!TIP]
> **Rule:** design around an LLM as a remote text-in, text-out service: slow, billed per token, rate-limited and sometimes wrong.

### 1.3 Parameter count: quality, memory, speed and cost ⭐

**Parameter count:** the number of weights, the model's size (not the size of its training data).
- **Bigger model:** better on hard tasks, but slower, pricier per token, and needs more graphics processing unit (GPU) memory (1.1 trillion × 2 bytes ≈ 2.2 TB).
- **Mixture of experts:** each token uses only a few expert blocks, so compute per token is small, but every block must still fit in memory.
- **Model routing:** a small model for easy, high-volume work (labelling), a large one for hard work (drafting replies).

---

## 2. What an LLM call is: tokens and the context window ⭐

An LLM call is an HTTPS request: text in, text out. Like a request with a JSON Web Token (JWT), it carries all the state.

### 2.1 Tokens: the unit of latency and cost

**Token:** a piece of text, about 4 characters. A 500-word mail is about 650 tokens.
- **Output comes one token at a time,** so a longer answer takes longer.
- **Billing is per token,** input and output priced separately. Output costs more.

> [!TIP]
> **Rule:** tokens are the unit of both latency and cost.

### 2.2 Stateless: every turn resends the conversation

Two turns of the job-mail app:
```
turn 1: [instructions + 20 mails + "which companies rejected me?"]
        -> "Walmart and Acme"
turn 2: [instructions + 20 mails + turn 1 + "draft a reply to the Walmart one"]
        -> the draft
```
- The model knows "the Walmart one" only because turn 1 was sent again.
- So every request grows, and the history is billed again each turn.

**Context window:** the most tokens one request can hold, input and output together. Usually hundreds of thousands.

**Vs a JWT:** both carry all the state, but a JWT stays small and a conversation grows every turn.

### 2.3 Where the history lives and who builds the request ⭐

> [!TIP]
> **Rule:** history lives with whoever builds the request.

- **One machine (Claude Code CLI):** the laptop builds the request, so history stays in `~/.claude/projects/`. This is why CLI chats never show in the Claude app.
- **Many servers (a product):** one server's memory fails, because the next turn may hit another server. Keep history in a shared store keyed by `conversation_id` (DynamoDB or Postgres, Redis for active chats), like login sessions.
- **Builder:** the backend. The browser sends only the conversation ID and the new message. The backend adds history, instructions and mails, calls the LLM and saves the reply.

Request flow:
```
browser -> load balancer -> chat service -> history store (DynamoDB / Redis)
                                         -> prompt = instructions + mails + history + new message
                                         -> LLM API (key held by the backend)
                                         -> save question + answer, return the answer
```
> [!WARNING]
> Never let the browser call the LLM directly. The API key would ship to it, and the user could edit the history and the instructions.

**Two hops:** browser -> backend carries only the new message, backend -> model carries the whole conversation every time. The SSE stream uses the same two hops (section 5.1 of `Servers_Connections.md`).
- The database gives memory and history on every device. It does not save bandwidth: 200,000 tokens is about 800 KB.
- Anything in a chat, even a pasted key, is sent again on every later turn.
- **Trap:** the browser does have storage (`localStorage`). It is not used because it is per-browser, easily wiped and editable by the user.

### 2.4 What breaks as a chat grows ⭐

Example: turn 1 is 14,000 tokens, each turn adds 7,000, and the window is 200,000.
```
turn n          = 14,000 + (n − 1) × 7,000
turn 28         = 203,000      does not fit
turns 1 to 27   ≈ 2.8 million input tokens billed
```
- **Request size and latency** grow linearly.
- **Total cost** grows with turns², because each turn pays again for all the earlier ones.
- **The context window** is fixed, so the chat eventually breaks. Long contexts also lose detail in the middle.

**Prompt caching:** the provider reuses its work on an unchanged prompt start, so repeats cost less and start faster. It saves compute, not network (section 6.2).

**Fixes (Module 2):** trim old turns, summarise them (compaction), fetch only the mails needed, and cache the stable prompt start.

---

## 3. Varying answers and hallucination ⭐

I design the system around the model, not the model. These are its failure modes, and my design must handle them, the way at-least-once delivery in Kafka leads to idempotent consumers.

### 3.1 Same request, different answers

**Problem:** the same mail gets `rejection` on one run and `interview` on the next, or a sentence instead of a label. Labels flip, parsers break and tests turn flaky.

**Why:** each step gives a probability per token, and **sampling** picks one at random by those odds, so a 20% token wins about 1 run in 5.

**Temperature:** how random the pick is. Near 0, the top token almost always wins. Around 0.7, more variety. Even 0 can differ slightly between runs (batching and hardware).

> [!WARNING]
> Temperature controls randomness, not truth. Temperature 0 does not reduce hallucination: the model is then wrong the same way every time.

Defences:
- **Temperature per task:** near 0 for labels and extraction, about 0.7 for drafting.
- **Fixed format:** JSON with allowed values only, validated in code. Retry once, then mark "needs review".
- **Store the first answer:** label once and save it, so a refresh cannot flip it.
- **Tests check meaning,** such as the label, not the exact text.

### 3.2 Hallucination: confidently wrong

**Problem:** "Which companies rejected me?" returns "Walmart, Acme and Google", and I never applied to Google.

**Why:** each step picks a likely token and looks nothing up. When data is missing from the prompt, the model fills the gap with something plausible, and sounds just as sure.

Defences, each closing the gap the one before leaves:
1. **Grounding:** put the mails in the prompt, and allow only answers from them or "not found".
2. **Citations checked in code:** each claim carries a mail ID, and the backend drops claims whose ID it never sent.
3. **Human approval before actions:** the model drafts, the user sends.
4. **Evaluation:** a test set of mails with known answers tracks the error rate (Module 5).

Per job:
- **Labelling 1 million mails a day:** temperature 0, a JSON label validated in code, retry then "needs review", label stored once. No human per mail at this volume, only for failures.
- **Drafting replies:** temperature about 0.7, draft only from the thread, and the user approves before sending.

---

## 4. A slow LLM call: stream it or queue it ⭐

**Problem:** an LLM call takes seconds: a 400-token draft at about 50 tokens a second is 8 seconds. A request that waits holds a thread and connections and can hit a gateway timeout. 1 million labelling calls a day made inline flood the provider and time out the webhooks.

**Two waits:** time to first token (TTFT), the time to read the prompt (usually under a second), and total time, which adds one step per output token.

> [!TIP]
> **Rule:** if a user is waiting, stream. If nobody is waiting, queue.

**Who is waiting:** many calls are started by an event or a schedule (a mail arriving at 3 AM, a weekly summary), and the user sees the stored result later. Ask whether a person is blocked on this call right now.
```
person waiting + long text output (chat, drafts)   -> stream
person waiting + short / structured output         -> normal request (a 20-token label takes under a second)
nobody waiting (events, backfills, schedules)      -> queue (or batch API)
```

### 4.1 Stream when a user is waiting

- **How:** the answer is made one token at a time (1.1), so each token can be sent as soon as it is made, over Server-Sent Events (SSE): browser <- chat server <- LLM API. The user sees words after the TTFT, and the total time is unchanged.
- **Save the full answer** to the history store when the stream ends.
- **Do not stream outputs that must be validated,** such as JSON labels: they can only be checked once complete.
- How the stream holds connections and threads, and its timeouts: sections 5 and 6 of `Servers_Connections.md`.

### 4.2 Queue when nobody is waiting

Labelling new mails in the background, with Amazon Simple Queue Service (SQS):
```
webhook -> SQS (mail_id) -> workers -> LLM -> validate -> store label
                                         | fails N times -> dead-letter queue -> "needs review"
```
- **The queue absorbs spikes,** and the worker count sets the call rate, which keeps it under the provider's rate limit.
- **The webhook only enqueues,** because its sender retries after about 10 seconds without a reply, and an inline LLM call takes longer (section 5.3 of `Servers_Connections.md`).
- **Results are stored, not streamed:** labels go to the database, the user sees progress ("3,000 / 20,000 labelled"), and the chat reads the labels from there.
- **Batch API:** submit thousands of requests and collect the results within hours, at a big discount (about 50% on Anthropic's). It suits backfills, such as a new user's 20,000 old mails.

### 4.3 Visibility timeout shorter than the LLM call

**Problem:** the visibility timeout is 10 seconds and the LLM call takes 20. At 10 seconds SQS shows the message again, another worker takes it, and two LLM calls run for one mail: double cost and double rate-limit use. If every attempt outlasts the timeout, the receive count keeps rising, and a healthy message lands in the dead-letter queue.

> [!WARNING]
> An "already labelled?" check does not stop the double LLM call. At 10 seconds the first worker has not saved yet, so the second worker's check finds nothing (a check-then-act race). Only a visibility timeout longer than the call stops it.

Fixes:
- **Visibility timeout well above the longest call:** an LLM call timeout of say 30 seconds, and a visibility timeout of 2 to 3 minutes.
- **Heartbeat:** for long jobs, the worker extends the timeout while it works (`ChangeMessageVisibility`).
- **Conditional write:** save the label only if none exists for that `mail_id`, so a duplicate never overwrites. This is "store the first answer" from 3.1, and the idempotent consumer from `Kafka.md`.

### 4.4 Answering before the background work is done

**Problem:** 3,000 of 20,000 mails are labelled, and the user asks "which companies rejected me this week?"
- **Say what the answer covers:** "From the 3,000 mails labelled so far". Otherwise a partial answer reads as complete, and the model may guess the rest (hallucination, 3.2).
- **Label what the question needs first:** newest mails first, so "this week" is complete early. Or label this week's few unlabelled mails on the spot, in the chat request.
- **Tell the user when the rest is done,** with a notification or a refresh.

---

## 5. Rate limits, retries and fallback ⭐

The job-mail app so far: two flows share one LLM provider.
```
chat (user waiting):   browser --SSE--> chat service --> history store, labels DB
                                             |
                                             v
                                    shared limiter (Redis) --> LLM provider
                                             ^
labelling (no one):    Gmail --Pub/Sub--> webhook handler --> SQS --> workers --> labels DB
                                                              (workers fetch the mail from the Gmail API first)
```
- **LLM provider:** the company that runs the model on its GPUs and sells it over an HTTPS API (Anthropic, OpenAI, Google). My account (its API key) is billed and rate-limited per token.
- **Same account:** the chat service and the workers use one key, so they share one quota.
- **Webhook handler:** Gmail pushes instead of being polled (a mailbox watch, a Pub/Sub message, a POST to my URL). The handler enqueues and returns 200 at once. The notification has no mail body, so the worker fetches the mail from the Gmail API.

### 5.1 Rate limits: the provider limits my account

**Provider limits:** requests per minute, input tokens per minute and output tokens per minute, per account and model. Long prompts (the resent history) use up tokens long before requests.

**Why more traffic gets rejected:** the quota is fixed. 900k chat tokens + 500k labelling tokens = 1.4 million a minute against a 1 million limit, so about 30% of calls get 429. The provider is healthy: I am over my quota.

**Shared limiter:** a token bucket in Redis that every chat server and worker checks before calling, counting tokens per minute, so 429s rarely happen.
- It limits my outgoing calls to the provider, not the calls coming into my chat server. That is a different limiter: the per-user limit in section 6.3 of `Servers_Connections.md`.
- **Chat gets a reserved share,** and labelling slows first, because its mails can wait in SQS (a bulkhead).

### 5.2 Which errors to retry, and how

The first digit of the status says who failed (the full list is in section 8.1 of `networking.md`):

| Response                  | Who failed                                                  | Retry?                                                             |
|---------------------------|-------------------------------------------------------------|--------------------------------------------------------------------|
| 400, 401, 403, 413, 422   | my request is wrong                                         | no: it fails the same way again                                    |
| 429                       | I am over my quota                                          | yes, after waiting (`retry-after`); the shared limiter prevents it |
| 500, 502, 503, 504, 529   | the provider (529 is Anthropic's non-standard "overloaded") | yes, with backoff; these count towards the circuit breaker         |
| timeout, connection reset | the network or the provider                                 | yes, with backoff                                                  |

**Retry storm:** retrying a 429 at once, 3 times, lands in the same over-quota minute, so the retries fail too and add load. 1.4 million tokens becomes about 2.6 million attempted against 1 million, and over half fail.

> [!WARNING]
> 429 is my quota, not a provider failure. Retrying it at once only adds load. The fix is waiting, plus the shared limiter.

How to retry:
- **Exponential backoff:** the wait doubles after each failure (1, 2, 4 seconds), so the retry load falls and the quota or provider can recover.
- **Jitter:** each wait is random, so workers that failed together do not retry in waves. Use it with backoff (full jitter): `wait = random(0, min(cap, base × 2^attempt))`.
- **Cap attempts and time:** about 3 attempts. Chat gives up within seconds. A worker gives up and lets SQS redeliver later.
- **A retried LLM call is safe but paid again.** What follows it (saving the label, sending the mail) must be idempotent. A broken stream restarts from the start, so the client drops the partial text.

### 5.3 Circuit breaker: failing fast when the provider is down

**Problem:** with the provider down, each call waits for its 20-second timeout, holds an outbound connection, then fails, and the workers keep hitting a provider that is trying to recover.

**Circuit breaker:** code wrapped around every provider call, kept in each server's memory. It never pings the provider: it scores the results of real calls in a sliding window. 5xx, 529, timeouts and connection errors are failures. 400s and 429 are not.
- **Closed:** calls go through and are scored.
- **Open:** when, say, 50% of at least 20 calls in 30 seconds failed. No call is sent: each fails in microseconds, for 30 seconds.
- **Half-open:** after the 30 seconds, a few test calls go through. Success: closed. Failure: open again.
- It stops outgoing calls to the provider, not incoming requests: users get an instant answer instead of a 20-second wait. Libraries: Resilience4j (Java), Envoy (a proxy).

### 5.4 Fallback: only if I add one

With one provider there is nowhere else to go, so the outage plan is a design choice:
- **Degraded mode (one provider):** chat answers at once, "the assistant is unavailable, try again shortly". Labelling needs nothing: the mails wait in SQS.
- **Same model, another endpoint:** for example Claude through AWS Bedrock or Google Vertex AI, with its own infrastructure and quota, and the same prompts.
- **Different provider:** survives a whole-company outage, but prompts behave differently.
- **Smaller model, same provider:** helps when one model is overloaded, not when the provider is down.
- **Fallback output** gets the same schema check and evaluation set, and each answer logs which model produced it.

**LLM gateway:** one internal component that every LLM call goes through. It holds the shared limiter, a circuit breaker per provider, and the routing rule (by task, as in model routing, or by health).

> [!WARNING]
> During an outage, workers that keep pulling and failing raise each message's receive count until healthy mails reach the dead-letter queue. While the circuit is open, workers stop pulling. Set **maxReceiveCount** high enough (section 6 of `AWS_SQS.md`), and redrive the dead-letter queue afterwards.

---

## 6. Prompt structure and caching ⭐

The job-mail app repeats itself in every call:
- **Labelling:** all 1 million daily calls start with the same 1,500 tokens (instructions and examples); only the mail (about 650 tokens) changes.
- **Chat:** each turn resends the instructions, the mails and the whole history (section 2.4); only the last message is new.

Three different things get called "memory" or "cache" here:

|                | Stores                                 | Where                                  | LLM runs?         | Saves                                  |
|----------------|----------------------------------------|----------------------------------------|-------------------|----------------------------------------|
| History store  | the conversation text                  | my backend (DB, or a Claude Code file) | yes               | nothing on cost: it is the memory      |
| Prompt cache   | the model's work on the prompt's start | the provider                           | yes, fresh answer | most repeated input cost, and TTFT     |
| Response cache | whole answers                          | my Redis                               | no                | the whole call, for repeated questions |

> [!WARNING]
> Storing the history in a DB does not make the model read it faster. The model still processes every resent token each turn, and that re-reading is what the prompt cache removes.

### 6.1 Prompt layout: stable parts first

**Request parts:**
- **System prompt:** instructions, rules and output format, identical for every call of a feature.
- **Examples (few-shot):** sample inputs with the right outputs, also identical every call.
- **Data:** this user's mails, stable within one conversation.
- **History:** earlier turns, growing at the end.
- **New message:** changes every call.

> [!TIP]
> **Rule:** order the prompt from most stable to least stable: system prompt, examples, data, history, new message.

### 6.2 Prompt cache: skipping the re-reading ⭐

**Why reading costs anything:** before the first output token, the model runs every input token through all its layers (section 1.1), so input tokens are GPU work and set TTFT.

**Prompt cache:** the provider keeps that work on the prompt's start and reuses it when a later prompt starts with exactly the same bytes; only the new tail is processed.
- **The answer is always generated fresh.** What is skipped is re-reading the old part, not answering.
- **Chat:** turn 5 starts with all of turn 4's prompt, so the whole history is a cached start, every turn, even though every question is new.
- **Labelling:** the 1,500-token start is shared by all calls, so input drops from 2,150 to about 800 full-price tokens per mail (about 63% less).
- **Price (Anthropic):** a cache read costs about 0.1× normal input; a write costs about 1.25× (5-minute cache) or 2× (1-hour cache).
- **Lifetime:** 5 minutes by default, or 1 hour; every hit resets the timer, so busy features stay cached.
- **Scope:** isolated per workspace and never shared across organisations.

**How a hit is matched:** exactly, byte for byte, not by meaning.
- I mark a **cache breakpoint** (`cache_control`), or turn on automatic caching; the provider matches the prompt up to it (tools, then system, then messages).
- The key is a hash of the prompt's start, and the value is the model's working state on it, kept in GPU memory for a short time. Open-source servers (vLLM) hash in blocks of about 16 tokens, so they find the longest matching start.
- Starts below a model-dependent minimum (about 512 to 4,096 tokens) are silently not cached.
- A new entry is readable only once its first response starts streaming, so 100 identical calls fired together all pay full price.

**The model is stateless; the serving layer is not.** The short-lived cache sits near the GPU server that did the work. Routing by the prompt's start (like sticky sessions or consistent hashing) sends turn 5 to it. If turn 5 lands elsewhere, it is a miss: full price, same answer.

**Checking hits:** each response's `usage` has `cache_read_input_tokens` (cheap) and `cache_creation_input_tokens` (newly written). Read tokens stuck at 0 mean something near the start keeps changing, so monitor the cache hit rate.

> [!WARNING]
> Anything that changes per call near the start breaks the cache silently: a timestamp or request ID in the system prompt, the user's name, mails in a different order, a changed tool list. A `Current time: 10:32:05` first line makes every labelling call full price again (about 2.7× the input cost), and only the bill shows it. Put the date after the stable part, at day level, or send the mail's own received date.

### 6.3 Response caches: skipping the call

**Exact cache:** Redis key = user + hash of model, settings and full prompt; a hit needs a byte-identical request.
- In chat it almost never hits, because each turn's full prompt differs. It helps only refreshes and retries.
- For labelling, the label stored once per `mail_id` (section 3.1) is the better form of it.

**Embedding:** a list of numbers representing a text's meaning; similar meanings get nearby vectors (section 7.2).

**Semantic cache:** embed the question, find the closest cached question, and return its answer if the similarity is above a threshold (for example 0.95).
- Embed only the question on its own; the whole conversation would never match.
- **The threshold is the trade-off:** too low gives wrong answers, too high gives almost no hits.
- **Hits come from many people asking the same general question** (a support bot's "how do I reset my password?"), not from one person's chat.
- **Risks:**
  - **False hit:** "rejected me this week" and "last week" are nearly the same vector, so it returns a confident wrong answer.
  - **Privacy:** an entry not keyed by user can show user A's mails to user B.
  - **Stale:** a new rejection makes the cached answer wrong, so invalidate on label change and keep a short TTL.

> [!TIP]
> **Rule:** answer personal, time-dependent questions from my own data, not a cache. "Who rejected me this week?" is a labels DB query; the LLM only phrases the rows.

---

## 7. RAG and embeddings ⭐

The chat sends the latest 20 mails, but the answer can sit in one mail from months ago.
- All 8,000 mails of a user are about 5.2 million tokens, over the context window (section 2.4).
- Keyword search misses it: "salary" does not match "compensation".

**RAG (retrieval-augmented generation):** find the few relevant pieces of my data and put them in the prompt, so the LLM answers from them.
- **The reason is private or fresh data,** not only volume: frozen weights have never seen it (section 1.2).
- **Grounding (section 3.2):** answer only from the retrieved text, say "not found" otherwise, cite the `mail_id` and check it in code.
- **RAG moves the risk from the model to the search:** the wrong chunks give a confident wrong answer.

Two pipelines, one queued and one streamed (sections 4.1 and 4.2):
```
indexing (nobody waiting):  new mail -> SQS -> indexing worker: extract text -> chunk -> embed -> vector DB
query (user waiting):       question -> embed -> vector DB: top-k for this user_id -> prompt -> LLM -> answer + mail_id
```

Terms used from here on:
- **Chunk:** a piece of a document, such as a paragraph or a few hundred tokens. It is plain text.
- **Vector:** a list of numbers, such as `[0.12, -0.70, 0.33, ...]`. Every vector from one embedding model has the same length, for example 1,536.
- **Embed (the verb):** run a text through the embedding model, which returns one vector.
- **Embedding:** the vector the model returned for a text, so "embedding" and "vector" are the same list of numbers. The word stresses that it stands for the meaning of that one text.
- **Embedding model:** the small model that does the embedding (section 7.2).
- **Metadata:** the other fields stored with a chunk, such as `user_id`, `mail_id` and date. They are used for filters, citations and deletes, and are never embedded.
- **Record:** one stored item in the vector DB: the id, the vector, the chunk text and the metadata (section 7.4).
- **Vector DB:** a database that stores records and returns those whose vectors are closest to a given vector.
- **Vector index:** the structure inside the vector DB that makes that search fast (section 8).
- **top-k:** the k closest results, for example 5.

So a chunk is text, an embedding is the vector made from that text, and a record holds both plus the metadata.

### 7.1 When to use RAG

Use it when the LLM needs knowledge it lacks and I cannot send all of it every time:

| Problem         | Why the LLM alone fails                         |
|-----------------|-------------------------------------------------|
| private data    | the model never saw it                          |
| fresh data      | the weights stop at a cutoff                    |
| too much data   | over the context window, or too costly per call |
| proof needed    | the user must see the source                    |
| per-user access | each user may see only their own documents      |

- **Examples:** support bot, company knowledge search, contract search, on-call assistant finding past incidents.
- **Not for small data:** put it all in the prompt and let the prompt cache cover the cost (section 6.2).
- **Not for exact counts or totals:** query the data. "Total of column C" needs every row, and top-k returns a few (the rule in section 6.3).
- **Not for style or format:** change the prompt, or fine-tune.
- **Fine-tuning** changes the weights, so it changes how the model behaves. It is per model, goes stale, cannot delete one mail and cannot cite. **RAG** changes what the model knows for this question.
- **Origin:** named in a 2020 paper (Lewis et al.); the idea is older.

### 7.2 Embeddings: searching by meaning ⭐

**Embedding model:** a small, cheap model, separate from the LLM, that turns a text into one vector (section 6.3).

**Cosine similarity:** how closely two vectors point the same way; near 1 means the same meaning, even with no shared words.

- **Fixed size:** one model always returns the same count of numbers, for 5 words or 500 tokens; only the values differ.
- **Sizing:** 1,536 numbers × 4 bytes is about 6 KB, so 10,000 chunks are about 60 MB.
- **Similarity is not truth:** the closest chunk can still be the wrong one.
- **Useful without an LLM answer** (then it is vector search, not RAG): semantic search, similar mails, near-duplicate detection, clustering, routing, semantic cache.
- **Cheap labelling:** give a new mail the label of its closest labelled mails, and send only unclear ones to the LLM. Measure accuracy first.

> [!TIP]
> **Rule:** embed documents and questions with the same model, and upgrade both together.

> [!WARNING]
> A new embedding model on the query side only gives meaningless scores, because each model has its own coordinate system. With equal vector sizes there is no error, just irrelevant chunks.

**Upgrading without downtime (blue-green):**
1. Build a second index and backfill it through the queue.
2. Write new mails to both indexes meanwhile.
3. Check retrieval quality on the new one.
4. Switch the query model and the index together, then delete the old index.

### 7.3 Indexing: extract, then chunk

Most embedding models take text, so other formats are converted first:

| Format           | How it becomes text                            | What goes wrong                         |
|------------------|------------------------------------------------|-----------------------------------------|
| text, HTML, code | strip markup, split by heading or function     | signatures and quoted replies add noise |
| PDF with text    | PDF parser                                     | tables and columns get scrambled        |
| scans, photos    | OCR                                            | misread characters and numbers          |
| charts, pictures | a vision model writes a caption                | details get missed                      |
| Excel, CSV       | group rows, repeat the header in each chunk    | a row without its header is meaningless |
| audio, video     | speech-to-text with timestamps, frame captions | misheard names, lost visuals            |

Multimodal embedding models can also embed images or audio directly.

**The data never has to fit in one context window.** Plain code splits it first, then each chunk is embedded on its own, in batches. The limit is per request, not per index.
```python
text    = extract_text(mail)                      # plain code
chunks  = split(text, size=500, overlap=50)       # plain code, no model
vectors = embedding_model.embed(chunks)           # one vector per chunk
for n, (chunk, vector) in enumerate(zip(chunks, vectors)):
    vector_db.upsert(id=f"{mail.id}:{n}", vector=vector, text=chunk,
                     user_id=user_id, mail_id=mail.id, date=mail.date)
```
- **Overlap:** each chunk repeats the end of the one before, so a fact on a cut is not lost.
- **Same id on a retry:** the upsert is idempotent, so SQS redelivery adds no duplicates (section 4.3).

### 7.4 The vector DB is a stored copy ⭐

**How one chunk is stored:** one chunk becomes one record:
```
field      example                                      used for
id         m42:3  (mail_id:chunk_no)                    idempotent upsert, delete
vector     [0.12, -0.70, ... 1,536 numbers]             finding the chunk (made from the text only)
text       "Base salary is $180k. Sign-on bonus..."     sending to the LLM
metadata   user_id=7, mail_id=m42, date, sender         filters, citations, deletes
```
- **The record is stored once.** The DB builds indexes over it: a vector index (section 8), a keyword index on the text (section 9.3), and normal indexes on the metadata, such as the B-tree on `user_id`.
- **Payload:** the text plus the metadata. Some DBs call it metadata or attributes.
- **Why metadata stays out of the vector:**
  - A filter must match exactly, and a vector is only approximately similar.
  - IDs and dates carry no meaning, so they add noise.
  - A permission or date can change without re-embedding the chunk.
- **Exception:** text that gives the chunk its meaning, such as the document title and section heading, can be put in front of the chunk before embedding (section 9.5).
- **Metadata can be queried without any vector,** like a normal DB:
  - **Filter only:** all chunks where `mail_id = 7`.
  - **Delete by filter:** remove every chunk of a deleted mail.
  - **Vector search with a filter:** the closest chunks where `user_id = 42` (section 8.4).
- **The LLM never receives vectors:** the vector is only the search key.
- **Built once per mail and saved.** A question is embedded at query time and never stored, so it costs one embedding and one search.
- **It indexes mails, not past questions;** reusing answers is the semantic cache.
- **One shared DB for all users,** always filtered by `user_id`.
- **Backfill:** a new user's 8,000 old mails go through SQS, within the embedding API's rate limit.

> [!WARNING]
> A deleted mail stays in the index, and the chat keeps quoting it. Indexing needs a delete path, not only an insert path.

**Handling a delete:**
- Gmail reports it: send a delete event through the same webhook and queue.
- Delete all chunks of the mail by `user_id` and `mail_id`.
- Clear the other copies: the label, cached answers, and old chat history that the LLM could repeat.
- Run a periodic reconciliation with Gmail, because events can be missed.

---

## 8. Vector search: exact, approximate and HNSW ⭐

Section 7 said "top-k for this user_id". This section shows how the vector DB finds the closest vectors, and when the choice of index matters.

### 8.1 Exact search, and the B-tree on `user_id`

- **Exact search** (also called brute force or flat) compares the query with every candidate vector and keeps the closest.
- **One comparison** is 1,536 multiplications, one per number in the vector.
- **One user is cheap:** 10,000 chunks is about 15 million multiplications, a few milliseconds.
- **A whole corpus is not:** 1 billion chunks is about 1.5 trillion multiplications per question.
- **A B-tree cannot order vectors:** it sorts by one value, and a vector has 1,536 values.
- **A B-tree on `user_id` is plain Postgres,** not part of the vector extension (section 8.5). It narrows the rows first, then exact search runs on what is left:
```sql
CREATE INDEX chunks_user_idx ON chunks (user_id);
SELECT mail_id, text FROM chunks WHERE user_id = $1 ORDER BY embedding <=> $2 LIMIT 5;
```
- **The job-mail app needs no ANN,** because each search covers one user's 10,000 or so rows.

> [!TIP]
> **Rule:** use ANN only when one search covers millions of vectors. If a filter leaves few rows, filter first and search exactly.

### 8.2 ANN: skip vectors, not dimensions

- **ANN (approximate nearest neighbour):** check only a small, promising part of the vectors, and accept that it may miss a true neighbour.
- **It skips whole vectors, never dimensions:** every vector it visits is compared on all 1,536 numbers.
- **Recall:** the share of the true top-k that ANN returns. Exact search has 100%.
- **Measure recall** by running exact search on a sample of questions and comparing the results.
- **A shared corpus is the case for ANN:** in a company knowledge base everyone searches the same 50 million chunks, which is about 77 billion multiplications per question with exact search.
- **What ANN gives up:** some recall, extra memory for the index, and slow builds.

| Index               | Idea                                                          | Trade-off                                           |
|---------------------|---------------------------------------------------------------|-----------------------------------------------------|
| exact (flat)        | compare with every vector                                     | 100% recall, too slow at scale                      |
| IVF (inverted file) | group vectors into clusters, search only the nearest clusters | small index, lower recall, built from existing data |
| HNSW                | a layered graph, walk towards the query                       | best recall for the speed, needs more RAM           |

- **HNSW is the one to learn:** it is the most used index for RAG, and the default in most vector DBs (section 8.3).
- **Work per query:** HNSW visits about 1,000 to 10,000 vectors, even at a billion, and the number grows slowly (about log N).

**Memory:** the raw vectors cost the most, the graph is about 2% on top.

| Vectors    | Raw vectors (6 KB each) | HNSW graph (about 130 B each) |
|------------|-------------------------|-------------------------------|
| 1 million  | 6 GB                    | 130 MB                        |
| 1 billion  | 6 TB                    | 130 GB                        |

- **Beyond one machine,** the index is sharded across machines. For example, shard by `user_id`.

### 8.3 HNSW ⭐

**HNSW (hierarchical navigable small world):** a layered graph of vectors, and the index most vector DBs use by default.
- **Why layers:** a graph with only short links needs long walks and can stop at a node that is not the closest. A few long links in sparse upper layers (the "small world", like a skip list) fix both.
- **How a search works:** each vector is a node linked to near neighbours. The search starts at the sparse top layer, which has few nodes and long jumps, walks towards the query, and drops a layer at each step down to layer 0, which holds every vector.
- **Knobs:** `m` (links per vector) and `ef_construction` (build effort) set the graph quality. `ef_search` (candidates tracked per query) trades recall for speed: higher is better recall and slower.
- **Costs:** the graph and the raw vectors should fit in RAM, inserts and builds are slow, deletes only mark nodes as removed until a cleanup (section 7.4), and results are approximate.

### 8.4 Filters: HNSW can return nothing ⭐

HNSW finds the closest vectors across everything, then applies the metadata filter afterwards (post-filtering).

> [!WARNING]
> HNSW returns the top 40 overall, then `user_id` is filtered. If none of the 40 belong to this user, the result is empty. A new user with 200 chunks in a 50 million index gets nothing, although their chunks exist.

**Fixes:**
- **Filter first:** the B-tree on `user_id`, then exact search on that user's rows (section 8.1). This is what the job-mail app does.
- **Partition:** one index per user or tenant, so a search never sees other users' vectors.
- **Filter-aware search:** some dedicated vector DBs apply the filter while walking the graph (section 8.5).
- **Raise `ef_search`:** helps a little for the cost of speed. It is not a real fix.

### 8.5 pgvector or a dedicated vector DB

**pgvector:** an extension that adds vectors to Postgres.
- **It adds:** the `vector` type, the `<=>` cosine-distance operator, and the HNSW and IVFFlat indexes.
- **Everything else is plain Postgres:** the B-tree, SQL, joins and transactions.

**Dedicated vector DBs** (Qdrant, Pinecone, Milvus, Weaviate) are built only for vector search, with their own metadata (payload) indexes.

- **Move off pgvector when:** the index outgrows RAM, vector search slows the main database, query rate (QPS) is high, heavy filtering needs high recall, or the scale passes tens of millions of vectors.
- **A dedicated DB adds:** native sharding and replication, filter-aware search, more compression, built-in hybrid search (section 9.4) and managed scaling.
- **It costs:** one more system to run, a sync problem with the main DB including the delete path (section 7.4), and no joins or transactions with the app's data.

- **Design for the job-mail app:** pgvector, indexed on `user_id`, sharded by `user_id` as it grows. 1 billion chunks at 6 KB each is about 6 TB.
- **Rough rule:** pgvector is fine up to a few million vectors, and often up to tens of millions.

> [!TIP]
> **Rule:** start with pgvector, and move to a dedicated vector DB when the vector count or the search load hurts the main database.

---

## 9. Better retrieval: hybrid search and reranking ⭐

**Problem:** vector search alone misses exact words (IDs, names) and orders results only roughly, so the right chunk may never reach the prompt.

**Retrieval pipeline** (query time, both searches filtered by `user_id`):
```
question -> vector search  (top 20) --+
question -> keyword search (top 20) --+-> merge (RRF) -> ~30 candidates -> reranker -> top 5 -> LLM
```

### 9.1 Hybrid search: two searches, one merged list ⭐

**Hybrid search:** run a vector search and a keyword search, then merge the two result lists.
- **Why both:** vectors match meaning ("salary" finds "compensation") but blur exact tokens (`REQ-48213` vs `REQ-48231`). Keyword search is the reverse.

**Reciprocal rank fusion (RRF):** the merge. Each chunk scores `1 / (60 + rank)` in each list, the scores are added, and the highest total comes first.
```
chunk A: vector rank 1, keyword rank 3   -> 1/61 + 1/63 = 0.032
chunk B: vector rank 2, not in keyword   -> 1/62        = 0.016   -> A first
```
- **Ranks, not scores:** cosine and BM25 scores use different scales, so they cannot be added.

### 9.2 Reranking: re-score the top candidates ⭐

**Reranker:** a second model that reads the question and one candidate chunk together and scores how relevant it is. The top 5 by that score go to the LLM.
- **Why:** after the merge the right chunk can sit at rank 12 of 30, and only 5 are sent. The first search compares vectors made separately, so its order is rough.
- **Not the merge:** RRF combines the ranks of the two searches. The reranker ignores them and scores each chunk itself.
- **Cost:** one more model call per question (tens to hundreds of milliseconds), paid per call.
- **Failure:** timeout and circuit breaker (section 5.3). If it is down, send the top 5 in RRF order.

> [!TIP]
> **Rule:** retrieve wide and cheap (20 to 50 chunks), rerank, send 3 to 5. Add hybrid when exact-word queries miss, and a reranker when the right chunk is in the top 30 but not the top 5.

### 9.3 Keyword index: what keyword search runs on

**Keyword index:** an inverted index on the chunk text (word -> chunks containing it), built in the same indexing step as the vector.
- **The vector index cannot do it:** it only answers "nearest to this vector", never "contains this word".
- **Not metadata:** metadata fields are exact filters (`user_id`, date). Keyword search reads the text, where an order number or ID actually sits.
- **Known IDs:** if the format is known, extract the value at indexing time into a metadata field such as `order_id` and filter on it exactly. The keyword index covers the rest.
- **One record, three indexes:** vector (nearest), keyword (contains these words), B-tree (metadata filters).

**BM25:** the standard keyword score. Rare words count more, and a short chunk beats a long one with the same match (section 5 of `ElasticSearch.md`). Postgres full-text search ranks with `ts_rank`, the same idea but not BM25 (true BM25 needs an extension such as ParadeDB's `pg_search`).
- **Sparse vectors:** some vector DBs store keywords as vectors that are almost all zeros, still looked up through an inverted index.

### 9.4 Where the indexes live: one store or two ⭐

| Option                          | Indexes live in                               | Pick when                                     | Cost                               |
|---------------------------------|-----------------------------------------------|-----------------------------------------------|------------------------------------|
| A. Postgres with pgvector       | one table: vector, keyword and B-tree indexes | default, per-user data, mid scale             | basic text search                  |
| B. Elasticsearch or OpenSearch  | one index: vector and text fields             | rich text search, huge scale, already running | new system, no joins, ~1 s refresh |
| C. Vector DB plus search engine | two systems                                   | both already exist                            | sync every write and delete        |

- **A vs B:** both keep a vector index and a keyword index in one system. A is a relational DB that also searches (transactions, joins, new rows visible at once). B is a search engine that also stores data.
- **Choosing B on an existing cluster:** first check the RAM for the vectors (HNSW wants them in memory, about 6 GB per million), that the version supports vector search, and that RAG load will not slow the search already running there.
- **Elasticsearch and OpenSearch store vectors** but do not create them. The indexing worker still calls the embedding model (section 10 of `ElasticSearch.md`).

> [!WARNING]
> With two stores, a delete must reach both, or the deleted mail stays searchable. A queued delete event goes to a worker that deletes by `user_id` and `mail_id` in both stores (repeating it is harmless; failures retry, then go to the dead-letter queue). A periodic reconciliation compares both stores with the source of truth and removes leftovers (section 7.4).

> [!TIP]
> **Rule:** start with option A. Move to B when search needs or scale outgrow Postgres, or the company already runs Elasticsearch.

### 9.5 Chunking: bad chunks make bad vectors

The search finds only what a chunk's vector says, and no later step fixes a bad cut.
- **Quoted replies and signatures** repeat in many chunks, so top-5 returns copies: strip them before chunking. A response cache does not fix this, because the search itself returns the copies (section 6.3).
- **Too small** loses context ("Base salary is $180k", whose?): put a header (sender, subject, date) in front of each chunk before embedding.
- **Too big** blurs many topics into one vector: split on paragraphs and headings, about 200 to 500 tokens.
- **Small to big:** search small chunks, then send the LLM the parent mail, found through `parent_id` in the metadata.

---

## 10. Keeping RAG correct: freshness, permissions, citations, evaluation ⭐

Sections 7 to 9 make retrieval work. This section keeps it correct in production, with one checkpoint per risk:
```
indexing   Gmail event (new / changed / deleted) -> SQS -> indexing worker -> vector DB     freshness
query      browser (JWT) -> chat service: user_id from the JWT -> search(user_id)        permissions
           -> rerank -> prompt -> LLM -> answer + mail_ids -> backend checks the ids      citations
offline    eval set -> run retrieval -> recall@5                                          evaluation
```

### 10.1 Freshness: every change must reach the index

The vector DB is a copy (section 7.4), so every change to the source must reach it. Deletes are in 7.4, model upgrades in 7.2.
- **Changed document:** delete all its chunks, then insert the new ones. An upsert by id leaves old extra chunks when the new version is shorter (5 chunks become 3, chunks 3 and 4 stay).
- **Out-of-order events:** store a version or `updated_at`, and skip events older than what is stored.
- **New mail:** searchable only once indexed, so say how fresh the answer is when it matters.
- **Other copies go stale too:** semantic cache entries and chat history that quote an old answer.
- **Reconciliation:** a periodic job compares the index with the source and fixes what events missed.

### 10.2 Permissions: filter at retrieval, from the login ⭐

**Problem:** one shared index holds every user's mails, so a wrong filter puts user B's mails in user A's answer.
- **`user_id` comes from the verified JSON Web Token (JWT),** never from the request body and never from the LLM.
- **Never enforce access in the prompt:** "only use user 7's mails" is a request, not a control, and prompt injection (text in a mail that the model obeys) can override it.
- **Anything in the prompt can leak,** so filter before building it.
- **Shared documents:** store `allowed_groups` on each chunk and filter on overlap with the user's groups. An access change updates metadata, with no re-embedding.
- **Strict tenant isolation:** one index per tenant (section 8.4). Caches are keyed by user too (section 6.3).

> [!WARNING]
> The `user_id` filter is the only wall between users. Take it from the authenticated session, apply it on every search (both legs of hybrid search), and enforce it in code, not in the prompt.

### 10.3 Citations: show the source and check it

- **Label each chunk** in the prompt with its id (`[m42]`), and ask the model to cite after each claim (grounding, section 3.2).
- **Check in the backend:** a cited id that was never sent means an invented source, so drop the claim or flag the answer.
- **Link each citation** to the mail, so the user can verify it.
- **Not found:** if the best reranker score is below a threshold, say "I couldn't find this" instead of letting the LLM guess.

### 10.4 Retrieval evaluation: knowing it works

**Eval set:** 50 to 200 real questions, each with the mail that holds the answer, like unit tests for retrieval.

**Recall@5:** the share of eval questions whose right chunk is in the top 5.
- **Measure answer quality separately:** correct and grounded, checked by human sampling or a second LLM as a judge.
- **Low recall:** fix retrieval. **High recall but wrong answers:** fix the prompt or the model.
- **Run it on every retrieval change,** like tests in CI. Production signals (thumbs down, "not found" rate) show what the set misses.

> [!TIP]
> **Rule:** decide every retrieval change (chunk size, hybrid, reranker) by recall@5 and answer quality on a fixed eval set, not by feel.

---

## 11. Related notes

- [`Redis_Cache.md`](Redis_Cache.md): shared state and caching, where chat history can live
- [`TLS_JWT_Security.md`](TLS_JWT_Security.md): JWT, the stateless request that an LLM call resembles
- [`Servers_Connections.md`](Servers_Connections.md): sockets, threads, pools and SSE for the chat server
- [`numbers.md`](numbers.md): capacity estimation, for token and cost estimates
- [`MCP_Notes.md`](../../AsheeshBalotra/MCP_Notes.md): MCP and agents in depth
- [`AWS_SQS.md`](AWS_SQS.md): queues, idempotency and the dead-letter queue for the indexing and labelling workers
- [`ElasticSearch.md`](ElasticSearch.md): inverted index, BM25 and vector search in a search engine
- [`AWS_Basics.md`](AWS_Basics.md): Amazon OpenSearch Service, the managed search engine
