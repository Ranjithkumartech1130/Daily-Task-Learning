# Python Generators and Lazy Iteration

**Date:** 2026-12-13 · **Category:** Python

## What it is
A **generator** is a function that uses `yield` instead of `return`. Calling it
does not run the body; it gives back an iterator that produces one value at a
time, pausing after each `yield` and resuming where it left off on the next
`next()` call.

A **generator expression** is the same idea in one line: `(x * x for x in nums)`
(round brackets instead of the square brackets of a list comprehension).

## Why it matters
- **Memory**: values are produced on demand, so you can process a 10 GB log file
  or an endless stream without loading it all into RAM.
- **Pipelines**: small generators can be chained like Unix pipes
  (`read -> filter -> transform -> aggregate`), each stage doing one job.
- **Early exit**: if you stop after the first match, the remaining work is never done.

## Key points
- A generator can be consumed **only once**. Iterate again and you get nothing.
- `yield from other_iterable` hands control to another iterator (handy for flattening).
- When the function body finishes, Python raises `StopIteration`; `for` loops handle this for you.
- Use a list when you need indexing, `len()`, or multiple passes. Use a generator for one pass over a lot of data.
- `itertools` (`islice`, `chain`, `groupby`, `takewhile`) works on any iterator and pairs naturally with generators.

## Example: a lazy log-processing pipeline
```python
import itertools

def read_lines(lines):
    for line in lines:
        yield line.rstrip("\n")

def only_errors(lines):
    for line in lines:
        if " ERROR " in line:
            yield line

def parse(lines):
    for line in lines:
        date, time, level, msg = line.split(" ", 3)
        yield {"ts": f"{date} {time}", "msg": msg}

log = [
    "2026-12-13 10:00:01 INFO server started\n",
    "2026-12-13 10:00:05 ERROR db timeout\n",
    "2026-12-13 10:00:09 INFO request ok\n",
    "2026-12-13 10:01:12 ERROR disk full\n",
]

pipeline = parse(only_errors(read_lines(log)))   # nothing has run yet
for event in itertools.islice(pipeline, 2):
    print(event)
# {'ts': '2026-12-13 10:00:05', 'msg': 'db timeout'}
# {'ts': '2026-12-13 10:01:12', 'msg': 'disk full'}

# Memory comparison
import sys
print(sys.getsizeof([n * n for n in range(1_000_000)]) > 1_000_000)  # True: list holds every item
print(sys.getsizeof((n * n for n in range(1_000_000))) < 1_000)       # True: generator holds only its state
```
With a real file, replace `log` with `open("app.log")`: the file object is itself
a lazy iterator, so the whole pipeline reads one line at a time.

## Takeaway
Reach for a generator whenever you loop over a large or unbounded source once.
Chain small generators into a pipeline and only the item currently being handled
lives in memory.

## Common mistakes
- **Iterating a generator twice.** The second pass is silently empty:
  ```python
  squares = (n * n for n in range(5))
  print(sum(squares))   # 30
  print(sum(squares))   # 0  <- already used up
  ```
  Recreate the generator, or build a `list` if you really need several passes.
- **Using `in` on a generator and then reusing it.** `5 in nums` consumes items up to and including the match, so a following `list(nums)` only returns what was left (`[6, 7, 8, 9]` for `range(10)`).
- **Calling `len()` or indexing.** `len(gen)` and `gen[0]` raise `TypeError`. Use `sum(1 for _ in gen)` to count (which consumes it) or `next(gen)` for the first item.
- **Returning a generator from inside a closed `with` block.** If a function opens a file, builds a generator expression over it and returns it, the file is closed before anyone iterates, giving `ValueError: I/O operation on closed file`. Put the `with` *inside* a generator function that `yield`s, so the file stays open while values are consumed.
- **Forgetting the generator never ran.** Calling `process(items)` on a generator function does nothing until something iterates it. If the work has side effects (writing to a database), the writes never happen unless you loop over the result.
