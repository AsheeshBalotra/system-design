# Servers and Connections Notes (System Design interviews)

## Table of contents

- [1. Port, socket and connection ⭐](#1-port-socket-and-connection-)
- [2. Threads and blocking ⭐](#2-threads-and-blocking-)
	- [2.1 Thread-per-connection server](#21-thread-per-connection-server)
	- [2.2 Event loop: non-blocking with epoll](#22-event-loop-non-blocking-with-epoll)
	- [2.3 Context switching: what thousands of threads cost](#23-context-switching-what-thousands-of-threads-cost)
- [3. Server software: who blocks and who does not ⭐](#3-server-software-who-blocks-and-who-does-not-)
	- [3.1 Tomcat, Netty and BEAM: what they are](#31-tomcat-netty-and-beam-what-they-are)
	- [3.2 Is thread-per-request still used?](#32-is-thread-per-request-still-used)
	- [3.3 WhatsApp: 2 million connections per server](#33-whatsapp-2-million-connections-per-server)
- [4. Pools: thread, outbound HTTP and database ⭐](#4-pools-thread-outbound-http-and-database-)
	- [4.1 Pool exhaustion](#41-pool-exhaustion)
- [5. SSE between the browser, the chat server and the LLM ⭐](#5-sse-between-the-browser-the-chat-server-and-the-llm-)
	- [5.1 How an SSE stream starts](#51-how-an-sse-stream-starts)
	- [5.2 Timeouts: total vs idle](#52-timeouts-total-vs-idle)
	- [5.3 Webhooks: the sender's timeout](#53-webhooks-the-senders-timeout)
- [6. Designing a chat server that does not fill up ⭐](#6-designing-a-chat-server-that-does-not-fill-up-)
	- [6.1 What one request holds, and for how long](#61-what-one-request-holds-and-for-how-long)
	- [6.2 Sizing with Little's Law](#62-sizing-with-littles-law)
	- [6.3 Overload protection](#63-overload-protection)
- [7. Related notes](#7-related-notes)

---

**Abbreviations**
- **JVM:** Java Virtual Machine
- **LLM:** large language model
- **MVC:** model-view-controller
- **SSE:** Server-Sent Events
- **TCP:** Transmission Control Protocol
- **TLS:** Transport Layer Security

---

## 1. Port, socket and connection ⭐

Running example: a chat server that streams large language model (LLM) answers to browsers over Server-Sent Events (SSE), and reads and writes chat history in a database. It holds hundreds of open streams at once, each talking to the LLM and the database. To keep it from filling up and freezing, I need to know what each stream holds.

**Start from C++ on Linux:** `open("file.txt")` returns a **file descriptor**, a small integer that names something the OS keeps open for my process. I call `read()` and `write()` on it.

**Socket:** a file descriptor for the network. `read()` and `write()` on it receive and send data over the network instead of a disk.

**Port:** a number from 0 to 65535. The IP address picks the machine, and the port picks which process on it gets the data. The chat server says "give me everything that arrives on port 8080".

Two kinds of socket on a server:
- **Listening socket:** one per port (8080). It only accepts new clients.
- **Connected socket:** one per client, created by `accept()`. All of that client's request and response data goes through it.

**How one port holds 50,000 clients:** the OS tells connections apart by four values: client IP, client port, server IP and server port. The server side is always `:8080`, but every client has its own IP and port pair, so each connection is unique.

**Connection:** a Transmission Control Protocol (TCP) link between two sockets. Opening one costs a handshake: one network round trip for TCP, plus one or two more for Transport Layer Security (TLS, the S in HTTPS). Over the internet that is tens of milliseconds, so connections are reused, which is what a pool is for.

---

## 2. Threads and blocking ⭐

**Thread:** one path of execution inside a process, like `std::thread`. Each has its own stack: Linux reserves about 8 MB per thread by default, the Java Virtual Machine (JVM) about 1 MB. The OS scheduler shares the CPU cores between threads.

**Blocking:** a thread calls `read()` on a socket with no data yet, and the OS puts it to sleep until data arrives. A sleeping thread uses no CPU, but it still holds its stack and its slot in the thread pool.

### 2.1 Thread-per-connection server

The simplest server: one thread per client.
```cpp
int listen_fd = socket(...); bind(listen_fd, 8080); listen(listen_fd);
while (true) {
    int client_fd = accept(listen_fd);            // sleeps until a client connects
    std::thread([client_fd] {
        read(client_fd, request);                 // sleeps until the request arrives
        call_llm_and_stream(client_fd);           // sleeps between tokens: about 8 s
        close(client_fd);
    }).detach();
}
```
- Fine for 100 clients.
- **Risk:** 10,000 clients means 10,000 mostly sleeping threads: gigabytes of stacks, and a kernel context switch every time a token wakes one.

### 2.2 Event loop: non-blocking with epoll

**Event loop:** one thread watches all the sockets and asks the OS which ones have data right now (**epoll** on Linux, **kqueue** on macOS). It never waits on a single connection.
```cpp
while (true) {
    int n = epoll_wait(ep, ready, ...);           // sleeps until ANY socket has data
    for (int i = 0; i < n; ++i)
        handle_a_little(ready[i]);                // e.g. forward one token, never wait
}
```
One thread serves thousands of connections, because the work per event is tiny and the waiting is done by the OS for all sockets at once.

### 2.3 Context switching: what thousands of threads cost

- **A blocked thread uses no CPU:** the scheduler skips it until its socket has data.
- **Memory:** each OS thread reserves a stack. 10,000 streams in Java means about 10,000 × 1 MB reserved.
- **Switches on wake-up:** each token arrival wakes a thread, and each wake-up is a kernel context switch (microseconds each, plus lost CPU caches). Across thousands of streams, that adds up.
- **Event loop:** moving between connections is a function call inside one thread, with no kernel switch.
- **Virtual threads (Java 21 and later):** switching is a cheap swap inside the JVM, not a kernel switch.

> [!TIP]
> **Rule:** an LLM call is I/O-bound: the server waits for seconds and works for microseconds. So the limits are connections, threads and memory, not CPU.

---

## 3. Server software: who blocks and who does not ⭐

These are ready-made versions of the two loops in section 2.

| Software                                    | What it is                                         | Model                                 | Does a stream hold a thread? |
|---------------------------------------------|----------------------------------------------------|---------------------------------------|------------------------------|
| **Tomcat**                                  | Java web server: accepts connections, runs my code | thread pool, 200 threads by default   | yes, in the classic setup    |
| **Spring MVC**                              | Java web framework on Tomcat                       | thread-per-request, blocking          | yes                          |
| **Spring MVC + virtual threads** (Java 21+) | blocking code with cheap JVM threads               | blocking code, event-loop cost        | no: the JVM parks it         |
| **Spring WebFlux on Netty**                 | reactive Java framework                            | event loop, about one thread per core | no                           |
| **Node.js**                                 | JavaScript runtime                                 | one event loop                        | no                           |
| **Flask / Django (sync)**                   | Python frameworks                                  | a process or thread per request       | yes                          |
| **FastAPI (async)**                         | Python framework                                   | event loop (asyncio)                  | no                           |

- **Spring MVC:** MVC stands for model-view-controller (MVC), the pattern of controllers handling requests. Here it just means classic blocking Spring.
- **Blocking depends on the framework model, not on SSE.** The same stream costs one sleeping thread on Spring MVC and almost nothing on Netty, Node or virtual threads.

### 3.1 Tomcat, Netty and BEAM: what they are

**Tomcat:** a Java program that runs the accept loop for me. It listens on a port, parses each request into HTTP, takes a thread from its pool, calls my Java code (such as a Spring controller) and writes the response. Spring Boot embeds it, so `java -jar app.jar` starts a Tomcat server. Jetty and Undertow do the same job.

**Netty:** a lower-level, non-blocking networking library (an event loop). WebFlux and many other systems are built on it.

**BEAM:** the virtual machine that runs Erlang and Elixir, as the JVM runs Java. Ericsson built it for telephone switches, which handle huge numbers of calls and must not go down.
- **Tiny processes:** about 2 to 3 KB each, against about 1 MB for an OS thread stack, scheduled onto one OS thread per CPU core.
- **Isolation:** processes share no memory and only send messages. A supervisor restarts a crashed process without touching the others.
- **Fair scheduling:** each process runs for a small slice, so one busy connection cannot starve the rest.

### 3.2 Is thread-per-request still used?

Yes, for most services: Spring Boot (Spring MVC on Tomcat) by default, Django, Rails and Flask. It works because most requests are short:
```
1,000 requests/s × 20 ms = 20 threads busy      -> 200 threads is plenty
1,000 requests/s × 8 s   = 8,000 threads busy   -> exhausted (LLM streams, chat, WebSocket)
```
**The modern fix for long requests:** blocking-style code on cheap threads, such as Go goroutines, Java virtual threads (Spring Boot 3.2 and later: `spring.threads.virtual.enabled=true`) and Erlang processes. Or an event loop: Node, Netty.

> [!TIP]
> **Rule:** what matters is how long each request holds its thread, not the framework. Short requests are fine on Tomcat. Long-held connections need an event loop or lightweight threads.

### 3.3 WhatsApp: 2 million connections per server

WhatsApp's chat servers, as publicly described, run Erlang on BEAM, built from ejabberd (an open-source chat server). One Erlang process per connected phone looks like thread-per-connection but costs about as much as an event loop. In 2012 they reported about 2 million connections on one server. Discord made a similar choice with Elixir on BEAM.

How big 2 million is:
- **C10K:** in 1999, 10,000 connections on one server was a known hard problem. 2 million is 200 times that.
- **Memory:** 2 million × 1 MB thread stacks = 2 TB, impossible. 2 million × about 3 KB Erlang processes ≈ 6 GB, plus socket buffers and user state.
- **Defaults:** Tomcat holds 8,192 connections, and a Linux process opens 1,024 sockets until the limit is raised. WhatsApp tuned the OS heavily.
- **Why it works:** most phones are idle most of the time, and an idle connection costs memory but almost no CPU. The limit is memory per connection plus messages per second.
- **In an estimate:** 100 million concurrent users / about 1 million connections per server (with headroom) ≈ 100 connection servers.

---

## 4. Pools: thread, outbound HTTP and database ⭐

**Pool:** a fixed set of costly things, created once, then borrowed and returned per request, because creating them on every request is too slow.

**Thread pool,** for example Tomcat's 200 threads.
- Each request borrows a thread.
- When all are busy, new requests wait in a queue, and are refused once the queue fills.
- Tomcat accepts up to 8,192 connections by default, more than its threads. The OS also caps open sockets per process, often 1,024 until raised.

**Outbound HTTP pool,** from my service to the LLM API.
- Kept-open TLS connections, so each LLM call skips the handshake.
- Defaults are often small: Apache HttpClient 4 allows 20 in total and 2 per host.
- **HTTP/2** runs many requests over one connection at once (often about 100 streams), so the limit becomes concurrent streams, not connections.

**Database connection pool,** for example HikariCP, default 10.
- Small because each database connection is costly on the database side: Postgres runs one OS process per connection and allows 100 by default (`max_connections`).
- **Rule across the fleet:** instances × pool size must stay under the database limit. 20 instances × 10 = 200, over Postgres's 100.

### 4.1 Pool exhaustion

A request asks for a connection and none is free, so it waits (HikariCP waits 30 seconds by default, then throws an error). Requests pile up behind it, and the service looks frozen while the CPU sits idle.

> [!WARNING]
> With an 8-second LLM stream, the smallest pool runs out first. With default settings, an outbound pool of 20 caps one instance at 20 concurrent LLM calls, and everything past that queues inside my own service.

---

## 5. SSE between the browser, the chat server and the LLM ⭐

General SSE, WebSocket and long-polling mechanics are in sections 10.2 and 10.5 of `networking.md`. This section is what changes when the stream carries LLM tokens.

### 5.1 How an SSE stream starts

SSE is one normal HTTP request whose response stays open while data is pushed down it in pieces. The client starts it, like any API call.

Hop 1, browser to chat server:
```
POST /conversations/42/messages      {"text": "Draft a reply to Walmart"}

HTTP/1.1 200 OK
Content-Type: text/event-stream

data: {"token": "Dear"}
data: {"token": " Ms."}
data: {"token": " Rao,"}
data: [DONE]
```
- **`Content-Type: text/event-stream`** is the response header that tells the client more data is coming on this response.
- The server sends the headers but does not finish the response. It writes a `data:` line whenever it has new tokens, and closes at the end.
- The browser reads the body as it arrives, with `fetch()` and a stream reader, or with the `EventSource` API (GET only).

**Hop 2, chat server to LLM API:** the same thing, with the chat server as the client. It sends an HTTPS POST with `"stream": true`, the provider answers with `text/event-stream`, and the chat server writes each token straight into hop 1's open response.
```
browser <-- SSE <-- chat server <-- SSE <-- LLM API
```
So one chat message is two chained HTTP responses, both open for the whole answer, and holds one inbound and one outbound connection the whole time. These are the two hops of `AI_Integration.md` section 2.3: hop 1 can carry only the new message, hop 2 always carries the whole conversation.

### 5.2 Timeouts: total vs idle

| Kind          | What it cuts                               | Typical default                                                            |
|---------------|--------------------------------------------|----------------------------------------------------------------------------|
| Total timeout | the whole request, however much data flows | AWS API Gateway: about 29 to 30 s                                          |
| Idle timeout  | only when no bytes flow for N seconds      | AWS Application Load Balancer: 60 s (configurable); nginx proxy read: 60 s |

- **A stream survives an idle timeout:** every token resets the idle timer. In silent gaps the server sends a heartbeat (a comment line such as `: ping`) every 15 seconds or so.
- **A buffering gateway breaks SSE:** it waits for the whole response before passing anything on, so nothing streams and the request dies at its total timeout. Route streams through the load balancer, not a buffering gateway. AWS has been adding streaming to API Gateway, so check the current docs.
- **Proxies must not buffer:** nginx needs buffering turned off for SSE paths, or it holds the tokens and releases them all at the end.
- **Long polling by comparison:** the server answers before the timeout (after about 25 seconds, possibly empty), and the client asks again at once. It works anywhere, but costs a new request each cycle.
- **If a stream is cut,** `EventSource` reconnects by itself. For an LLM answer, the client can instead fetch the saved answer from the history store.

### 5.3 Webhooks: the sender's timeout

A webhook flips the direction: someone else's server calls mine, so their timeout applies.
- **Gmail:** notifications come through Google Pub/Sub, which POSTs to my endpoint. Without a 2xx inside the acknowledgement deadline (10 s by default), Pub/Sub retries. GitHub also allows about 10 seconds.
- **Calling the LLM inside the handler** (8 to 20 s): the sender times out and retries, the handler runs again, and two LLM calls run for the same mail. Under load the retries pile up into a retry storm.

> [!WARNING]
> A webhook handler only checks the request, enqueues the ID and returns 200 in milliseconds. The slow LLM call runs in a worker behind a queue, and the worker skips IDs it has already processed, because retries still deliver duplicates. The full queue design (workers, dead-letter queue, visibility timeout) is section 4 of `AI_Integration.md`.

---

## 6. Designing a chat server that does not fill up ⭐

### 6.1 What one request holds, and for how long

One chat message, step by step:
```
t = 0            request arrives                    holds: inbound socket
t = 0 to 20 ms   load history from DB               holds: DB connection (20 ms)
t = 20 ms to 8 s stream tokens from LLM to client   holds: outbound LLM connection (8 s)
t = 8 s          save the answer to DB              holds: DB connection (10 ms)
```

> [!TIP]
> **Rule:** hold each scarce resource only while using it. Never keep a DB connection or an open transaction during the LLM stream.

**The common mistake: the DB pool breaks before the threads.** Spring MVC on Tomcat (200 threads, DB pool of 10), a transaction open from the start of the request to the end of a 10-second stream, 30 messages a second:
```
concurrent chats:  30/s × 10 s             = 300
threads:           200                      -> would fail at 200
DB pool:           10, each held for 10 s   -> fails first, at 10 concurrent chats (1 chat/s gets through)
```
The database is idle the whole time: its connections are held, not used. Fix them in this order:
- **Short transactions:** load the history and release (20 ms), stream with no DB connection, then save in a new short transaction. DB use becomes 30/s × 2 × 10 ms ≈ 0.6 busy connections, so a pool of 10 is plenty.
- **Threads:** virtual threads or WebFlux on Netty for the 300 concurrent streams.
- **Outbound LLM pool:** a default of 20 caps one instance at 20 LLM calls, so raise it or use HTTP/2.

> [!WARNING]
> Before counting threads, check what each request holds and for how long. The smallest pool held the longest breaks first.

### 6.2 Sizing with Little's Law

Concurrent = arrival rate × time each one is held (section 11 of `numbers.md`):
```
traffic: 50 chat messages/s

LLM streams:     50/s × 8 s               = 400 open at once   -> 400 inbound sockets + 400 LLM calls
DB connections:  50/s × 2 queries × 10 ms = 1 busy on average  -> a pool of 10 is plenty
threads (MVC):   400 needed, Tomcat has 200                    -> exhausted
```
- **Pick a model where waiting is free:** WebFlux, Node, or Spring MVC with virtual threads.
- **Size the outbound LLM pool** (or HTTP/2 streams) to at least the expected concurrency per instance.

### 6.3 Overload protection

1. **Cap concurrent streams per instance** with a counter or semaphore (say 1,000). Past that, fail fast with `503` or `429` and a `Retry-After` header instead of queuing forever.
2. **Per-user rate limit,** such as a token bucket in Redis, so one user cannot take every stream.
3. **Global LLM limiter:** the provider limits requests per minute and tokens per minute. This is often the real ceiling, below what the servers can hold.
4. **Timeouts everywhere:** for borrowing a pool connection, for the LLM call and for the whole stream, so a stuck call frees what it holds.
5. **Bulkheads:** separate pools and limits for live chat and background work (such as labelling 20,000 mails), so the background job cannot starve chat.
6. **Cancel on disconnect:** when the user closes the tab, cancel the LLM call. It stops paying for tokens and frees the connection.
7. **Scale on connections, not CPU:** a server holding 1,000 streams shows about 5% CPU. Autoscale on concurrent streams.

> [!TIP]
> **Rule:** LLM calls are long and I/O-bound, so hold scarce resources only while using them, size pools with Little's Law, run the chat server on non-blocking I/O, and shed load early with a concurrency cap and rate limits.

---

## 7. Related notes

- [`networking.md`](networking.md): SSE, WebSocket, long polling and webhooks in general (section 10), load balancers and API gateway (section 11)
- [`numbers.md`](numbers.md): Little's Law and capacity estimation (section 11)
- [`AI_Integration.md`](AI_Integration.md): the LLM side of the chat server
- [`Redis_Cache.md`](Redis_Cache.md): Redis for rate limits and shared state
- [`AWS_SQS.md`](AWS_SQS.md): queues, retries and idempotency for background LLM work
