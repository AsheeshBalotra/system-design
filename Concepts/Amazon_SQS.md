# Amazon SQS Notes (System Design interviews)

**Abbreviations**
- **DLQ:** dead-letter queue
- **FIFO:** first in, first out
- **SNS:** Simple Notification Service
- **SQS:** Simple Queue Service

Amazon SQS (Simple Queue Service): a managed message queue that workers pull from. Related: `Kafka.md` (log-based streaming, offsets), `Redis_Cache.md` (lighter messaging).

## Contents

1. What SQS is and why it exists
2. Message lifecycle and the "commit"
3. Visibility timeout
   - 3.1 Heartbeat: extending the visibility timeout
4. Standard vs FIFO queues (important)
   - 4.1 How FIFO guarantees the order
5. How workers pull messages: polling / batching (important)
6. Dead-letter queue (DLQ)
7. Delivery guarantees and idempotency (important)
8. Concurrency and race conditions
9. Failure scenarios
10. Common patterns
11. SQS vs other services
12. Mistakes card + practice questions

## Cheat sheet

The model (section 1):
- Producer → [ SQS queue ] ← workers **pull** (poll over HTTPS; nothing is pushed). One consumer per message. No replay (deleted = gone). No offsets.

Lifecycle (section 2):
- ReceiveMessage (get message + receipt handle; hidden for the visibility timeout) → process → DeleteMessage (the "commit").
- Crash / too slow / failed delete → timeout expires → the message reappears → another worker gets it.

Guarantees (sections 4 and 7):
- Standard: at-least-once, best-effort order, nearly unlimited throughput.
- FIFO (first in, first out): strict order per MessageGroupId, 5-minute deduplication, lower throughput.
- At-least-once means duplicates → idempotent consumers (unique event id, upsert, atomic claim, idempotency key).

Visibility timeout, default 30 s, up to 12 h (section 3):
- Too short → the message reappears while worker 1 is still busy → two workers on one message. Too long → slow recovery after a crash.
- Extend with ChangeMessageVisibility for long jobs. For Lambda consumers AWS suggests at least 6× the function timeout.

DLQ (dead-letter queue) (section 6):
- After maxReceiveCount failed receives the message moves to the DLQ. Alarm on DLQ depth; fix; redrive. Give the DLQ longer retention.

Concurrency (section 8):
- By design one visible copy at a time, but the timeout can expire, a delete can fail, or an internal duplicate can occur.
- Protect correctness: atomic claim on a unique id, optimistic locking / versions, atomic DB updates, FIFO group per entity.

Operations (section 5):
- Long polling (20 s), batches of 10, scale workers on backlog per worker, alarm on ApproximateAgeOfOldestMessage and DLQ depth.

SQS vs Kafka in one line (section 11):
- SQS = per-message ack, retries + DLQ built in, no replay, nothing to size.
- Kafka = replay, huge throughput, many consumer groups, you build retries.

Top mistakes (section 12):
- Thinking receive removes the message · deleting before processing · visibility timeout shorter than the job · no DLQ · assuming no duplicates · one MessageGroupId for everything.

## General definitions: idempotency vs deduplication

Remember these throughout the notes:
- **Idempotency:** an operation is idempotent if doing it once or many times has the **same** effect as doing it once (e.g. `SET status = 'SHIPPED'`).
- **Deduplication:** detecting that an item was already seen (usually by its unique id) and **skipping** the repeat, so it is processed only once.
- Idempotency is the **goal**, and deduplication is **one way** to reach it.

See also: the full idempotency vs deduplication comparison table in "General definitions" at the top of `Kafka.md`.

---

## 1. What SQS is and why it exists

SQS (Simple Queue Service) is a fully managed message **queue** based on a **pull** mechanism: a producer sends messages, and a pool of workers **pulls** them by polling the queue (the queue never pushes messages to workers).
```
Producer ──send──▶ [ SQS queue ] ◀──poll── Worker 1 / Worker 2 / Worker N
```

