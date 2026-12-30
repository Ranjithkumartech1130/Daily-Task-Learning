# Type Hints in Python: Optional, TypedDict, Literal, Protocol and mypy

**Date:** 2026-12-30 · **Category:** Python

## What it is
**Type hints** are annotations that say what types a function expects and returns:
`def total(prices: list[float]) -> float`. Python itself **does not enforce them at
runtime**. A separate **type checker** such as `mypy` or `pyright` reads the code and
reports mismatches before you run it.

## Why it matters
- Catches whole classes of bugs early: passing `None` where a value is required,
  typos in dictionary keys, wrong argument order.
- Editors use hints for autocomplete and safe renames.
- They document intent: a reader knows a function returns `User | None` without
  reading its body.
- Libraries like FastAPI and Pydantic use the same hints to validate data at runtime.

## Key points
- **Built-in generics**: write `list[int]`, `dict[str, float]`, `tuple[int, ...]`
  (no need to import `List`/`Dict` on Python 3.9+).
- **Union / optional**: `int | str`, and `str | None` for "may be missing"
  (the `|` syntax needs Python 3.10+; older code uses `Optional[str]`).
- **Accept broad, return specific**: take `Iterable[Item]` as input so callers can pass
  a list, tuple or generator; return a concrete `list[Item]`.
- **`TypedDict`** describes the keys and value types of a dict (e.g. parsed JSON).
- **`Literal["INR", "USD"]`** restricts a value to fixed options.
- **`Protocol`** describes "anything with these methods" (structural typing), so a
  class matches without inheriting from anything.
- Run `mypy your_package/` in CI. Start loose, then tighten with `--strict` once the
  basics pass.

## Example: hints that catch real bugs
```python
from collections.abc import Iterable
from typing import Literal, Protocol, TypedDict

class Item(TypedDict):
    name: str
    price: float
    qty: int

Currency = Literal["INR", "USD"]

def cart_total(items: Iterable[Item], discount: float | None = None) -> float:
    total = sum(i["price"] * i["qty"] for i in items)
    if discount is not None:
        total *= 1 - discount
    return round(total, 2)

def find_item(items: list[Item], name: str) -> Item | None:
    return next((i for i in items if i["name"] == name), None)

class Notifier(Protocol):
    def send(self, to: str, message: str) -> None: ...

class EmailNotifier:                      # no inheritance needed
    def send(self, to: str, message: str) -> None:
        print(f"email to {to}: {message}")

def checkout(items: list[Item], currency: Currency, notifier: Notifier) -> None:
    notifier.send("user@example.com", f"Total: {cart_total(items)} {currency}")

cart: list[Item] = [{"name": "pen", "price": 20.0, "qty": 3},
                    {"name": "notebook", "price": 55.5, "qty": 2}]
checkout(cart, "INR", EmailNotifier())    # email to user@example.com: Total: 171.0 INR

item = find_item(cart, "pen")
print(item["price"])                      # runs fine today, but item may be None
checkout(cart, "EUR", EmailNotifier())    # runs too: hints are not checked at runtime
```
Running the checker:
```bash
$ mypy shop.py
shop.py:35: error: Value of type "Item | None" is not indexable  [index]
shop.py:36: error: Argument 2 to "checkout" has incompatible type "Literal['EUR']"; expected "Literal['INR', 'USD']"  [arg-type]
Found 2 errors in 1 file (checked 1 source file)
```
Python ran both lines without complaint; mypy flagged both. The fix for the first is
to handle the missing case: `if item is not None: print(item["price"])`.

## Takeaway
Type hints are free documentation plus a bug finder, but only when a checker runs.
Annotate function signatures first, use `X | None` honestly, reach for `TypedDict`,
`Literal` and `Protocol` when plain types are too loose, and add mypy to CI.
