# The collections Module: Counter, defaultdict and deque

**Date:** 2026-12-24 · **Category:** Python

## What it is
`collections` is a standard-library module with specialised containers that replace a lot
of hand-written dictionary and list code:
- **`Counter`**: a dict that counts hashable items;
- **`defaultdict`**: a dict that creates a default value for a missing key;
- **`deque`** ("deck"): a double-ended queue with fast operations at both ends.

## Why it matters
These patterns (counting, grouping, queues, sliding windows) show up constantly in log
analysis, data cleaning, interviews and BFS-style algorithms. The built-in versions are
shorter, harder to get wrong and usually faster than manual loops with `if key in d`.

## Key points
- `Counter(iterable)` counts items; `.most_common(n)` returns the top `n`; a missing key
  returns `0` instead of raising `KeyError`. Counters support `+`, `-` and `.update()`.
- `defaultdict(list)` / `defaultdict(int)` / `defaultdict(set)`: the argument is a
  *factory function* called for each new key. Reading a missing key with `d[k]` **creates**
  it, so use `k in d` or `d.get(k)` when you only want to check.
- `deque.append/appendleft/pop/popleft` are O(1). `list.pop(0)` and
  `list.insert(0, x)` are O(n) because every element shifts.
- `deque(maxlen=N)` keeps only the last N items, dropping the oldest automatically:
  perfect for "last N readings" or a recent-history buffer.
- Indexing into the middle of a deque is O(n); use a list if you need random access.

## Example
```python
from collections import Counter, defaultdict, deque

# Counter: count things in one line
log_levels = ["INFO", "WARN", "INFO", "ERROR", "INFO", "WARN"]
counts = Counter(log_levels)
print(counts)
print(counts.most_common(1))
print(counts["DEBUG"])          # missing key -> 0, no KeyError

# defaultdict: group without "if key not in dict" checks
orders = [("asha", "book"), ("ravi", "pen"), ("asha", "lamp")]
by_user = defaultdict(list)
for user, item in orders:
    by_user[user].append(item)
print(dict(by_user))

# deque: a fixed-size sliding window with maxlen
recent = deque(maxlen=3)
for reading in [10, 12, 15, 11, 9]:
    recent.append(reading)
    print(list(recent), "avg =", round(sum(recent) / len(recent), 1))

queue = deque(["task1", "task2"])
queue.appendleft("urgent")
print(queue.popleft(), queue)
```
Output:
```
Counter({'INFO': 3, 'WARN': 2, 'ERROR': 1})
[('INFO', 3)]
0
{'asha': ['book', 'lamp'], 'ravi': ['pen']}
[10] avg = 10.0
[10, 12] avg = 11.0
[10, 12, 15] avg = 12.3
[12, 15, 11] avg = 12.7
[15, 11, 9] avg = 11.7
urgent deque(['task1', 'task2'])
```

## Takeaway
Reach for `Counter` to count, `defaultdict` to group, and `deque` for queues and sliding
windows. They make common code shorter and avoid the O(n) cost of popping from a list's front.
