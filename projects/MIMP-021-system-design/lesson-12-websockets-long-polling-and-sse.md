---
use_when: Designing real-time server-to-client updates (live tracking, notifications, AI token streaming, live feeds, or bidirectional chat/games), choosing among Short Polling, Long Polling, SSE, and WebSockets, or scaling stateful open connections with Redis Pub/Sub and jittered reconnects
write_up: D:\System_Design\lesson-output\12_WebSockets_Long_Polling_and_SSE_Deep_Dive.md
---

# Lesson 12: WebSockets, Long Polling, and Server-Sent Events (SSE)

## Rules

1. **Apply the two-question rule before picking a real-time transport:** Ask **(1) Direction:** if events travel strictly *server → client* (notifications, live order feed, kitchen screen, AI word-by-word token streaming), choose **SSE**; if both sides send frequently (chat, multiplayer games, interactive tracking), choose **WebSocket**. Ask **(2) Urgency:** if a few seconds of lag on slowly changing jobs (monthly report completion) is harmless, stay on plain **Short Polling** every `10–15s`.
2. **Never use tight Short Polling (`1s`) on high-frequency client tracking:** Polling `1,000` trackers every `1s` when GPS updates every `5s` generates `1,000 req/s` with `80%` empty replies, doubling server bills and draining phone batteries, while widening to `15s` leaves data `~7.5s` stale and drops intermediate positions. Push (`SSE`/`WebSocket`) drops empty traffic to `0%` (`200 msg/s` for `1,000` trackers) at the cost of holding open connections.
3. **Prefer SSE over WebSockets for one-way server push:** SSE runs over plain HTTP (`text/event-stream`) using the browser's built-in `EventSource` API, automatically reconnects on drops, and sends `Last-Event-ID` so the server can replay missed events; watch out for HTTP/1.1's `~6` per-origin tab connection cap (mitigated by HTTP/2 multiplexing).
4. **Budget for WebSocket's hidden operational taxes beyond the `101` handshake:** Upgrading via `GET /ws` (`Upgrade: websocket` → `101 Switching Protocols`) switches TCP to tiny full-duplex binary `frames` (`2` HTTP handshakes vs. `6` for `SSE + POST` and `10` for `Long Polling` in a 4-message chat), but requires DIY reconnect logic, missed-message replay, per-message authorization, and lacks native HTTP caching or status codes.
5. **Design for stateful scaling, Pub/Sub fan-out, and jittered reconnect storms:** Open SSE/WebSocket sockets keep state in server RAM, pin clients to specific hosts across load balancers, require a shared **Redis Pub/Sub** channel (`order:101`) when sender and receiver land on different servers, and need randomized client reconnect **jitter** (e.g., `[0, 5s]`) so server restarts do not trigger a simultaneous reconnect thundering herd.

## Lesson Write-Up

Lesson write-up: D:\System_Design\lesson-output\12_WebSockets_Long_Polling_and_SSE_Deep_Dive.md
