# Message Queues, At-Least-Once Delivery and Dead-Letter Queues

**Date:** 2026-12-23 · **Category:** System Design

## What it is
A **message queue** (Amazon SQS, RabbitMQ, Google Pub/Sub, or Kafka used as a log) sits
between a *producer* that creates work and a *consumer* that does it. The producer drops a
message and moves on; consumers pull messages and process them at their own pace. A
**dead-letter queue (DLQ)** is a side queue where messages go after failing too many times,
so they stop blocking or looping forever.

## Why it matters
- **Decoupling:** the checkout API can accept an order even if the email or invoicing
  service is down; work waits in the queue.
- **Load levelling:** a traffic spike fills the queue instead of overwhelming workers;
  you scale consumers based on queue depth.
- **Failure isolation:** a single malformed "poison" message is parked in the DLQ instead
  of crashing workers in a retry loop.

## How it works
- **Ack/delete after success.** A consumer receives a message, processes it, then
  acknowledges (deletes) it. If the consumer crashes before acking, the message becomes
  visible again (SQS calls this the *visibility timeout*) and is redelivered.
- That makes most queues **at-least-once**: the same message can arrive twice. Consumers
  must be **idempotent**, e.g. store processed message IDs or use upserts keyed on a
  business ID, so a duplicate doesn't charge a customer twice.
- **Retry limit → DLQ.** Track how many times a message was received (SQS: a redrive
  policy with `maxReceiveCount`; RabbitMQ: a dead-letter exchange). Beyond the limit, move
  it to the DLQ with the error attached.
- **Ordering** is usually not guaranteed across a whole queue. When it matters, use
  FIFO queues or partition by key (Kafka partitions, SQS FIFO message groups).
- **Operate the DLQ:** alert when it's non-empty, inspect messages, fix the bug, then
  replay ("redrive") them to the main queue. A DLQ nobody watches is just data loss with
  extra steps.
- Make the visibility timeout longer than your worst-case processing time, or the message
  will be redelivered while the first consumer is still working on it.

## Example
A small in-memory simulation of the consumer loop: retries, a poison message going to the
DLQ, and an idempotent consumer ignoring a duplicate delivery.
```python
from collections import deque

MAX_RECEIVES = 3
queue = deque([
    {"id": "m1", "body": {"order": 101, "amount": 250}},
    {"id": "m2", "body": {"order": 102, "amount": "abc"}},   # poison message
    {"id": "m3", "body": {"order": 103, "amount": 90}},
    {"id": "m1", "body": {"order": 101, "amount": 250}},     # duplicate delivery
])
dead_letter_queue, receive_count, processed_ids, ledger = [], {}, set(), []

def handle(msg):
    if msg["id"] in processed_ids:
        print(f"{msg['id']}: duplicate, skipped")
        return
    amount = float(msg["body"]["amount"])          # ValueError for "abc"
    ledger.append((msg["body"]["order"], amount))
    processed_ids.add(msg["id"])
    print(f"{msg['id']}: charged {amount}")

while queue:
    msg = queue.popleft()
    receive_count[msg["id"]] = receive_count.get(msg["id"], 0) + 1
    try:
        handle(msg)                                # success = ack
    except Exception as exc:
        if receive_count[msg["id"]] >= MAX_RECEIVES:
            dead_letter_queue.append({**msg, "error": repr(exc)})
            print(f"{msg['id']}: moved to DLQ after {MAX_RECEIVES} attempts")
        else:
            print(f"{msg['id']}: failed (attempt {receive_count[msg['id']]}), will retry")
            queue.append(msg)                      # no ack -> redelivered later

print("ledger:", ledger)
```
Output:
```
m1: charged 250.0
m2: failed (attempt 1), will retry
m3: charged 90.0
m1: duplicate, skipped
m2: failed (attempt 2), will retry
m2: moved to DLQ after 3 attempts
ledger: [(101, 250.0), (103, 90.0)]
```
(In a real system, `processed_ids` lives in a database with a unique constraint, not in memory.)

## Takeaway
Queues buy you decoupling and resilience, but assume every message can arrive twice and
some will never succeed: make consumers idempotent, cap retries, and monitor the DLQ.
