# Exceptions in Python: try/except/else/finally and Custom Errors

**Date:** 2026-12-27 · **Category:** Python

## What it is
An exception is how Python reports that something went wrong. You handle it with a
`try` statement that has up to four parts:
- `try`: the code that might fail.
- `except SomeError`: runs only if that error (or a subclass) was raised.
- `else`: runs only if the `try` block raised **nothing**.
- `finally`: runs **always**, whether there was an error, a `return` or neither.

You can also define your own exception classes so callers can catch problems that are
specific to your code.

## Why it matters
- Catching too much (`except:` or `except Exception:` around everything) hides real bugs
  such as typos and `KeyError`s you never expected.
- Good exception types let callers react differently to different failures, such as
  retry on a timeout and stop on bad input.
- `finally` (or a `with` block) is how you guarantee clean-up such as closing files or
  releasing locks.

## Key points
- Catch the **most specific** exception you can, and list specific `except` clauses
  before general ones: the first match wins.
- Keep the `try` block small. Put the follow-up code in `else` so you don't accidentally
  catch errors from it.
- Make a **base class** for your library (`class ConfigError(Exception)`) and subclass it
  for specific cases. Callers can catch one or all of them.
- Inherit from `Exception`, not `BaseException`; the latter also covers
  `KeyboardInterrupt` and `SystemExit`, which you normally want to let through.
- `raise NewError(...) from err` keeps the original error as `__cause__`, so the
  traceback shows both: what failed underneath and what it meant for your code.
- A bare `raise` inside `except` re-raises the current error unchanged, which is useful
  after logging.

## Example
```python
import json

class ConfigError(Exception):
    """Base class for everything that can go wrong loading config."""

class MissingKeyError(ConfigError):
    def __init__(self, key):
        super().__init__(f"missing required key: {key!r}")
        self.key = key

def load_config(text, required=("host", "port")):
    try:
        data = json.loads(text)
    except json.JSONDecodeError as e:
        # Keep the original error attached as __cause__.
        raise ConfigError(f"invalid JSON at line {e.lineno}") from e
    else:
        # Runs only if json.loads succeeded; keeps the try block small.
        for key in required:
            if key not in data:
                raise MissingKeyError(key)
        return data
    finally:
        print("  (finally: always runs)")

for raw in ['{"host": "db", "port": 5432}', '{"host": "db"}', '{host: db}']:
    print("input:", raw)
    try:
        cfg = load_config(raw)
        print("  ok:", cfg)
    except MissingKeyError as e:          # specific first
        print("  missing:", e.key)
    except ConfigError as e:              # then the general base class
        print("  config error:", e, "| caused by:", type(e.__cause__).__name__)
```
Output:
```
input: {"host": "db", "port": 5432}
  (finally: always runs)
  ok: {'host': 'db', 'port': 5432}
input: {"host": "db"}
  (finally: always runs)
  missing: port
input: {host: db}
  (finally: always runs)
  config error: invalid JSON at line 1 | caused by: JSONDecodeError
```
Note that `finally` runs even when the function returns or raises.

## Takeaway
Catch specific errors, keep `try` blocks short, use `else` for the success path and
`finally` for clean-up, and give your own code a small exception hierarchy chained
with `raise ... from err`.