What it gives you:
- **Decoupling:** the producer doesn't wait for, or know about, the consumers.
- **Buffering / load leveling:** spikes pile up in the queue instead of crashing the workers.
- **Retries + failure handling:** a failed message goes back to the queue and, after repeated failures, to a dead-letter queue.
- **No servers to run:** it scales automatically; messages are stored durably across multiple Availability Zones.

Each message is processed by **one** consumer. SQS is a queue: not a stream (Kafka / Kinesis) and not pub/sub (SNS, Simple Notification Service).

---

## 2. Message lifecycle and the "commit"

**Q:** In Kafka we had a committed offset that says "this message is processed". What is the equivalent in SQS?

**A:** There is **no** offset. The equivalent is DeleteMessage: you acknowledge each message **individually** by deleting it. There is no bookmark in a log: the queue simply stops returning a message once it is deleted.

The lifecycle:
```
1. ReceiveMessage           → returns the message + a RECEIPT HANDLE
                              the message becomes INVISIBLE (the visibility timeout starts)
2. Worker processes it      → the side effect happens (DB write, email, payment)
3. DeleteMessage(receipt handle)
                            → the message is removed permanently        ← this is the "commit"
```

- The **receipt handle** is a token tied to **that** receive. Receiving the same message again gives a **new** handle; always delete with the most recent one.
- **Risk:** receiving a message does **not** remove it. Only an explicit DeleteMessage does. That is how retries work, and also why duplicates can happen.
- Order matters, exactly like Kafka's commit:
```
Process, THEN delete  → at-least-once (crash in between → redelivery, possible duplicate)   ← the right default
Delete, THEN process  → at-most-once (crash in between → the message is LOST)
```

**If a message is never deleted:** nothing special has to fail.
- When the visibility timeout expires it becomes visible again and another worker receives it.
- Each receive increments ApproximateReceiveCount; when that passes maxReceiveCount, SQS moves the message to the DLQ.

Kafka vs SQS, how acknowledgement differs:

|                              | Kafka                                                     | SQS                                                    |
|------------------------------|-----------------------------------------------------------|--------------------------------------------------------|
| Unit of acknowledgement      | An **offset** in a partition (cumulative)                 | **One** message, deleted by its receipt handle         |
| Where "done" is recorded     | `__consumer_offsets` (a position per group and partition) | In the queue itself: the message is simply removed     |
| If one message keeps failing | Everything behind it in that partition waits              | The message reappears; **other** messages keep flowing |
| Replay                       | Yes (reset the offset)                                    | No (deleted = gone)                                    |
| Retries / DLQ                | You build them (retry topics, dead-letter topic)          | Built in (visibility timeout, maxReceiveCount, DLQ)    |

- Kafka commits are cumulative: committing 5 means "everything before 5 is done", so the position cannot move past a failing message.

Both are at-least-once, so both need idempotent consumers.

**Interview one-liner:** "SQS has no offsets. After processing, the consumer deletes the message using its receipt handle: that is the acknowledgement. If it crashes or is too slow, the visibility timeout expires and the message is redelivered, so SQS is at-least-once and the consumer must be idempotent. Unlike a Kafka partition, a failing message doesn't block the others."

---

## 3. Visibility timeout

The window after a receive during which the message is hidden from other consumers.
- Default 30 seconds; configurable from 0 seconds to 12 hours; changeable per message with ChangeMessageVisibility.
- **Too short** → the message reappears while worker 1 is still processing it → a second worker picks it up → duplicate / concurrent processing.
- **Too long** → if a worker crashes, the message stays hidden for a long time → slow recovery.
- **Rule of thumb:** set it comfortably above the real processing time (for Lambda consumers AWS recommends at least 6× the function timeout).
- **Long or variable jobs:** run a **heartbeat**: the worker keeps extending the timeout with ChangeMessageVisibility while it works.
- **Backoff trick:** on a failure the worker can set a longer visibility timeout so the message is retried later, not immediately.

**Example** (a job that sometimes takes 5 minutes, sometimes 10 seconds): don't set 6 minutes for everything. Use a short timeout (say 30–60 s) and extend it with a heartbeat while the job is running. A crashed worker is then detected within about a minute, while a slow job never loses its message.

