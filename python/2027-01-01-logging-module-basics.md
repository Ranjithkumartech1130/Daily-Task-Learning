# Python logging Basics: Loggers, Levels, Handlers and Formatters

**Date:** 2027-01-01 · **Category:** Python

## What it is
The standard-library `logging` module records what a program is doing, with a
**level** (how serious), a **logger name** (where it came from) and a **format**.
Unlike `print`, you can turn messages on or off by level and send them to the
console, files or log collectors without changing the code that logs.

## Why it matters
- In production you can't attach a debugger; logs are how you find out what happened.
- Levels let you keep detailed `DEBUG` messages in the code but only show `INFO`
  and above normally.
- `logger.exception(...)` records the full traceback, which `print` doesn't.

## Key points
- **Levels** (low to high): `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`.
  A logger set to `INFO` drops `DEBUG` messages. The root default is `WARNING`.
- **One logger per module**: `logger = logging.getLogger(__name__)`. Names form a
  hierarchy (`app.db` is a child of `app`), so you can tune one part of the app.
- **Configure once, at the entry point** (`main` or app start-up), e.g. with
  `logging.basicConfig(...)`. Library code should only create loggers, never
  configure handlers.
- **Handlers** decide where records go (`StreamHandler`, `FileHandler`,
  `RotatingFileHandler`); **formatters** decide how they look.
- **Pass arguments, don't pre-format**: `logger.info("user=%s", uid)` skips the string
  formatting entirely when the level is disabled.
- Use `logger.exception("msg")` inside an `except` block to log at `ERROR` with the
  traceback attached.
- Never log secrets, passwords or full tokens.

## Example
```python
import logging

logger = logging.getLogger("orders")          # one named logger per module

def setup_logging(level=logging.INFO):
    logging.basicConfig(
        level=level,
        format="%(asctime)s %(levelname)-8s %(name)s: %(message)s",
        datefmt="%H:%M:%S",
    )

def charge(order_id, amount):
    logger.debug("charging order=%s amount=%.2f", order_id, amount)
    if amount <= 0:
        logger.warning("skipping order=%s: non-positive amount %.2f", order_id, amount)
        return False
    try:
        1 / 0                                  # pretend the payment API failed
    except ZeroDivisionError:
        logger.exception("payment failed for order=%s", order_id)
        return False

if __name__ == "__main__":
    setup_logging()
    logger.info("service started")
    charge("A1", 0)
    charge("A2", 499.0)
```
Output (the `DEBUG` line is hidden because the level is `INFO`):
```
14:20:51 INFO     orders: service started
14:20:51 WARNING  orders: skipping order=A1: non-positive amount 0.00
14:20:51 ERROR    orders: payment failed for order=A2
Traceback (most recent call last):
  ...
ZeroDivisionError: division by zero
```
Run with `setup_logging(logging.DEBUG)` to see the debug line while troubleshooting.

## Takeaway
Create a named logger in each module, configure handlers and levels once at start-up,
use lazy `%s` arguments, and reach for `logger.exception` in `except` blocks. Then
you can change how much you see without touching the code.
