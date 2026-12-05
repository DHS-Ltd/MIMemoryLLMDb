---
use_when: Debugging slow page loads or API waterfalls, structuring URLs/routes, interpreting HTTP status codes, or optimizing TCP/TLS connection and asset caching.
write_up: D:\System_Design\lesson-output\07_How_a_Request_Works_Deep_Dive.md
---

# Lesson 07: How a Request Works — The Complete Journey

## Rules

1. **Separate URL routing parts from browser-only fragments**
   A URL carries six parts (`protocol`, `domain`, `port`, `path`, `query`, `fragment`). The first five drive transport and server handling, whereas the `#fragment` is stripped locally by the browser and never sent to the server.

2. **Account for the physical round-trip tax before blaming server CPU**
   Cold connections pay sequential speed-of-light RTTs for DNS lookup, the 3-way TCP handshake, and TLS key negotiation before a single HTTP byte is requested; distant origins multiply every cold handshake delay.

3. **Keep persistent connections and multi-layer caching active**
   Combining DNS caching, HTTP `Keep-Alive` (reusing TCP/TLS sessions), browser cache, and CDN edge delivery cuts repeat page load latency by over 50% (e.g., 350ms cold down to 170ms warm) and shrinks cold asset fetches.

4. **Read the first digit of HTTP status codes to isolate fault ownership**
   Use `2xx` (success), `3xx` (redirect), `4xx` (client/caller error such as `404 Not Found`), and `5xx` (server failure such as `500`/`503`) to separate broken paths or bad inputs from backend outages immediately.

5. **Never mistake the TLS padlock for domain legitimacy**
   HTTPS/TLS guarantees an encrypted channel against passive Wi-Fi or ISP eavesdropping, not trustworthiness; malicious or phishing sites can hold valid TLS certificates, so domain spelling remains the identity check.

## Lesson Write-Up

Lesson write-up: D:\System_Design\lesson-output\07_How_a_Request_Works_Deep_Dive.md
