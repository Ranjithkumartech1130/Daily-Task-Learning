# Python Dataclasses: Less Boilerplate for Data-Holding Classes

**Date:** 2026-12-19 · **Category:** Python

## What it is
`@dataclass` (from the standard-library `dataclasses` module) is a decorator that
looks at the type-annotated fields of a class and writes the boring methods for
you: `__init__`, a readable `__repr__`, and `__eq__`. With extra options it can
also generate ordering methods and `__hash__`, or make instances read-only.

## Why it matters
Classes that mostly hold data (a config, an API response, a row, a point) end up
with the same hand-written `__init__` and `__repr__` again and again. That code is
easy to get wrong when a field is added. Dataclasses keep the field list in one
place, give you useful printing and comparison for free, and still let you add
normal methods.

## Key points
- Fields are declared with type annotations: `name: str`. The annotation is not
  enforced at runtime; it is documentation (and food for type checkers).
- Fields with defaults must come after fields without defaults.
- **Never use a mutable default directly** (`tags: list = []` raises an error).
  Use `field(default_factory=list)` so each instance gets its own list.
- `__post_init__` runs after the generated `__init__`; use it for validation or
  derived values.
- `frozen=True` makes instances read-only (assignment raises
  `FrozenInstanceError`) and, together with the default `eq=True`, makes them
  hashable, so they can be dict keys or set members.
- `order=True` adds `<`, `<=`, `>`, `>=`, comparing fields as a tuple in order.
- `dataclasses.asdict()` converts to a dict (handy before `json.dumps`), and
  `dataclasses.replace()` makes a modified copy, which is how you "change" a frozen one.
- `slots=True` (Python 3.10+) uses `__slots__` for smaller, slightly faster objects.

## Example
```python
from dataclasses import dataclass, field, asdict, replace, FrozenInstanceError


@dataclass
class Order:
    order_id: int
    customer: str
    amount: float = 0.0
    tags: list[str] = field(default_factory=list)   # safe mutable default

    def __post_init__(self):
        if self.amount < 0:
            raise ValueError("amount must be >= 0")


@dataclass(frozen=True, order=True)
class Version:
    major: int
    minor: int
    patch: int = 0


o1 = Order(1, "asha", 499.0)
o2 = Order(1, "asha", 499.0)
o1.tags.append("priority")
print(o1)                 # Order(order_id=1, customer='asha', amount=499.0, tags=['priority'])
print(o2.tags)            # [] -> each instance has its own list
print(o1 == Order(1, "asha", 499.0, ["priority"]))   # True: field-by-field equality
print(asdict(o1))

try:
    Order(2, "ravi", -10)
except ValueError as e:
    print("rejected:", e)

v = Version(1, 4, 2)
print(sorted([Version(2, 0), v, Version(1, 10)]))    # ordered like tuples
print({v: "current"}[Version(1, 4, 2)])              # hashable -> usable as dict key
try:
    v.major = 3
except FrozenInstanceError:
    print("frozen; use replace():", replace(v, major=3))
```
Output ends with `[Version(major=1, minor=4, patch=2), Version(major=1, minor=10, patch=0), Version(major=2, minor=0, patch=0)]`,
`current`, and `frozen; use replace(): Version(major=3, minor=4, patch=2)`.

## Takeaway
Reach for `@dataclass` whenever a class is mainly a bundle of named fields. Use
`default_factory` for lists and dicts, `__post_init__` for validation, and
`frozen=True` for values that should never change. If you need real runtime type
validation (for example parsing JSON from an API), that is where a library like
Pydantic fits instead.
