---
use_when: Designing or reviewing REST APIs, naming resource endpoints, choosing HTTP methods (GET/POST/PUT/PATCH/DELETE), defining status codes and error JSON envelopes, implementing Idempotency-Key retries, designing Offset vs Cursor pagination, or versioning live APIs
write_up: D:\System_Design\lesson-output\10_Good_API_Design_Practice_Deep_Dive.md
---

# Lesson 10: Good API Design Practices (REST, Idempotency, Pagination & Versioning)

## Rules

1. **Keep HTTP methods as verbs and URLs as consistent plural nouns:** Put actions in the HTTP method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) and resources in lowercase hyphenated plural paths (`/v1/orders`, `/v1/menu-items`, `/v1/riders/7/orders?status=pending`), capping relationship nesting at one level so integrators can guess every endpoint cleanly.
2. **Enforce `Safe` on `GET` and account for `Idempotent` semantics:** Never mutate or delete state inside `GET` because browsers, search crawlers, and caches prefetch links automatically; distinguish full-replace `PUT` from partial `PATCH`, and remember `PATCH` is only idempotent for absolute assignments (`status = on_the_way`), not relative increments (`qty + 1`).
3. **Return honest HTTP status codes and a unified 3-key error envelope (never leak internals):** Use `2xx` (`200/201/204`), `3xx` (`301/304`), `4xx` (`400/401/403/404/409/422/429`), and `5xx` (`500/503`) because retry logic and monitoring dashboards depend on them; separate `401` (unknown identity) from `403` (known identity, forbidden), emit `{ error: { code, message, fields } }`, and keep raw DB errors/file lines (`SQLSTATE... OrderController.php:87`) strictly in server logs.
4. **Make non-idempotent `POST` mutations retry-safe with `Idempotency-Key`:** Because mobile clients must retry when a server `201` response drops in transit, require an `Idempotency-Key` header on payment, order, and message `POST` routes and replay the cached response for duplicate keys instead of double-writing the ledger.
5. **Bound list endpoints and prefer Cursor pagination over Offset on changing feeds:** Combine `?status=...`, `sort=-created_at`, `fields=...`, and `limit=...`; reserve `Offset` (`?limit=20&offset=40`) for slow-changing tables needing random page jumps, and use `Cursor` (`?limit=20&after=117`) on live feeds to eliminate duplicate rows on inserts and skipped items on deletes; version breaking renames/removals behind `/v2/` with advance `/v1` deprecation notice.

## Lesson Write-Up

Lesson write-up: D:\System_Design\lesson-output\10_Good_API_Design_Practice_Deep_Dive.md
