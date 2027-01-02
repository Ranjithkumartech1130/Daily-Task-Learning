# Backpressure and Load Shedding: Staying Up Under Overload

**Date:** 2027-01-02 · **Category:** System Design

## What it is
Every service has a maximum rate it can handle. When work arrives faster than
that, two techniques keep it alive:
- **Backpressure:** the busy component signals upstream to **slow down**, for
  example by blocking a producer when a bounded queue is full, or by the TCP
  window shrinking.
- **Load shedding:** the service deliberately **rejects** some requests early
  (e.g. `503` or `429` with `Retry-After`) so it can serve the rest well.

## Why it matters
Without them, an overloaded service queues everything. Queues grow, memory climbs,
every request waits longer, clients time out and **retry**, which adds even more
load. The service ends up busy doing work nobody is waiting for any more, and it
can fall over completely. A fast, cheap "no" is far better than a slow failure
for everyone.

## Key points
- **Bound every queue and buffer.** An unbounded queue only hides overload until
  memory runs out.
- **Reject early and cheaply**, before expensive work like DB calls or model
  inference.
- **Shed by priority:** drop background jobs, analytics or
  free-tier traffic before checkout or login requests.
- **Respect deadlines:** if a request has already waited longer than the client's
  timeout, drop it instead of processing it.
- **Signal clearly:** `503` / `429` with `Retry-After` so well-behaved clients
  back off (see exponential backoff with jitter).
- **Limit concurrency**, not just rate: a semaphore on in-flight requests protects
  the slowest dependency.
- Watch **queue depth and wait time** as alerts; they rise before errors do.

## Example: bounded queue with shedding (asyncio)
```python
import asyncio

QUEUE_LIMIT = 5        # bounded buffer = the backpressure point
WORKERS = 2
WORK_TIME = 0.05       # each job takes 50 ms, so capacity is ~40 jobs/s

stats = {"accepted": 0, "shed": 0, "done": 0}


async def worker(queue: asyncio.Queue):
    while True:
        job = await queue.get()
        await asyncio.sleep(WORK_TIME)        # pretend to do the work
        stats["done"] += 1
        queue.task_done()


def submit(queue: asyncio.Queue, job: int) -> str:
    """Load shedding: if the buffer is full, reject now instead of waiting."""
    try:
        queue.put_nowait(job)
        stats["accepted"] += 1
        return "202 Accepted"
    except asyncio.QueueFull:
        stats["shed"] += 1
        return "503 Service Unavailable (Retry-After: 1)"


async def main():
    queue = asyncio.Queue(maxsize=QUEUE_LIMIT)
    workers = [asyncio.create_task(worker(queue)) for _ in range(WORKERS)]

    # A burst: 100 requests arrive at ~200/s, five times our capacity
    for job in range(100):
        submit(queue, job)
        await asyncio.sleep(0.005)

    await queue.join()                        # finish what we accepted
    for w in workers:
        w.cancel()
    print(stats)


asyncio.run(main())
```
On my run: `{'accepted': 27, 'shed': 73, 'done': 27}` (exact numbers vary with
timing). Every accepted job waited at most about 5 jobs' worth of time. To apply
**backpressure** instead of shedding, the producer would `await queue.put(job)`,
which pauses it until there is room.

## Takeaway
Bound your queues, decide in advance what to drop first, and reject quickly with a
clear retry signal. Serving 30% of requests well beats serving 100% too late.
