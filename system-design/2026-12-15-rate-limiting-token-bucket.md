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

## Further example: per-client buckets with a Retry-After value
A real limiter keeps one bucket per API key and tells blocked clients how long to
wait. Passing the clock in as `now` makes the logic easy to test:
```python
import math


class TokenBucket:
    def __init__(self, capacity, refill_rate, now):
        self.capacity, self.refill_rate = capacity, refill_rate
        self.tokens, self.last = capacity, now

    def take(self, now, cost=1):
        """Return (allowed, retry_after_seconds)."""
        self.tokens = min(self.capacity, self.tokens + (now - self.last) * self.refill_rate)
        self.last = now
        if self.tokens >= cost:
            self.tokens -= cost
            return True, 0
        wait = (cost - self.tokens) / self.refill_rate
        return False, math.ceil(round(wait, 6))   # whole seconds; round() avoids float noise


class RateLimiter:
    """One bucket per API key, created on first use."""
    def __init__(self, capacity, refill_rate):
        self.capacity, self.refill_rate = capacity, refill_rate
        self.buckets = {}

    def check(self, key, now):
        if key not in self.buckets:
            self.buckets[key] = TokenBucket(self.capacity, self.refill_rate, now)
        allowed, retry = self.buckets[key].take(now)
        return (200, {}) if allowed else (429, {"Retry-After": str(retry)})


limiter = RateLimiter(capacity=3, refill_rate=0.5)   # burst 3, then 1 request every 2 s
requests = [(0.0, "alice"), (0.1, "alice"), (0.2, "alice"), (0.3, "alice"),
            (0.3, "bob"), (1.0, "alice"), (2.4, "alice")]
for t, key in requests:
    status, headers = limiter.check(key, now=t)
    print(f"t={t:>3}s {key:5} -> {status} {headers}")
```
Output:
```
t=0.0s alice -> 200 {}
t=0.1s alice -> 200 {}
t=0.2s alice -> 200 {}
t=0.3s alice -> 429 {'Retry-After': '2'}
t=0.3s bob   -> 200 {}
t=1.0s alice -> 429 {'Retry-After': '1'}
t=2.4s alice -> 200 {}
```
Alice's burst of three is allowed, the fourth gets `429` with an honest wait time,
and Bob is unaffected because he has his own bucket. In production, evict idle
buckets (or store them in Redis with a TTL) so the dict doesn't grow forever.
