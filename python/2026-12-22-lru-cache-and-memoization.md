# Memoization with functools.lru_cache and functools.cache

**Date:** 2026-12-22 · **Category:** Python

## What it is
**Memoization** means remembering the result of a function call so the next call with
the same arguments returns instantly. Python's standard library does this with one
decorator: `functools.lru_cache(maxsize=...)`, or `functools.cache` for an unbounded cache
(same as `lru_cache(maxsize=None)`).

## Why it matters
Many slow functions are called with the same inputs again and again: recursive
algorithms, config lookups, expensive parsing, reference data. A cache can turn an
exponential-time recursion into linear time with a single line.

## Key points
- **LRU = Least Recently Used.** When the cache is full, the entry that was used longest
  ago is dropped. `maxsize` sets the limit.
- **Arguments must be hashable.** Lists and dicts as arguments raise `TypeError`; pass
  tuples or frozensets instead.
- `f(1)` and `f(x=1)` are cached as different keys, so call the function consistently.
- **Inspect and reset:** `f.cache_info()` shows hits, misses and size; `f.cache_clear()`
  empties it (useful in tests).
- **Only cache pure functions.** If the result depends on time, a database or a file that
  can change, the cache will return stale data. There is no built-in expiry (TTL).
- On methods, `lru_cache` keeps `self` alive inside the cache, which can leak memory for
  short-lived objects. Prefer caching module-level functions or `functools.cached_property`.
- Unbounded `@cache` can grow forever. Use `lru_cache(maxsize=N)` when inputs vary a lot.

## Example
```python
import time
from functools import lru_cache, cache

def fib_slow(n):
    return n if n < 2 else fib_slow(n - 1) + fib_slow(n - 2)

@cache
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

t = time.perf_counter(); fib_slow(30); print(f"no cache : {time.perf_counter() - t:.3f}s")
t = time.perf_counter(); fib(30);      print(f"cached   : {time.perf_counter() - t:.6f}s")
print(fib.cache_info())

@lru_cache(maxsize=2)       # keeps only the 2 most recently used results
def lookup_rate(currency: str) -> float:
    print(f"  fetching {currency}...")
    return {"USD": 1.0, "INR": 0.012, "EUR": 1.08}[currency]

for c in ["USD", "INR", "USD", "EUR", "INR"]:
    lookup_rate(c)
print(lookup_rate.cache_info())
```
Output (timings vary by machine):
```
no cache : 0.069s
cached   : 0.000024s
CacheInfo(hits=28, misses=31, maxsize=None, currsize=31)
  fetching USD...
  fetching INR...
  fetching EUR...
  fetching INR...
CacheInfo(hits=1, misses=4, maxsize=2, currsize=2)
```
The second `USD` is a hit. Fetching `EUR` evicts `INR` (least recently used), so the
last `INR` call has to fetch again.

## Takeaway
Put `@cache` or `@lru_cache(maxsize=N)` on pure, repeatedly called functions with hashable
arguments, check `cache_info()` to confirm it helps, and never cache data that can change.
