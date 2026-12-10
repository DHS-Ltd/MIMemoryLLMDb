---
use_when: Choosing TCP vs UDP, designing real-time streaming or interactive calls, debugging mobile page freezes, upgrading HTTP/1.1 or HTTP/2 to HTTP/3 (QUIC), or reasoning about Head-of-Line blocking
write_up: D:\System_Design\lesson-output\09_TCP_UDP_and_HTTP_Evolution_Deep_Dive.md
---

# Lesson 09: TCP, UDP, and HTTP Evolution (HTTP/1.1 -> HTTP/2 -> HTTP/3)

## Rules

1. **Apply the late-packet utility test before picking TCP or UDP:** Ask whether a lost packet arriving late is still useful — choose **TCP** when every byte must arrive intact and in order (menus, payments, HTML/JSON, documents), and choose **UDP** when fresh real-time state beats late recovery (video calls, live gaming, small 1-RTT DNS queries).
2. **Choose transport by latency tolerance, not media type alone:** A buffered live cooking broadcast tolerates a few seconds of client buffer so **chunked HTTP/TCP** prevents stalls cleanly, whereas two-way live video Q&A collapses under 2-second pauses and requires **UDP**.
3. **Treat TCP Head-of-Line (HOL) Blocking as a hidden concurrency killer:** TCP holds every subsequent arrived packet in a receive buffer when one earlier segment drops; over single-connection **HTTP/2**, one dropped `style.css` packet stalls every healthy sibling file (`app.js`, images), sometimes making HTTP/2 slower than 6-connection HTTP/1.1 on lossy mobile links.
4. **Use HTTP/3 (QUIC over UDP) for setup speed, loss isolation, and network switches:** QUIC runs inside a standard UDP envelope so firewalls pass it, merges connection setup and TLS 1.3 into **1 RTT** (**0-RTT** on repeat connections), restricts packet-loss stalls to **only the affected stream**, and preserves sessions across Wi-Fi to Mobile IP changes via a **Connection ID**.
5. **Deploy HTTP/3 declaratively at the edge and ignore the UDP-loss myth:** Enable HTTP/3 (`http3 on`) on Nginx, CDNs, or Load Balancers while keeping HTTP/2 and HTTP/1.1 as automatic fallbacks — and remember HTTP/3 **never loses webpage bytes** because QUIC implements full per-stream retransmission above UDP.

## Lesson Write-Up

Lesson write-up: D:\System_Design\lesson-output\09_TCP_UDP_and_HTTP_Evolution_Deep_Dive.md
