# Context Managers and the `with` Statement

**Date:** 2026-12-17 · **Category:** Python

## What it is
A context manager is an object that sets something up when a block starts and
cleans it up when the block ends. The `with` statement drives it: it calls
`__enter__()` on the way in and `__exit__()` on the way out, even if the block
raised an exception.

## Why it matters
Resources leak when cleanup is forgotten: open files, database connections, locks,
temp directories, changed settings. `with` turns "remember to clean up" into
"cleanup always happens". You already use it with `open()`, `threading.Lock()`,
`sqlite3` connections and `tempfile.TemporaryDirectory()`.

## Key points
- `__enter__` returns the value bound by `as` (for `open()` that's the file object).
- `__exit__(exc_type, exc, tb)` gets the exception details if the block failed.
  Returning `True` swallows the exception; return `False`/`None` to let it propagate.
- `@contextlib.contextmanager` lets you write one as a generator: code before
  `yield` is setup, code after is teardown. **Wrap the `yield` in `try/finally`**,
  otherwise teardown is skipped when the block raises.
- `contextlib.suppress(SomeError)` ignores a specific, expected exception.
- One `with` can manage several things: `with open(a) as f, open(b) as g:`.
  For a variable number of resources, use `contextlib.ExitStack`.

## Example: class-based and generator-based
```python
import os
import time
from contextlib import contextmanager, suppress


class Timer:
    """Class-based context manager: measures the time spent inside the block."""

    def __enter__(self):
        self.start = time.perf_counter()
        return self                      # this is what `as t` receives

    def __exit__(self, exc_type, exc, tb):
        self.elapsed = time.perf_counter() - self.start
        print(f"block took {self.elapsed:.4f}s")
        return False                     # False = don't swallow exceptions


@contextmanager
def temporary_env(name, value):
    """Generator-based context manager: set an env var, restore it afterwards."""
    old = os.environ.get(name)
    os.environ[name] = value
    try:
        yield                            # the body of the `with` runs here
    finally:                             # runs even if the body raised
        if old is None:
            del os.environ[name]
        else:
            os.environ[name] = old


with Timer() as t:
    total = sum(range(1_000_000))

with temporary_env("APP_MODE", "test"):
    print("inside:", os.environ["APP_MODE"])
print("after:", os.environ.get("APP_MODE"))

try:
    with temporary_env("APP_MODE", "test"):
        raise ValueError("boom")
except ValueError:
    print("error raised, env restored:", os.environ.get("APP_MODE"))

with suppress(FileNotFoundError):
    os.remove("does-not-exist.tmp")
print("done")
```
Output: the timing line, `inside: test`, `after: None`,
`error raised, env restored: None`, `done`.

## Takeaway
Whenever something must be undone (close, release, restore, delete), wrap it in a
context manager. Use `@contextmanager` with `try/finally` for quick ones, and a class
with `__enter__`/`__exit__` when you need state or reuse.