### 3.1 Heartbeat: extending the visibility timeout while a job runs

**What it is:** a heartbeat means the worker periodically tells SQS "I'm still working on this message" by calling ChangeMessageVisibility to push the message's visibility timeout further out while it processes. It is not a built-in SQS feature: it is a **pattern** you implement in the worker.

**Why it is needed:** a fixed timeout is either too short (duplicates) or too long (slow recovery), see section 3. The heartbeat removes the dilemma: use a **short** timeout and keep **extending** it only while the worker is alive and working.

How it works (base timeout 30 s, heartbeat every 10 s):
```
t=0    receive message                       hidden until t=30
t=10   heartbeat → set timeout to 30 s       hidden until t=40
t=20   heartbeat → set timeout to 30 s       hidden until t=50
t=28   job finishes → DeleteMessage          done
```

- If the worker crashes at t=25: no more heartbeats → the timeout expires at t=40 → the message reappears → another worker takes it.

Details:
- ChangeMessageVisibility **resets** the timeout to N seconds from the moment you call it (it does not add N to the old value).
- The total cannot exceed 12 hours from the original receive.
- Typical rhythm: heartbeat about every third of the timeout, setting it back to the full timeout.

Risks:
- **Zombie heartbeat:** if the main work hangs but the heartbeat thread keeps running, the message is never released. Set a maximum total processing time, or tie the heartbeat to real progress.
- **The message already reappeared:** if a heartbeat call fails (stale receipt handle), another worker may now have it: stop, treat the work as lost, and rely on idempotency.
- **Cost:** every extension is an API call, so don't heartbeat every second.

**Risk of confusion:** not the same as Kafka's heartbeat. A Kafka consumer heartbeats to the **group coordinator** to stay in the group; the SQS heartbeat extends the **lease** on one message.

**Interview one-liner:** "SQS has no built-in heartbeat. For long or variable jobs I keep a short visibility timeout and extend it periodically with ChangeMessageVisibility while the worker is alive; a crash stops the heartbeats so the message reappears quickly, and a slow job doesn't get duplicated."

---

## 4. Standard vs FIFO queues (important)

|            | Standard                                 | FIFO                                                |
|------------|------------------------------------------|-----------------------------------------------------|
| Throughput | Nearly unlimited                         | Limited (see below)                                 |
| Ordering   | Best-effort (can arrive out of order)    | Strict, within a MessageGroupId                     |
| Duplicates | At-least-once (rare duplicates possible) | Deduplication within a 5-minute window              |
| Queue name | Any                                      | Must end in `.fifo`                                 |
| Use it for | Most workloads                           | When order matters per key (per account, per order) |

- FIFO throughput: about 300 messages/s per API action, 3,000 with batching; a high-throughput mode raises it (check current limits).

**Q:** What is the difference between a Standard and a FIFO queue? How is delivery order guaranteed in a FIFO queue?

**A:** A Standard queue gives best-effort ordering and at-least-once delivery with nearly unlimited throughput. A FIFO queue guarantees the order of messages **within a message group** and de-duplicates sends, at the cost of lower throughput. How the order is kept is explained in 4.1.

### 4.1 How FIFO guarantees the order

How it works:
- The producer sets a **MessageGroupId** on every message. SQS keeps the messages of one group in the order it received them (each send returns a SequenceNumber).
- SQS hands them out strictly in that order. While a message of a group is **in flight** (received, not yet deleted, timeout not expired) it will **not** hand out the next message of that group to another consumer: the next one is released only after the earlier one is **deleted**.
- If a message fails or its visibility timeout expires, it goes back to the **front** of its group and is delivered again **before** the later messages, so the order is preserved on retry.
- Different groups are independent, so they are processed in **parallel**. Order is guaranteed per group, **not** across the whole queue.

Two groups processed side by side:
```
Group A:  A1 → A2 → A3        Group B:  B1 → B2
  consumer 1 takes A1  (A2, A3 wait until A1 is deleted)        consumer 2 takes B1 at the same time (B2 waits)
  A1 deleted → A2 released → ...
```

