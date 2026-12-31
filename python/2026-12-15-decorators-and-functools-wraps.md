# Python Decorators and functools.wraps

**Date:** 2026-12-15 · **Category:** Python

## What it is
A decorator is a function that takes another function and returns a new function
that adds behaviour around it. The `@decorator` line above a `def` is just shorthand
for `func = decorator(func)`.

## Why it matters
Decorators let you add cross-cutting logic (timing, logging, retries, caching, auth
checks) once and reuse it everywhere, without copy-pasting the same lines into every
function. You already use them in frameworks: `@app.get(...)` in FastAPI,
`@pytest.fixture`, `@functools.lru_cache`, `@property`.

## Key points
- A basic decorator defines an inner `wrapper(*args, **kwargs)` that calls the
  original function and returns its result.
- **Always use `@functools.wraps(func)`** on the wrapper. Without it, the decorated
  function loses its `__name__`, `__doc__` and signature, which breaks logging,
  debugging and tools that inspect functions.
- A decorator **with arguments** (like `@retry(times=3)`) is a *decorator factory*:
  a function that returns a decorator, so it has three levels of nesting.
- Stacked decorators apply bottom-up: the one closest to `def` wraps first.
- Don't swallow the return value: `return func(*args, **kwargs)`.

## Example: a timer and a retry decorator
```python
import functools
import time


def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.perf_counter() - start:.4f}s")
        return result
    return wrapper


def retry(times=3, delay=0.1, exceptions=(Exception,)):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions as exc:
                    print(f"attempt {attempt} failed: {exc}")
                    if attempt == times:
                        raise
                    time.sleep(delay)
        return wrapper
    return decorator


calls = {"n": 0}

@timer
@retry(times=3, exceptions=(ConnectionError,))
def flaky_fetch(url):
    """Fails twice, then succeeds."""
    calls["n"] += 1
    if calls["n"] < 3:
        raise ConnectionError("network blip")
    return f"200 OK from {url}"

print(flaky_fetch("https://example.com"))
print(flaky_fetch.__name__, "-", flaky_fetch.__doc__)
```
Output: two "attempt N failed" lines, the timing line, `200 OK from https://example.com`,
and `flaky_fetch - Fails twice, then succeeds.` (the name and docstring survive
thanks to `wraps`).

## Takeaway
A decorator is "a function that wraps a function". Use `functools.wraps` every time,
add one more layer of nesting when the decorator needs arguments, and only retry
the specific exceptions you expect.

## Further example: one decorator for sync and async functions
A plain wrapper around an `async def` function only times how long it takes to
*create* the coroutine, not to run it. Check the function type and return a
matching wrapper:
```python
import asyncio
import functools
import inspect
import time


def timed(func):
    """Works on both normal and async functions."""
    if inspect.iscoroutinefunction(func):
        @functools.wraps(func)
        async def async_wrapper(*args, **kwargs):
            start = time.perf_counter()
            try:
                return await func(*args, **kwargs)
            finally:
                print(f"{func.__name__} took {time.perf_counter() - start:.2f}s")
        return async_wrapper

    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            print(f"{func.__name__} took {time.perf_counter() - start:.2f}s")
    return wrapper


@timed
def resize(n):
    time.sleep(0.1)
    return f"resized {n} images"

@timed
async def fetch_all(n):
    await asyncio.sleep(0.2)
    return f"fetched {n} pages"

print(resize(3))
print(asyncio.run(fetch_all(5)))
print(inspect.iscoroutinefunction(fetch_all))
```
Output:
```
resize took 0.10s
resized 3 images
fetch_all took 0.20s
fetched 5 pages
True
```
The `try/finally` means the time is printed even when the function raises, and
because the async wrapper is itself `async def`, frameworks that check
"is this a coroutine function?" (FastAPI, pytest-asyncio) still treat it correctly.
