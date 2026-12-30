# Retries with Exponential Backoff and Jitter

**Date:** 2026-12-30 · **Category:** System Design

## What it is
When a call to another service fails with a temporary error (timeout, HTTP 429 or 503,
dropped connection), the client tries again. **Exponential backoff** makes the wait
between attempts grow each time (0.2 s, 0.4 s, 0.8 s, ...), and **jitter** adds
randomness to each wait so that many clients don't retry at the same instant.

## Why it matters
- Most network failures are short. A well-behaved retry turns them into a small delay
  instead of an error page.
- Badly designed retries make outages worse: if 10,000 clients fail at 12:00:00 and all
  retry exactly 1 s later, the recovering server gets hit by a synchronised wave
  (a **thundering herd**) and falls over again.
- Retries multiply through layers: 3 retries at each of 3 layers can turn one user
  request into 64 calls to the bottom service.

## How it works / key points
- **Only retry what can succeed later**: timeouts, 429, 502/503/504, connection resets.
  Never retry 400, 401, 403, 404 or validation errors; they will fail every time.
- **Only retry safe operations**: GET/PUT/DELETE are idempotent by design; a POST that
  charges money needs an idempotency key first.
- **Formula** (capped exponential): `ceiling = min(cap, base * 2 ** (attempt - 1))`.
- **Full jitter**: wait `random.uniform(0, ceiling)`. It spreads clients out the most
  and is a good default.
- **Respect `Retry-After`** when a server sends it with 429/503.
- **Limit the total**: a maximum number of attempts *and* an overall deadline, so a
  user request doesn't hang for a minute.
- **Retry at one layer only** (usually the edge closest to the failing call), and pair
  retries with a **circuit breaker** so a dead dependency stops getting traffic.
- Log each retry with the attempt number; a rising retry rate is an early warning.

## Example: a small retry helper with full jitter
```python
import random
import time

class RetryableError(Exception):
    """Timeouts, HTTP 429 / 503, dropped connections."""

def call_with_retries(fn, max_attempts=5, base=0.2, cap=5.0, deadline=10.0,
                      sleep=time.sleep):
    start = time.monotonic()
    for attempt in range(1, max_attempts + 1):
        try:
            return fn()
        except RetryableError as err:
            if attempt == max_attempts:
                raise
            # "full jitter": random wait between 0 and the exponential ceiling
            ceiling = min(cap, base * 2 ** (attempt - 1))
            wait = random.uniform(0, ceiling)
            if time.monotonic() - start + wait > deadline:
                raise
            print(f"attempt {attempt} failed ({err}); retrying in {wait:.2f}s "
                  f"(ceiling {ceiling:.1f}s)")
            sleep(wait)

random.seed(7)
failures = iter([RetryableError("503"), RetryableError("timeout"), None])

def flaky_api():
    err = next(failures)
    if err:
        raise err
    return {"status": "ok"}

print(call_with_retries(flaky_api, sleep=lambda s: None))  # skip real sleeping in the demo
# attempt 1 failed (503); retrying in 0.06s (ceiling 0.2s)
# attempt 2 failed (timeout); retrying in 0.06s (ceiling 0.4s)
# {'status': 'ok'}
```
Any other exception (a `ValueError`, a 400 response mapped to a normal error) passes
straight through without retries. Passing `sleep` as a parameter makes the helper
easy to test without real waiting. In real projects, libraries such as `tenacity`
(Python) or the retry settings built into cloud SDKs implement the same idea.

## Takeaway
Retry only temporary errors on safe operations, grow the wait exponentially with a
cap, add full jitter, and bound everything with max attempts and a deadline. Retries
should soften small failures, not turn them into big ones.