What FIFO also gives:
- **Deduplication:** a repeated send with the same MessageDeduplicationId (or an identical body, if content-based deduplication is on) within 5 minutes is dropped. A duplicate arriving later gets through.
- A single ReceiveMessage can return several messages of the same group (up to 10), still in order, and you must process them in order.
- A DLQ for a FIFO queue must also be FIFO.

**Picking the group id:** use the entity whose events must stay in order (customerId, orderId, accountId).
- Too coarse (one id for everything) → no parallelism: one message at a time.
- Too fine (a unique id per message) → ordering you don't actually get.

Risks, the limits of the guarantee:
- **Order** = the order in which SQS **receives** the sends. Two producers sending concurrently to the same group have no defined order between them; one producer sending sequentially keeps its order.
- **Head-of-line blocking:** a message that keeps failing blocks the rest of **its** group until it succeeds or moves to the DLQ (other groups keep going).
- **Parallelism** = the number of distinct group ids.
- **Throughput** is lower than Standard because order needs coordination (a high-throughput mode raises the limits; check current numbers).
- A consumer that crashes before deleting still causes a redelivery; deduplication only covers repeated **sends**.

**When to use which:** Standard for most work (idempotent, order-insensitive jobs). FIFO when order matters per entity (account transactions, status updates per order): choose the group id = that entity.

---

## 5. How workers pull messages: polling / batching (important)

**Q:** How does a worker get to know there is a message in the queue?

**A:** It does **not** get told: it **asks**. SQS is **pull-based**: the queue never pushes a message to a worker. Each worker runs a polling loop:
```
while true:
    messages = sqs.ReceiveMessage(queueUrl, MaxNumberOfMessages=10, WaitTimeSeconds=20)
    for m in messages:
        process(m)
        sqs.DeleteMessage(queueUrl, m.receiptHandle)
```

If the queue is empty the call returns nothing (or waits, with long polling) and the worker asks again.

**Q:** What is the communication channel between the worker and the queue?

**A:** Plain HTTPS API calls to the SQS endpoint, made with the AWS SDK and signed with IAM (Identity and Access Management) credentials. There is **no** persistent connection and no socket the queue pushes on: each ReceiveMessage is an ordinary request / response. The "barrier" between the two is just the SQS API:
```
Producer ──HTTPS SendMessage──▶ SQS ◀──HTTPS ReceiveMessage── Worker
                                 ▲
                                 └──HTTPS DeleteMessage────── Worker
```

Short polling vs long polling:
- **Short polling:** returns immediately, even if the queue is empty. It samples only some servers, so it can return empty even when messages exist. Many empty requests (you pay per request).
- **Long polling:** the request **waits** up to WaitTimeSeconds (max 20 s) for a message to arrive. It queries all servers. Far fewer empty responses, and a message is picked up as soon as it arrives.
- Long polling is the recommended default. It is the closest SQS gets to being "notified": the request stays open until a message shows up (or 20 s pass), then the worker immediately asks again.

Where batching is used (fewer API calls = cheaper + higher throughput):
- **SendMessageBatch:** the producer sends up to 10 messages in one call.
- **ReceiveMessage:** a worker fetches up to 10 messages in one call (MaxNumberOfMessages).
- **DeleteMessageBatch:** the worker deletes up to 10 messages in one call.
- **Risk:** in a batch call some entries can fail while others succeed: inspect the failed entries and retry them.
- **Risk:** messages received together share the same visibility-timeout clock, so the whole batch must be processed (or the timeout extended) in time.

Other consumers:
- **Lambda:** you don't write the loop. An event source mapping polls the queue for you, groups messages into batches and invokes the function.
- **SNS → SQS:** SNS **pushes** messages into the queue, but your workers still **pull** from the queue.
- **Autoscaling:** more workers = more parallel pollers = the backlog drains faster.

**Why pull instead of push:** a worker asks only when it has capacity (natural **backpressure**); the queue doesn't have to track worker health or connections; a slow worker simply polls less often and its messages wait safely in the queue.

