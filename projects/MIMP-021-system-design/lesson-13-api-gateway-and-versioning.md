---
use_when: Designing an API Gateway or Backend for Frontend (BFF) in front of microservices, deciding where to place authentication/TLS/rate limiting/routing versus business logic, evaluating whether an API change breaks legacy clients, or planning API versioning and deprecation
write_up: D:\System_Design\lesson-output\13_API_Gateway_and_Versioning_Deep_Dive.md
---

# Lesson 13: API Gateway & API Versioning

## Rules

1. **Put a single thin API Gateway in front of microservices — never duplicate auth across every service:** Direct client-to-service access ($C \times S$ exposed paths) causes duplicate token checks and leaked topologies; centralize **TLS termination, authentication (`401`), per-caller rate limiting (`429`), routing, logging, and lightweight payload translation** inside a proven gateway (Nginx, Envoy, Kong, or managed cloud gateways) behind a load balancer for HA.
2. **Keep gateways razor-thin and still authorize inside each domain service:** Never place business logic (discounts, loyalty points, reporting) in the API Gateway, and remember the gateway only authenticates identity (`401`) while each microservice remains responsible for per-object authorization (`403` ownership checks). Split into **Backend for Frontend (`BFF`)** client-specific gateways (Mobile, Web, Partner) only once client shapes and teams diverge.
3. **Apply the compatibility master rule before every API edit:** Adding optional response fields (`eta_minutes`), new endpoints (`/receipt`), or optional query filters (`?area=`) is safe; renaming/deleting fields (`qty → quantity`), adding mandatory request parameters (`422`), or changing field data types (`820 → "820"`) is breaking and requires **`/v2/`** — while new enum values or changed error text require caution unless clients follow the **Tolerant Reader** rule (ignore unknown fields, handle unknown values gracefully).
4. **Use the dual-field expand-and-contract bridge before spinning up `/v2/` for a single field:** When renaming one JSON key (`qty → quantity`), emit both keys temporarily (`"qty": 2, "quantity": 2`) so legacy `v1` apps and `v2` apps work side by side without breaking riders at 1 AM, then remove the old key once gateway logs show zero `v1` readers.
5. **Sunset old API versions through the 4-step measured deprecation playbook, never abrupt cutoffs:** Mobile updates lag for months (`90/200` riders still on `v1` at 2 months; `26/200` at 6 months passively) and partners control their own servers — so announce `Deprecation` headers + end dates early, count `/v1/` vs. `/v2/` in gateway logs, drive upgrades via in-app banners/emails/docs (shrinking stragglers to `10` at 4 months and `2` at 6 months), and return clear upgrade messages when retired.

## Lesson Write-Up

Lesson write-up: D:\System_Design\lesson-output\13_API_Gateway_and_Versioning_Deep_Dive.md
