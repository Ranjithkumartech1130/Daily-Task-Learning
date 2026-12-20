# The JavaScript Event Loop: Call Stack, Microtasks and Macrotasks

**Date:** 2026-12-20 · **Category:** Web Development

## What it is
JavaScript runs your code on a single thread. The **event loop** is the mechanism that
decides what runs next once the current code finishes: callbacks from timers, network
responses, user clicks and resolved promises all wait in queues until the call stack is
empty.

## Why it matters
It explains everyday puzzles: why `setTimeout(fn, 0)` doesn't run immediately, why code
after `await` runs "later", and why a long loop freezes the whole page. Interviewers love
"what order do these logs print in?" questions, and the answer is always the event loop.

## How it works
1. **Call stack:** synchronous code runs to completion first. Nothing can interrupt it.
2. **Microtask queue:** promise callbacks (`.then`, `.catch`, `.finally`), code after an
   `await`, and `queueMicrotask`. After each task, the engine empties this *entire* queue,
   including microtasks added while it is draining.
3. **Macrotask (task) queue:** `setTimeout`, `setInterval`, I/O callbacks, UI events. The
   loop takes *one* task, runs it, then drains all microtasks again.
4. In the browser, rendering (layout and paint) can happen between tasks, never in the
   middle of your synchronous code.

Practical consequences:
- `setTimeout(fn, 0)` means "after the current task and all pending microtasks", and
  browsers may delay nested timers further.
- Heavy synchronous work (a big loop, `JSON.parse` of a huge string) blocks clicks and
  rendering. Split it into chunks or move it to a Web Worker.
- An endless chain of microtasks can starve timers and rendering just like a busy loop.

## Example
```js
// event-loop.js  (run with: node event-loop.js, or paste into a browser console)
console.log("1: script start");

setTimeout(() => console.log("8: setTimeout (macrotask)"), 0);

Promise.resolve()
  .then(() => console.log("4: promise.then (microtask)"))
  .then(() => console.log("7: chained then (microtask)"));

queueMicrotask(() => console.log("5: queueMicrotask (microtask)"));

(async () => {
  console.log("2: inside async fn, before await");
  await null;
  console.log("6: after await (microtask)");
})();

console.log("3: script end");
```
Output (Node 22):
```
1: script start
2: inside async fn, before await
3: script end
4: promise.then (microtask)
5: queueMicrotask (microtask)
6: after await (microtask)
7: chained then (microtask)
8: setTimeout (macrotask)
```
Why: lines 1–3 are synchronous (an async function runs synchronously until its first
`await`). Then the microtask queue drains in the order items were queued (4, 5, 6). The
chained `.then` (7) was only queued when 4 finished, so it runs after 6. The timer (8) is a
macrotask and waits until every microtask is done.

## Takeaway
Synchronous code first, then *all* microtasks, then *one* macrotask, repeat. Keep tasks
short so the page stays responsive, and remember that `await` always yields to the queue.
