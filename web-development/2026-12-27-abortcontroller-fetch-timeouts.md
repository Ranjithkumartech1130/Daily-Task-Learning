# Cancelling fetch Requests: AbortController and Timeouts

**Date:** 2026-12-27 · **Category:** Web Development

## What it is
`fetch()` has no `timeout` option. To stop a request early you pass it an **AbortSignal**.
An `AbortController` creates a signal you can trigger yourself with `controller.abort()`,
and there are two helpers: `AbortSignal.timeout(ms)` fires on its own after a delay, and
`AbortSignal.any([...])` combines several signals and fires when the first one does.

## Why it matters
- A request to a slow or hung server can sit there for a long time. Users see a spinner
  that never ends, and the browser keeps a connection busy.
- Search-as-you-type sends a request per keystroke. Without cancelling, an old slow
  response can arrive **after** a newer one and overwrite the right results.
- In React and similar frameworks, cancelling in the effect cleanup stops a request
  from updating a component that has already gone away.

## Key points
- Pass the signal: `fetch(url, { signal })`. When it fires, the fetch promise rejects.
- The error's `name` tells you why: `"AbortError"` for a manual `abort()`, and
  `"TimeoutError"` for `AbortSignal.timeout()`. Treat these as expected, not as crashes.
- A controller is **single use**. Once aborted, its signal stays aborted, so create a
  new controller for each request.
- The signal also covers reading the body: aborting during `await res.json()` stops it.
- One signal can cancel many things at once (several fetches, event listeners added
  with `{ signal }`), which makes cleanup simple.
- Aborting only stops the client waiting. The server may already have processed a
  `POST`, so pair cancellation of writes with idempotency on the server.
- `AbortSignal.timeout()` and `AbortSignal.any()` work in current browsers and in
  Node.js 20+; the example below was run on Node 22.

## Example
A `getJSON` helper with a default timeout that also accepts a caller's signal. It runs
against a small local server so it works offline (`node abort.mjs`):
```javascript
import http from "node:http";

// A tiny local server that answers after `?delay=` milliseconds.
const server = http.createServer((req, res) => {
  const delay = Number(new URL(req.url, "http://x").searchParams.get("delay") ?? 0);
  setTimeout(() => res.end(JSON.stringify({ ok: true, delay })), delay);
});
await new Promise((r) => server.listen(0, r));
const base = `http://localhost:${server.address().port}`;

async function getJSON(url, { timeoutMs = 1000, signal } = {}) {
  // Stop on whichever comes first: our timeout or the caller's signal.
  const signals = [AbortSignal.timeout(timeoutMs)];
  if (signal) signals.push(signal);
  try {
    const res = await fetch(url, { signal: AbortSignal.any(signals) });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } catch (err) {
    if (err.name === "TimeoutError") return { error: `timed out after ${timeoutMs} ms` };
    if (err.name === "AbortError") return { error: "cancelled by caller" };
    throw err;
  }
}

console.log(await getJSON(`${base}/?delay=100`));                      // { ok: true, delay: 100 }
console.log(await getJSON(`${base}/?delay=2000`, { timeoutMs: 300 })); // { error: 'timed out after 300 ms' }

const controller = new AbortController();
setTimeout(() => controller.abort(), 200);                             // e.g. user left the page
console.log(await getJSON(`${base}/?delay=2000`, { signal: controller.signal }));
// { error: 'cancelled by caller' }

server.closeAllConnections();
server.close();
```
For search-as-you-type, keep the last controller in a variable, call `abort()` on it
before starting the next request, and ignore `AbortError` in the catch block.

## Takeaway
Give every network call a timeout with `AbortSignal.timeout()`, cancel work nobody needs
any more with an `AbortController`, and handle `AbortError` / `TimeoutError` as normal
outcomes rather than bugs.
