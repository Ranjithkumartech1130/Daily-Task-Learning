# Web Workers: Moving Heavy Work Off the Main Thread

**Date:** 2026-12-30 · **Category:** Web Development

## What it is
A **Web Worker** runs a JavaScript file on a separate background thread. The page
(main thread) and the worker don't share variables; they talk by sending messages with
`postMessage()` and listening for `message` events.

## Why it matters
- The main thread does everything visible: running your JS, layout, painting and
  handling clicks. A loop that takes 2 seconds there freezes the whole page.
- Long tasks also hurt **Interaction to Next Paint (INP)**, the Core Web Vital for
  responsiveness.
- Parsing a big CSV or JSON file, image processing, search indexing, compression
  and heavy maths can all move into a worker so the UI keeps responding.

## How it works / key points
- Create one with `new Worker("worker.js")`; add `{ type: "module" }` to use
  `import` inside the worker.
- Inside a worker there is **no DOM**: no `document`, no `window`. You still get
  `fetch`, timers, `IndexedDB`, `WebSocket` and `performance`. The global is `self`.
- Messages are copied using the **structured clone** algorithm: plain objects,
  arrays, Maps, Dates, typed arrays and Blobs work; functions and DOM nodes don't.
- For large binary data, **transfer** instead of copy:
  `worker.postMessage(buf, [buf])` moves the `ArrayBuffer` in no time, and the
  sender's copy becomes empty (byte length 0).
- Starting a worker has a cost, so create one and reuse it for many jobs. Call
  `worker.terminate()` when you are done.
- Handle failures with `worker.onerror`; an uncaught error in the worker does not
  appear as an exception on the main thread.
- Workers must be loaded from the **same origin** as the page, and loading a worker
  from a `file://` page often fails (Chrome blocks it), so test with a local web server.

## Example: counting primes without freezing the page
`prime-worker.js`:
```js
// Runs on its own thread: no DOM, no window, but fetch, timers and postMessage work.
self.onmessage = (event) => {
  const { id, limit } = event.data;
  const started = performance.now();
  const count = countPrimes(limit);
  self.postMessage({ id, limit, count, ms: Math.round(performance.now() - started) });
};

function countPrimes(limit) {               // sieve of Eratosthenes
  const isComposite = new Uint8Array(limit + 1);
  let count = 0;
  for (let i = 2; i <= limit; i++) {
    if (isComposite[i]) continue;
    count++;
    for (let j = i * i; j <= limit; j += i) isComposite[j] = 1;
  }
  return count;
}
```
`index.html`:
```html
<button id="run">Count primes</button>
<p id="out">Idle</p>
<script>
  const worker = new Worker("prime-worker.js");
  const out = document.getElementById("out");
  let nextId = 0;

  worker.onmessage = (event) => {
    const { limit, count, ms } = event.data;
    out.textContent = `${count} primes below ${limit.toLocaleString()} (${ms} ms)`;
  };
  worker.onerror = (err) => { out.textContent = `Worker failed: ${err.message}`; };

  document.getElementById("run").addEventListener("click", () => {
    out.textContent = "Working... (the page stays responsive)";
    worker.postMessage({ id: nextId++, limit: 20_000_000 });
  });
</script>
```
Serve the folder (`python3 -m http.server`) and click the button: the text changes to
"Working..." immediately and then to `1270607 primes below 20,000,000 (... ms)`.
Scrolling and other buttons keep working during the calculation. The `id` field lets
you match replies to requests when several jobs are in flight.

## Takeaway
If a task takes more than a few tens of milliseconds and doesn't need the DOM, put it
in a Web Worker. Send small messages (or transfer buffers), reuse the worker, and
handle errors explicitly.
