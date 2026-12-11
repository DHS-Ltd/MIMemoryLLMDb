---
name: system-design-curriculum
description: "Roadmap, progress tracking, and module overview for the System Design learning track"
metadata:
  node_type: memory
  type: project
  modified: 2026-12-11T16:40:00.000Z
aliases: [system_design_curriculum]
---

# System Design Curriculum & Progress

The project repository (`D:\System_Design`) hosts a full system design learning track. Knowledge is extracted directly from high-quality video courses and compiled into comprehensive reference documents in `lesson-output/`.

## Progress Overview

| Module | Lesson ID | Topic | Status | Output Document |
|---|---|---|---|---|
| **01. Fundamentals** | Lesson 01 | System Design Introduction & Principles | Available in `Course_Video/SD_1_...mp4` | Pending synthesis |
| **01. Fundamentals** | Lesson 02 | Functional vs Non-Functional Requirements | Available in `Course_Video/SD_2_...mp4` | Pending synthesis |
| **01. Fundamentals** | Lesson 03 | Latency vs. Throughput — Numbers Every Engineer Must Know | ✅ **Completed** | `lesson-output/03_Latency_and_Throughput_Deep_Dive.md` |
| **01. Fundamentals** | Lesson 04 | Availability, SLA, SLO & "The Nines" | ✅ **Completed** | `lesson-output/04_Availability_SLA_SLO_Deep_Dive.md` |
| **01. Fundamentals** | Lesson 05 | Scalability: Vertical vs Horizontal Scaling | ✅ **Completed** | `lesson-output/05_Scalability_Vertical_vs_Horizontal_Deep_Dive.md` |
| **01. Fundamentals** | Lesson 06 | CAP Theorem & PACELC Theorem | ✅ **Completed** | `lesson-output/06_PACELC_Theorem_Deep_Dive.md` |
| **02. Networking & APIs** | Lesson 07 | How a Request Works — The Complete Journey | ✅ **Completed** | `lesson-output/07_How_a_Request_Works_Deep_Dive.md` |
| **02. Networking & APIs** | Lesson 08 | How DNS Works — Distributed Hierarchy & TTL Dynamics | ✅ **Completed** | `lesson-output/08_How_DNS_Works_Deep_Dive.md` |
| **02. Networking & APIs** | Lesson 09 | TCP, UDP, and HTTP Evolution (HTTP/1.1 → HTTP/2 → HTTP/3) | ✅ **Completed** | `lesson-output/09_TCP_UDP_and_HTTP_Evolution_Deep_Dive.md` |
| **02. Networking & APIs** | Lesson 10 | Good API Design Practices (REST, Idempotency, Pagination & Versioning) | ✅ **Completed** | `lesson-output/10_Good_API_Design_Practice_Deep_Dive.md` |
| **02. Networking & APIs** | Lesson 11 | gRPC & GraphQL — Choosing the Right API Paradigm Beyond REST | ✅ **Completed** | `lesson-output/11_gRPC_and_GraphQL_Deep_Dive.md` |
| **02. Networking & APIs** | Lesson 12 | WebSockets, Long Polling, and Server-Sent Events (SSE) | ✅ **Completed** | `lesson-output/12_WebSockets_Long_Polling_and_SSE_Deep_Dive.md` |
| **02. Networking & APIs** | Lesson 13 | API Gateway & API Versioning | ✅ **Completed** | `lesson-output/13_API_Gateway_and_Versioning_Deep_Dive.md` |
| **02. Networking & APIs** | — | Rate Limiting Algorithms | Upcoming | Queued |
| **03. Load Balancing** | — | L4 vs L7 Load Balancers, Consistent Hashing | Upcoming | Queued |
| **04. Caching** | — | Cache Invalidation, Eviction (LRU/LFU), Cache Aside, Write-Through | Upcoming | Queued |
| **05. Storage & Databases**| — | SQL vs NoSQL, Sharding, Replication, ACID vs BASE, B-Trees vs LSM Trees | Upcoming | Queued |
| **06. Async Processing**| — | Message Queues, Kafka/RabbitMQ, Event-Driven Architecture | Upcoming | Queued |
| **07. Distributed Systems**| — | Consensus (Raft/Paxos), Distributed Locks, Sagas | Upcoming | Queued |

## Standards for Every Lesson

1. **Exhaustive coverage**: Zero skipped concepts, zero hand-waving.
2. **Visual continuity**: High-resolution screenshots of every slide and diagram stored in `lesson-output/images/<Lesson_ID>/`.
3. **Dual mental models**: Physical real-world analogies coupled with formal software definitions.
4. **Actionable diagnostics**: Profiling tools (waterfall, DevTools, metrics).
5. **Trade-off emphasis**: Every architectural pattern highlights both gains and costs.
