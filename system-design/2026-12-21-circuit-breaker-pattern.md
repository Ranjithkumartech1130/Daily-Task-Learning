# The Circuit Breaker Pattern

**Date:** 2026-12-21 · **Category:** System Design

## What it is
A **circuit breaker** sits in front of calls to a remote dependency (an API, database,
payment provider). When that dependency keeps failing, the breaker "trips" and makes
further calls fail immediately for a while, instead of waiting on timeouts. After a
cool-down it lets a test request through to see whether the dependency has recovered.

## Why it matters
Without it, one slow service can take down everything that calls it: threads and
connections pile up waiting for timeouts, retries multiply the load on a service that is
already struggling, and users wait 30 seconds for an error. Failing fast keeps the caller
healthy and gives the dependency room to recover. This is called preventing a
**cascading failure**.

## How it works
Three states:
- **CLOSED** (normal): requests pass through; failures are counted.
- **OPEN**: after N failures (or a failure rate above X% in a window), every call is
  rejected instantly for a reset timeout. Return a fallback if you have one.
- **HALF_OPEN**: after the timeout, allow a trial request. Success → CLOSED. Failure →
  back to OPEN for another timeout.

Key points:
- Combine with **timeouts** (a breaker can't trip on a call that hangs forever) and
  **retries with exponential backoff and jitter** — retries for brief glitches, the breaker
  for sustained outages.
- Plan the **fallback**: cached data, a default value, a queued request, or a clear error.
- Use one breaker per dependency (or per endpoint), not one global breaker.
- Export the breaker state as a metric and alert when it opens.
- Libraries exist (e.g. Resilience4j for Java, Polly for .NET, `pybreaker` for Python), and
  service meshes like Istio/Envoy offer similar outlier detection at the network layer.

## Example
A minimal breaker in Python:
```python
import time

class CircuitOpenError(Exception):
    pass

class CircuitBreaker:
    def __init__(self, failure_threshold=3, reset_timeout=5.0):
        self.failure_threshold = failure_threshold
        self.reset_timeout = reset_timeout
        self.failures = 0
        self.state = "CLOSED"
        self.opened_at = 0.0

    def call(self, func, *args, **kwargs):
        if self.state == "OPEN":
            if time.monotonic() - self.opened_at < self.reset_timeout:
                raise CircuitOpenError("circuit open: failing fast")
            self.state = "HALF_OPEN"          # let one trial request through
        try:
            result = func(*args, **kwargs)
        except Exception:
            self._on_failure()
            raise
        self._on_success()
        return result

    def _on_failure(self):
        self.failures += 1
        if self.state == "HALF_OPEN" or self.failures >= self.failure_threshold:
            self.state = "OPEN"
            self.opened_at = time.monotonic()

    def _on_success(self):
        self.failures = 0
        self.state = "CLOSED"

service_up = False
def get_price(item):
    if not service_up:
        raise ConnectionError("pricing service down")
    return 499

breaker = CircuitBreaker(failure_threshold=3, reset_timeout=0.2)
for i in range(5):
    try:
        breaker.call(get_price, "book")
    except CircuitOpenError as e:
        print(f"call {i}: {e}")
    except ConnectionError as e:
        print(f"call {i}: real failure ({e}), state={breaker.state}")

time.sleep(0.25)          # wait for the reset timeout
service_up = True         # downstream has recovered
print("after timeout:", breaker.call(get_price, "book"), "state =", breaker.state)
```
Output:
```
call 0: real failure (pricing service down), state=CLOSED
call 1: real failure (pricing service down), state=CLOSED
call 2: real failure (pricing service down), state=OPEN
call 3: circuit open: failing fast
call 4: circuit open: failing fast
after timeout: 499 state = CLOSED
```
(This demo is single-threaded; a production breaker needs a lock and usually a
failure-rate window rather than a simple counter.)

## Takeaway
Timeouts stop one call from hanging; circuit breakers stop a whole system from hanging on a
broken dependency. Fail fast, serve a fallback, and probe for recovery.
