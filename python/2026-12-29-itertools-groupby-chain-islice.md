# itertools Essentials: groupby, chain, islice, accumulate and pairwise

**Date:** 2026-12-29 · **Category:** Python

## What it is
`itertools` is a standard-library module of small building blocks for working with
iterables. Each function takes iterables and returns a new **lazy iterator**, so it
produces items one at a time instead of building a full list in memory. The ones I
reach for most:
- `groupby(iterable, key)`: groups runs of consecutive items that share a key.
- `chain(a, b, ...)`: walks several iterables as if they were one.
- `islice(iterable, stop)` / `islice(iterable, start, stop, step)`: slicing for any
  iterator, including generators that never end.
- `accumulate(iterable)`: running totals (or running max, product, etc.).
- `pairwise(iterable)`: overlapping pairs `(a, b), (b, c), ...` (Python 3.10+).

## Why it matters
- Replaces hand-written loops with index juggling, which are easy to get off by one.
- Works on huge files and streams because nothing is materialised until you ask.
- You can't slice a generator with `gen[:3]`; `islice` is the way to do it.

## Key points
- **`groupby` only groups adjacent items.** If the data isn't sorted by the same key,
  you get the same key several times. Sort first with the same `key` function.
- Each group from `groupby` is itself an iterator that is consumed when you move to the
  next group. Use it (or convert it with `list()`) inside the loop.
- Iterators are **single-use**. After you loop over `chain(...)` once, it is empty.
- `accumulate` takes an optional function: `accumulate(xs, max)` gives a running max.
- `operator.itemgetter(1)` is a neat, fast `key` for tuples and lists.

## Example
```python
from itertools import groupby, chain, islice, accumulate, pairwise
from operator import itemgetter

orders = [
    ("2026-12-01", "books", 12),
    ("2026-12-01", "games", 30),
    ("2026-12-02", "books", 8),
    ("2026-12-02", "books", 5),
    ("2026-12-03", "games", 20),
]

# groupby only groups ADJACENT items, so sort by the key first.
by_cat = sorted(orders, key=itemgetter(1))
for cat, rows in groupby(by_cat, key=itemgetter(1)):
    print(cat, sum(r[2] for r in rows))

# chain: treat several iterables as one stream.
print(list(chain([1, 2], (3,), range(4, 6))))

# islice: take the first 3 items of an endless generator safely.
def ids():
    n = 100
    while True:
        yield n
        n += 1
print(list(islice(ids(), 3)))

# accumulate: running total of daily revenue.
daily = [42, 13, 20]
print(list(accumulate(daily)))

# pairwise: day-over-day change.
print([b - a for a, b in pairwise(daily)])
```
Output:
```
books 25
games 50
[1, 2, 3, 4, 5]
[100, 101, 102]
[42, 55, 75]
[-29, 7]
```
Without the `sorted(...)` call, `groupby` would print `books`, `games`, `books`,
`games` as four separate groups.

## Takeaway
`itertools` gives lazy, tested building blocks for grouping, joining, slicing and
running totals. Remember the two traps: sort before `groupby`, and an iterator can only
be consumed once.
