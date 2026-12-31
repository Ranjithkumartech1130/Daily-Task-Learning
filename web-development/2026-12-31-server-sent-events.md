# Server-Sent Events (SSE): Live Updates over Plain HTTP

**Date:** 2026-12-31 · **Category:** Web Development

## What it is
**Server-Sent Events** let a server push a stream of messages to the browser over
one long-lived HTTP response with `Content-Type: text/event-stream`. In the
browser, the built-in `EventSource` API reads the stream and fires an event for
each message. Data flows **one way**: server → client.

## Why it matters
Many "live" features only need one-way updates: notifications, progress bars for
long jobs, live scores or prices, dashboards, and streaming LLM tokens to a chat UI.
SSE does this with ordinary HTTP, works through most proxies, and reconnects
automatically, with much less code than WebSockets.

## How it works / key points
- Each message is lines of `field: value`, ended by a **blank line**:
  - `data:` the payload (several `data:` lines are joined with newlines)
  - `event:` a custom event name (default is `message`)
  - `id:` an ID; after a reconnect the browser sends it back in `Last-Event-ID`
  - `retry:` reconnect delay in milliseconds
  - lines starting with `:` are comments, handy as keep-alive pings
- `EventSource` reconnects on its own when the connection drops. Use the IDs so
  the server can resume instead of losing messages.
- **SSE vs WebSockets**: choose SSE for server → client updates; choose WebSockets
  when the client also sends frequent messages (chat typing, games).
- Over HTTP/1.1 browsers limit open connections per domain (around six), and each
  SSE tab uses one. HTTP/2 multiplexes streams and removes most of that problem.
- `EventSource` can't set custom headers (like `Authorization`); use cookies, or
  `fetch()` with a stream reader if you need headers or POST (common for LLM APIs).
- Turn off proxy buffering for the stream (e.g. `proxy_buffering off;` in Nginx),
  or messages arrive in bursts.

## Example: a Node.js server and a browser client
```javascript
// server.js - run with: node server.js, then open http://localhost:3000
const http = require("http");

const page = `<!doctype html>
<ul id="log"></ul>
<script>
  const source = new EventSource("/events");
  source.addEventListener("price", (e) => {
    const { symbol, price } = JSON.parse(e.data);
    const li = document.createElement("li");
    li.textContent = symbol + ": " + price + " (id " + e.lastEventId + ")";
    document.getElementById("log").prepend(li);
  });
  source.onerror = () => console.log("connection lost, browser will retry");
</script>`;

http.createServer((req, res) => {
  if (req.url === "/events") {
    res.writeHead(200, {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache",
      Connection: "keep-alive",
    });
    // resume after a reconnect: the browser sends the last id it saw
    let id = Number(req.headers["last-event-id"] || 0);
    res.write("retry: 3000\n\n");             // reconnect delay in ms
    const timer = setInterval(() => {
      id += 1;
      const data = JSON.stringify({ symbol: "ACME", price: (100 + Math.random() * 5).toFixed(2) });
      res.write(`id: ${id}\nevent: price\ndata: ${data}\n\n`);
    }, 1000);
    const ping = setInterval(() => res.write(": keep-alive\n\n"), 15000);
    req.on("close", () => { clearInterval(timer); clearInterval(ping); });
    return;
  }
  res.writeHead(200, { "Content-Type": "text/html" });
  res.end(page);
}).listen(3000, () => console.log("http://localhost:3000"));
```
Watch the raw stream from a terminal (`-N` turns off curl's buffering):
```bash
curl -N -H "Last-Event-ID: 41" http://localhost:3000/events
# retry: 3000
#
# id: 42
# event: price
# data: {"symbol":"ACME","price":"101.36"}
```
Always clear timers on `close`, otherwise every disconnected client leaks an
interval on the server.

## Takeaway
For one-way live updates, SSE is the simplest option: a `text/event-stream`
response on the server and `EventSource` in the browser, with automatic reconnects.
Send IDs so clients can resume, ping to keep the connection open, and disable proxy
buffering.
