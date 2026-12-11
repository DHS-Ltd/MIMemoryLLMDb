---
use_when: Choosing between REST, GraphQL, and gRPC across external partners, multi-screen mobile apps, dashboards, or internal microservices; fixing over-fetching, under-fetching, GraphQL N+1 queries, or JSON serialization overhead and type bugs
write_up: D:\System_Design\lesson-output\11_gRPC_and_GraphQL_Deep_Dive.md
---

# Lesson 11: gRPC & GraphQL — Choosing the Right API Paradigm Beyond REST

## Rules

1. **Match the API paradigm to the communication boundary instead of picking one everywhere:** Keep **REST** for external partners and uniformly shared CDN-cacheable reads (`GET /v1/menu`), use **GraphQL** (`POST /graphql`) when diverse mobile screens or dashboards suffer from over-fetching and multi-hop under-fetching, and use **gRPC** for high-throughput internal microservice calls (`thousands/sec`) and native HTTP/2 streaming.
2. **Treat GraphQL as a complexity transfer, never free magic:** GraphQL eliminates mobile waste (`691 B -> 198 B`, collapsing `2-3` REST calls into `1`) by moving complexity onto the server — so enforce **depth and query-cost budgets** against nested query abuse, pair `POST /graphql` with **Automatic Persisted Queries / client caches** where HTTP CDN caching is lost, and isolate field-level authorization per resolver.
3. **Eliminate the GraphQL `N+1` database trap with `DataLoader` batching before shipping:** Naive nested resolvers for `20` orders plus riders fire `1 + 20 = 21` SQL queries and become slower than REST; coalesce foreign keys per request tick (`WHERE id IN (...)`) via `DataLoader` to cut queries down to `2`.
4. **Use `.proto` contracts and Protobuf binary wire tags internally for speed and type safety:** Transmitting base-128 varint field numbers (`08 65 10 DE 02 18 01` = `7 bytes` vs. `41 bytes` JSON, `~410 KB/s -> ~70 KB/s` at `10,000 msg/s`) slashes network and CPU parse cost while catching type mismatches like `"amount": "350"` at codegen/compile time rather than crashing live production services at 2 AM — and never renumber existing field tags.
5. **Avoid gRPC where humans, browsers, or simple low-volume services dominate:** Native gRPC cannot be called directly from browser JS without a `gRPC-Web`/Envoy proxy, creates `.proto` onboarding friction for outside partners, produces human-unreadable wire payloads requiring tools (`grpcurl`, server reflection), and is unnecessary overhead for tiny two-service systems trading a few hundred calls per day.

## Lesson Write-Up

Lesson write-up: D:\System_Design\lesson-output\11_gRPC_and_GraphQL_Deep_Dive.md
