# Project Memory — System Design Learning Track

Purpose: Knowledge for the whole business, tied to no product.

- [System Design Curriculum](system-design-curriculum.md) — Course roadmap, modules covered, lesson index, and progress
- [Video-to-Lesson Pipeline](video-to-lesson-pipeline.md) — Standard operating procedure for turning lecture videos into deep-dive study guides using `/watch` and `ffmpeg`
- [Mobile Remote Operations](mobile-remote-operations.md) — Host-side Tailscale SSH operator menu, action registry, and agent harness launcher
- [Lesson 03: Latency vs Throughput](lesson-03-latency-and-throughput.md) — Exhaustive analysis of latency, throughput, waterfall diagnostics, hardware numbers, and percentiles (`lesson-output/03_Latency_and_Throughput_Deep_Dive.md`)
- [Lesson 04: Availability, SLA, SLO & "The Nines"](lesson-04-availability-sla-slo.md) — Uptime measurement, the Nines scale, series vs parallel compounding, SLI/SLO/SLA hierarchy, and Error Budget governance (`lesson-output/04_Availability_SLA_SLO_Deep_Dive.md`)
- [Lesson 05: Scalability — Vertical vs. Horizontal](lesson-05-scalability.md) — Hardware ceiling, SPOF risk, non-linear hardware costs, stateless architecture & the Cart Bug, shared Redis state, and cloud auto-scaling economics (55% cost savings) (`lesson-output/05_Scalability_Vertical_vs_Horizontal_Deep_Dive.md`)
- [Lesson 06: PACELC Theorem — Consistency vs. Latency](lesson-06-pacelc-theorem.md) — Beyond CAP into normal-state L vs. C trade-offs, synchronous vs. asynchronous replication, tunable quorums ($W + R > N$), slow-node latency masking, and feature-tiered consistency (`lesson-output/06_PACELC_Theorem_Deep_Dive.md`)
- [Lesson 07: How a Request Works — The Complete Journey](lesson-07-how-a-request-works.md) — 6 URL parts (fragment stays local), 8-step lifecycle, TCP/TLS handshake RTT cost, HTTP methods & first-digit status codes, packet reassembly, and 3-layer caching cutting load time 350ms to 170ms (`lesson-output/07_How_a_Request_Works_Deep_Dive.md`)
- [Lesson 08: How DNS Works — Distributed Hierarchy & TTL Dynamics](lesson-08-how-dns-works.md) — Layered hierarchy (Root, TLD, Authoritative), right-to-left domain resolution, 3-layer DNS caching, 6 core record types, TTL cutover outages & zero-downtime playbook, and DNS load balancing/CDN geo-routing (`lesson-output/08_How_DNS_Works_Deep_Dive.md`)
- [Lesson 09: TCP, UDP, and HTTP Evolution](lesson-09-tcp-udp-and-http-evolution.md) — Packet hazards, TCP 4-mechanism reliability & 3-way handshake, HOL blocking, UDP zero-state strengths & app-layer control, late-packet decision rule, HTTP/1.1 6-connection hack -> HTTP/2 multiplexing TCP-HOL trap -> HTTP/3 QUIC over UDP (`150ms` vs `200ms` vs `400ms`, Connection ID migration), and 4 misconceptions (`lesson-output/09_TCP_UDP_and_HTTP_Evolution_Deep_Dive.md`)