**Interview one-liner:** "SQS is pull-based over plain HTTPS: workers call ReceiveMessage in a loop, usually with long polling of up to 20 seconds so empty responses and cost stay low. Send, receive and delete can each be batched up to 10 messages per call. Nothing is pushed to the workers, which gives natural backpressure."

---

## 6. Dead-letter queue (DLQ)

A normal queue designated as the destination for messages that keep failing. The source queue has a **redrive policy**: after a message has been received maxReceiveCount times without being deleted, SQS moves it to the DLQ.
- **Purpose:** stop **poison messages** (messages that always fail) from looping forever and wasting workers.
- **Practice:** alarm on DLQ depth → inspect and fix the cause → **redrive** messages back to the source queue.
- Give the DLQ a **longer** retention than the source queue (the message's age is measured from its original send time).
- A FIFO queue needs a FIFO DLQ. The DLQ must live in the same account and region.
- **Risk:** set maxReceiveCount high enough that a short downstream outage doesn't push healthy messages into the DLQ.

---

## 7. Delivery guarantees and idempotency (important)

- Standard queue: **at-least-once**. Order is not guaranteed and duplicates are possible (a retry after a timeout, or a rare internal duplicate).
- FIFO reduces duplicates caused by **producer** retries (deduplication window), but a consumer that crashes before deleting still causes a redelivery.
- So consumers must be **idempotent**: de-duplicate on a unique business event id, use upserts / SET operations, pass idempotency keys to external APIs.
- The "seen" record must be as durable as the side effect (a DB unique constraint, not an in-memory set).
- Same ideas as the idempotent consumer in section 8.2 of `Kafka.md`.

---

## 8. Concurrency and race conditions

**Q:** Can one message be delivered to multiple workers at the same time? What about race conditions?

**A:** By design **no**: when a worker receives a message, SQS hides it for the visibility timeout. But **in practice** two workers can end up processing the same message at the same time: SQS promises at-least-once, not "exactly one worker at a time".

How concurrent delivery happens:
1. **The visibility timeout expires while worker 1 is still working** (most common):
```
t=0   Worker 1 receives M            (invisible for 30 s)
t=30  timeout expires, worker 1 is still busy (slow DB, GC pause, big job)
t=31  Worker 2 receives M            ← both now process M at the same time
t=40  Worker 1 finishes, deletes     (possibly with a stale receipt handle)
t=45  Worker 2 finishes, deletes
```

2. **A rare internal duplicate** (standard queues): SQS stores copies of each message on several servers. If one server is unavailable during a receive or delete, a copy can stay behind and be delivered again even though nothing timed out.
3. **A failed delete:** the worker finishes but the delete call fails (network). The message reappears and a second worker handles it.

FIFO queues remove most duplicate risk (deduplication, one in-flight message per group), but case 1 can still happen there if the timeout expires.

Race conditions to watch for:
- **Same message, two workers:** both charge the card → a double side effect.
- **Check-then-act on dedup:** both check "have I processed evt-9001?", both see "no", both proceed → dedup defeated.
- **Different messages, same entity:** "debit 10" and "credit 20" for one account, handled concurrently by different workers → a lost update / wrong balance.
- **Out-of-order messages (standard queue):** "status = SHIPPED" arrives before "status = PAID" → stale state overwrites newer state.
- **Stale receipt handle:** worker 1 deletes with an old handle after worker 2 re-received the message → the delete may not remove the message (behaviour differs by queue type) → more reprocessing.

How to handle them:
1. **Prevent the overlap:** timeout well above processing time; heartbeat with ChangeMessageVisibility for long jobs; delete with the most recent receipt handle.
2. **Make the check atomic** (fixes check-then-act): don't read-then-write. Claim atomically:
```
INSERT INTO processed_events(event_id) VALUES ('evt-9001');     -- unique constraint: one worker wins, the other conflicts and skips
```

   - Alternatives: a DynamoDB conditional write (`attribute_not_exists(event_id)`) or Redis `SET key NX` with a TTL (time to live).
   - Put the claim and the side effect in **one** transaction when the store allows it.
3. **Protect the data, not the delivery:** optimistic locking / versions (`UPDATE ... WHERE id = ? AND version = ?`); atomic operations (`balance = balance + 100` in the database, not read-modify-write in app code); conditional updates so an older message cannot overwrite newer state.
4. **Use ordering where it matters:** a FIFO queue with MessageGroupId = the entity id serializes work per entity (cost: parallelism = number of group ids).
5. **Idempotency everywhere:** unique event ids, upserts, idempotency keys for external APIs.
6. **Distributed locks only as a last resort:** slow, can expire mid-work, and need fencing tokens to be safe.

**Mental model:** SQS gives **delivery** semantics (at-least-once, one visible copy at a time, but overlap is possible). **You** provide **correctness** semantics (idempotent, atomic, versioned operations) so overlapping or repeated delivery cannot corrupt data.

**Interview one-liner:** "SQS hides a received message for the visibility timeout, but it is at-least-once, so the same message can still be processed concurrently if the timeout expires, a delete fails, or an internal duplicate occurs. I prevent most overlap with a proper timeout and heartbeat, and make processing safe with an atomic claim on a unique event id, optimistic locking for updates, and FIFO message groups when per-entity ordering matters."

---

## 9. Failure scenarios

1. **Worker crashes before processing finishes.**
   - What happens: no delete → timeout expires → message reappears → another worker processes it.
   - Result: a safe retry, just a delay.
2. **Worker processes, then crashes before deleting.**
   - What happens: the same; the message reappears and is processed again.
   - Result: a **duplicate** side effect unless the work is idempotent.
3. **Worker processes, calls delete, and the delete request fails** (network error).
   - What happens: the message is still in the queue and reappears.
   - Result: a duplicate. Check the delete result; be idempotent.
4. **Processing takes longer than the visibility timeout.**
   - What happens: the message reappears while worker 1 is still working; worker 2 starts it too.
   - Result: two workers on one message. Use a longer or extended timeout (heartbeat) + idempotency.
5. **Worker 1 finishes after the timeout and deletes with an old receipt handle** while worker 2 already received it.
   - What happens: the stale handle may not remove the message, so it can be processed again.
   - Do: use the most recent receipt handle; keep timeouts above processing time.
6. **A poison message that always fails.**
   - What happens: never deleted → reappears until maxReceiveCount → DLQ.
   - Result: other messages are unaffected (unlike a Kafka partition). Alarm on the DLQ.
7. **A batch delete (up to 10) partly fails.**
   - What happens: some messages are deleted, others are not.
   - Do: inspect the failed entries and retry; the undeleted ones come back.
8. **Lambda consumer.**
   - What happens: success for the batch → SQS deletes the batch. An error → the **whole** batch returns.
   - Do: use partial batch responses (ReportBatchItemFailures) so only the failed messages return.
9. **The downstream is down.**
   - What happens: every message fails and reappears, burning toward the DLQ.
   - Do: back off with ChangeMessageVisibility, add a circuit breaker, pause consumers; raise maxReceiveCount so an outage does not flood the DLQ.
10. **FIFO queue: one message in a group fails.**
    - What happens: that group is **blocked** until it succeeds or moves to the DLQ; other groups continue.
    - Do: choose group ids carefully; configure a DLQ.

**Key difference to explain:** Kafka's commit is cumulative and positional: one failing message holds back everything after it in that partition, so you build retry / dead-letter topics yourself. SQS's ack is per message: a failed message goes back and the rest proceed; retries and the DLQ are built in.

---

## 10. Common patterns

| Pattern                      | How                                                                            |
|------------------------------|--------------------------------------------------------------------------------|
| Work queue / background jobs | API enqueues, workers process (email, image resize, order processing)          |
| Load leveling                | The queue absorbs spikes; workers drain at a steady rate                       |
| Fan-out                      | SNS → several SQS queues, one per consumer (see section 14 of `Kafka.md`)      |
| Retry with backoff           | Increase the delay with ChangeMessageVisibility on repeated failures, then DLQ |
| Priority                     | Separate queues per priority; workers poll the high-priority one first         |
| Large payloads               | Payload in S3, a pointer in the message                                        |
| Scheduled / delayed work     | Delay up to 15 minutes; for longer use EventBridge Scheduler or Step Functions |

---

## 11. SQS vs other services

- **SQS vs Kafka:** SQS = simple managed queue, per-message ack + retry, no replay, nothing to size. Kafka = replay, very high throughput, many independent consumer groups, per-key ordering; you manage partitions and failure handling.
- **SQS vs SNS:** queue (pull, one consumer) vs pub/sub (push, many subscribers, stores nothing). Often combined: SNS → SQS.
- **SQS vs RabbitMQ:** the same queue idea; RabbitMQ is self-managed with richer routing, SQS is managed and simpler.
- **SQS vs Kinesis:** Kinesis is a stream (ordered per shard, replay, several consumers); SQS is a queue.
- **SQS vs EventBridge:** EventBridge routes events by rules to many targets; SQS buffers work for consumers.

---

## 12. Mistakes card + practice questions

| Wrong                                       | Right                                                                                  |
|---------------------------------------------|----------------------------------------------------------------------------------------|
| "Receiving a message removes it"            | Only DeleteMessage removes it; a receive just hides it for the visibility timeout      |
| "SQS has offsets like Kafka"                | No offsets: the ack is deleting each message individually                              |
| "Delete first, then process"                | Process first, then delete; otherwise a crash loses the message                        |
| "A message is never processed twice"        | At-least-once: duplicates happen (timeout expiry, failed delete, internal duplicate)   |
| "One visible copy means no race conditions" | Overlap still happens; use atomic claims, versions and idempotency                     |
| "A failing message blocks the queue"        | Not in a standard queue: it reappears and the others flow. In FIFO it blocks its group |
| "One MessageGroupId is fine"                | All messages then run one at a time; parallelism = number of group ids                 |
| "No DLQ is needed"                          | A poison message would loop forever; always set a DLQ and alarm on it                  |

Practice questions:

**Q1:** A worker processes a message but crashes before deleting it. What happens next, and why is that a problem?

**A:** It reappears after the visibility timeout and another worker processes it again; without idempotency you get a double side effect (two emails, two charges).

**Q2:** Messages are processed twice in production and no workers are crashing. Likely cause and fix?

**A:** The visibility timeout is shorter than processing time, so the message reappears mid-processing. Raise or extend the timeout (heartbeat) and make the consumer idempotent.

**Q3:** How do you stop a single bad message from stalling your pipeline?

**A:** A DLQ with maxReceiveCount: after that many failed receives it leaves the main queue; alert on and investigate the DLQ.

**Q4:** Per-customer ordering at moderate throughput: which queue type, and what limits parallelism?

**A:** FIFO with MessageGroupId = customerId. Parallelism = the number of distinct customers in flight (one message per group at a time).

**Q5:** The backlog keeps growing. How do you diagnose it?

**A:** Check ApproximateAgeOfOldestMessage and backlog per worker; look for slow processing, a slow downstream, too few workers, a timeout causing reprocessing, or a poison-message loop; scale workers, fix the dependency, tune the timeout.

**Q6:** A job takes 5 minutes sometimes and 10 seconds other times. How do you set the visibility timeout?

**A:** A short base timeout plus a heartbeat that extends it while the job runs.

**Q7:** When would you choose Kafka over SQS?

**A:** Replay or reprocessing, many independent consumers of the same stream, very high throughput, or per-key ordering at scale.

**Q8:** Design the email-sending path of a notification system with SQS. Failure modes?

**A:** API → SQS (with a dedup / idempotency key) → email workers → provider. Failure modes: duplicate sends (idempotency key), provider outage (backoff + DLQ), poison messages (DLQ + alarm), timeout shorter than the send (extend it), spikes (queue buffers, scale workers).

**Interview one-liner:** "SQS is a managed work queue: a consumer receives a message, it becomes invisible for the visibility timeout, and it must be explicitly deleted, otherwise it reappears. That gives at-least-once delivery, so consumers must be idempotent. I'd add a DLQ for poison messages, use long polling, autoscale on backlog and oldest-message age, and use FIFO with a message group id only when per-key ordering is needed."
