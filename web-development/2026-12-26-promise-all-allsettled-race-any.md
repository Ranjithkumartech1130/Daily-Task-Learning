# Promise.all, allSettled, race and any

**Date:** 2026-12-26 · **Category:** Web Development

## What it is
JavaScript has four built-in helpers that take a list of promises and combine them into
one promise. They differ in **when they settle** and **how they treat failures**:

| Helper | Fulfils when | Rejects when | Typical use |
|---|---|---|---|
| `Promise.all` | **all** fulfil (array of values, same order) | the **first** rejection | Load everything a page needs; any failure is fatal |
| `Promise.allSettled` | **all** have settled, success or failure | never | Batch jobs and dashboards where partial results are fine |
| `Promise.race` | the **first** promise to settle fulfils | the first to settle rejects | Timeouts |
| `Promise.any` | the **first** promise to fulfil | **all** reject (`AggregateError`) | Fastest of several mirrors/replicas |

## Why it matters
- Awaiting requests one by one (`await a; await b; await c`) makes total time the *sum*;
  starting them together and combining makes it roughly the *slowest one*.
- Picking the wrong helper is a common bug: `Promise.all` throws away every successful
  result the moment one request fails.

## Key points
- The promises start running when you **create** them, not when you pass them to the
  helper. The helper only decides how to wait.
- `Promise.all` does **not cancel** the other operations after a rejection; they keep
  running. Use `AbortController` if you really need to stop fetches.
- `allSettled` returns objects: `{status: "fulfilled", value}` or
  `{status: "rejected", reason}`. Always check `status`.
- `race` settles with whatever finishes first, **including a failure**. If you want the
  first success, use `any`.
- An empty array: `all`/`allSettled` fulfil immediately, `any` rejects, `race` stays
  pending forever.

## Example
Runnable with Node (`node promises.mjs`; top-level `await` works in `.mjs` files):
```javascript
const task = (name, ms, ok = true) =>
  new Promise((resolve, reject) =>
    setTimeout(() => (ok ? resolve(name) : reject(new Error(`${name} failed`))), ms));

const jobs = () => [task("users", 300), task("orders", 100, false), task("stock", 200)];

try {
  await Promise.all(jobs());
} catch (e) {
  console.log("all:       ", e.message);              // orders failed
}

const settled = await Promise.allSettled(jobs());
console.log("allSettled:", settled.map(r =>
  r.status === "fulfilled" ? r.value : `ERR(${r.reason.message})`));
// [ 'users', 'ERR(orders failed)', 'stock' ]

console.log("race:      ", await Promise.race(jobs()).catch(e => e.message)); // orders failed
console.log("any:       ", await Promise.any(jobs()));                       // stock

// Timeout pattern: race the real work against a timer
const withTimeout = (p, ms) =>
  Promise.race([p, new Promise((_, rej) => setTimeout(() => rej(new Error("timeout")), ms))]);
console.log("timeout:   ", await withTimeout(task("slow-api", 500), 250).catch(e => e.message));
// timeout
```
`orders` fails after 100 ms, so `all` and `race` both reject with it; `any` skips the
failure and returns `stock` (200 ms), the first success.

## Takeaway
All-or-nothing → `all`. Want every outcome → `allSettled`. First to finish → `race`.
First success → `any`. And start independent requests together instead of awaiting them
one after another.
