# Rate Limiting with the Token Bucket Algorithm

**Date:** 2026-12-15 · **Category:** System Design

## What it is
Rate limiting caps how many requests a client can make in a period of time. The
**token bucket** is one of the most common algorithms: a bucket holds up to
`capacity` tokens, refills at a steady `refill_rate` tokens per second, and each
request must take a token. No token, no request (usually an HTTP `429 Too Many Requests`).

## Why it matters
- Protects your API and database from overload, abusive clients and runaway scripts.
- Keeps things fair between users and helps control costs (e.g. paid LLM calls).
- Almost every public API has limits, so you need to both **build** and **respect** them.

## How it works
- **Capacity** = the biggest burst you allow. **Refill rate** = the long-term average.
- Tokens are refilled lazily: on each request, add `elapsed_seconds × refill_rate`,
  capped at capacity. No background timer is needed.
- Common alternatives:
  - **Fixed window**: count per minute; simple but allows double bursts at window edges.
  - **Sliding window log/counter**: smoother, a bit more memory or maths.
  - **Leaky bucket**: processes requests at a constant output rate (a queue).
- In a multi-server setup the counters must be shared, usually in **Redis** with an
  atomic operation (a Lua script or `INCR` + `EXPIRE`), keyed by user ID, API key or IP.
- Tell clients what happened: return `429` and a `Retry-After` header.

## Example: a token bucket in Python
```python
import time


class TokenBucket:
    def __init__(self, capacity, refill_rate):
        self.capacity = capacity          # max burst size
        self.refill_rate = refill_rate    # tokens added per second
        self.tokens = capacity
        self.last = time.monotonic()

    def allow(self, cost=1):
        now = time.monotonic()
        self.tokens = min(self.capacity,
                          self.tokens + (now - self.last) * self.refill_rate)
        self.last = now
        if self.tokens >= cost:
            self.tokens -= cost
            return True
        return False


bucket = TokenBucket(capacity=5, refill_rate=2)   # burst 5, then 2 req/s
print([bucket.allow() for _ in range(8)])
# [True, True, True, True, True, False, False, False]

time.sleep(1)                                     # about 2 tokens refill
print([bucket.allow() for _ in range(3)])
# [True, True, False]
```
In a real service you keep one bucket per client key (e.g. a dict or Redis hash)
and return `429` when `allow()` is `False`.

## Takeaway
Token bucket = "allow short bursts, enforce an average rate". Use `time.monotonic()`
for elapsed time, share state in Redis when you have several servers, and always
send `429` with `Retry-After` so clients can back off politely.
