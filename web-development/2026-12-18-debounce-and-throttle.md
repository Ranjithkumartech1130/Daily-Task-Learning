# Debounce and Throttle in JavaScript

**Date:** 2026-12-18 · **Category:** Web Development

## What it is
Two ways to limit how often a function runs when an event fires very quickly
(typing, scrolling, resizing, mouse moves):
- **Debounce:** wait until the events *stop* for `wait` ms, then run once with the last value.
- **Throttle:** run *at most once* every `wait` ms while the events keep coming.

## Why it matters
`input` and `scroll` events can fire dozens of times per second. Calling a search API or
doing heavy layout work on every one wastes requests, costs money, and makes the page janky.
Limiting the calls keeps the UI responsive and the backend calm.

## Key points
- **Use debounce** when only the final value matters: search-as-you-type, form validation,
  auto-saving a draft, recalculating after a window resize.
- **Use throttle** when you want regular updates during the activity: infinite-scroll checks,
  tracking scroll position, sending drag/mouse positions, rate-limiting button spam.
- Typical waits: ~250–400 ms for search boxes, ~100–200 ms for scroll handlers. Tune by feel.
- Keep the *same* debounced function between calls. Creating a new one on every event
  (e.g. inside a React render without `useMemo`/`useRef`) resets the timer and does nothing.
- For pure visual updates, `requestAnimationFrame` is often a better throttle (once per frame).
- For "is this element visible?" checks, `IntersectionObserver` removes the need to throttle
  scroll events at all.
- Lodash ships tested `debounce` and `throttle` with extra options (leading/trailing, maxWait).

## Example: small implementations + a simulation (Node or browser)
```js
// Debounce: run fn only after calls stop for `wait` ms
function debounce(fn, wait) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), wait);
  };
}

// Throttle: at most once every `wait` ms (runs the first call right away,
// plus one trailing call with the latest arguments)
function throttle(fn, wait) {
  let last = 0, timer = null, pendingArgs = null;
  return function (...args) {
    const remaining = wait - (Date.now() - last);
    if (remaining <= 0) {
      clearTimeout(timer);           // a direct call replaces any pending one
      timer = null;
      last = Date.now();
      fn.apply(this, args);
    } else {
      pendingArgs = args;
      if (!timer) {
        timer = setTimeout(() => {
          last = Date.now();
          timer = null;
          fn.apply(this, pendingArgs);
        }, remaining);
      }
    }
  };
}

// Simulate 10 events, one every 50 ms
const start = Date.now();
const log = (label) => (i) =>
  console.log(`${label} ran with event ${i} at ~${Math.round((Date.now() - start) / 50) * 50} ms`);
const onSearch = debounce(log("debounce"), 200);
const onScroll = throttle(log("throttle"), 200);
for (let i = 1; i <= 10; i++) setTimeout(() => { onSearch(i); onScroll(i); }, i * 50);
```
Typical output (Node 22):
```
throttle ran with event 1 at ~50 ms
throttle ran with event 5 at ~250 ms
throttle ran with event 9 at ~450 ms
throttle ran with event 10 at ~650 ms
debounce ran with event 10 at ~700 ms
```
10 events → throttle ran 4 times spread across the burst; debounce ran once, 200 ms after the last event.

In a page: `input.addEventListener("input", debounce(e => search(e.target.value), 300));`

## Takeaway
Debounce = "wait until they're done", throttle = "at most every N ms". Pick debounce for
final values like search boxes, throttle for continuous feedback like scrolling, and make
sure the wrapped function is created once, not on every event.
