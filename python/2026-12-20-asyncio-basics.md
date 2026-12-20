# asyncio Basics: async/await, gather, Timeouts and Semaphores

**Date:** 2026-12-20 · **Category:** Python

## What it is
`asyncio` is Python's standard library for writing *concurrent* code on a single thread.
An `async def` function is a **coroutine**. When it hits `await` on something slow (a
network call, a sleep), it pauses and lets the **event loop** run other coroutines in the
meantime.

## Why it matters
Programs that spend most of their time waiting (calling APIs, scraping pages, talking to
databases, calling LLM endpoints) can do many waits at once instead of one after another.
Modern frameworks such as FastAPI and HTTP clients such as `httpx` and `aiohttp` are built
around it.

## Key points
- `asyncio.run(main())` starts the event loop; call it once at the top of your program.
- Calling a coroutine function does nothing until it is awaited or scheduled as a task.
- `await asyncio.gather(a(), b(), c())` runs them concurrently and returns results in the
  same order you passed them.
- `asyncio.wait_for(coro, timeout=...)` cancels slow work. Since Python 3.11 the error is
  the built-in `TimeoutError`.
- `asyncio.Semaphore(n)` limits how many coroutines run a section at once, so you don't
  flood an API with 1,000 requests.
- **Never block the loop:** `time.sleep()`, `requests.get()` or heavy CPU work inside a
  coroutine freezes *every* coroutine. Use async libraries, or `await asyncio.to_thread(fn)`
  for blocking calls.
- asyncio helps with I/O-bound work, not CPU-bound work. For number crunching use
  `multiprocessing` or `concurrent.futures.ProcessPoolExecutor`.

## Example
```python
import asyncio
import time

async def fetch(name: str, delay: float) -> str:
    await asyncio.sleep(delay)          # stands in for a network call
    return f"{name} done after {delay}s"

async def fetch_with_limit(sem: asyncio.Semaphore, name: str, delay: float) -> str:
    async with sem:                     # at most N coroutines inside at once
        return await fetch(name, delay)

async def main() -> None:
    start = time.perf_counter()
    for n in ["a", "b", "c"]:
        await fetch(n, 1)               # one after another
    print(f"sequential: {time.perf_counter() - start:.1f}s")

    start = time.perf_counter()
    results = await asyncio.gather(fetch("a", 1), fetch("b", 1), fetch("c", 1))
    print(f"gather:     {time.perf_counter() - start:.1f}s -> {results}")

    try:
        await asyncio.wait_for(fetch("slow", 5), timeout=0.5)
    except TimeoutError:
        print("slow call timed out")

    sem = asyncio.Semaphore(2)
    start = time.perf_counter()
    await asyncio.gather(*(fetch_with_limit(sem, f"job{i}", 1) for i in range(4)))
    print(f"4 jobs, limit 2: {time.perf_counter() - start:.1f}s")

asyncio.run(main())
```
Output (Python 3.13):
```
sequential: 3.0s
gather:     1.0s -> ['a done after 1s', 'b done after 1s', 'c done after 1s']
slow call timed out
4 jobs, limit 2: 2.0s
```
Three 1-second waits take 3 s in sequence but about 1 s with `gather`. With a semaphore of
2, four jobs run in two waves, about 2 s.

## Takeaway
Use asyncio when your program mostly waits on I/O. `gather` for concurrency, `wait_for`
for timeouts, `Semaphore` for politeness, and never call blocking functions inside a
coroutine.
