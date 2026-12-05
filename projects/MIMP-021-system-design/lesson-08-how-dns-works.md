---
use_when: Planning domain or server IP migrations, configuring DNS records or TTL values, troubleshooting split/unreachable site access, or using DNS for load balancing and CDN routing.
write_up: D:\System_Design\lesson-output\08_How_DNS_Works_Deep_Dive.md
---

# Lesson 08: How DNS Works — Distributed Hierarchy & TTL Dynamics

## Rules

1. **Expect split routing during changes whenever TTL is high**
   DNS answers are cached simultaneously across browsers, OSes, and shared ISP/public resolvers for up to the record's `TTL` (e.g., `86,400s` = 24h); changing an IP without respecting remaining TTL routes users across old and new servers simultaneously.

2. **Follow the 4-step zero-downtime DNS migration playbook**
   Keep TTL medium/high normally for speed and outage resilience, lower TTL (e.g., to `300s`) at least one full old-TTL period before cutover, keep the old server running through cutover until traffic drains, then raise TTL back up.

3. **Respect the recursive delegation chain when debugging resolution**
   Domains resolve right-to-left from TLD upward across layered authorities (`Resolver -> Root -> TLD -> Authoritative`), avoiding a single point of failure; remember `CNAME` aliases point only to another domain name, while `NS` delegates zone authority.

4. **Check DNS first when a healthy server appears unreachable**
   Before assuming backend failure on a site outage, verify the four common DNS failures: forgotten domain renewal, a typo in `A`/`AAAA`/`CNAME` records, high-TTL stale cache after an IP move, or an authoritative DNS provider outage.

5. **Use DNS deliberately as a traffic-routing layer**
   Beyond name lookup, DNS supports lightweight round-robin load balancing (rotating multiple `A`-record IPs) and geographic proximity routing (directing regional queries to the nearest CDN or edge origin).

## Lesson Write-Up

Lesson write-up: D:\System_Design\lesson-output\08_How_DNS_Works_Deep_Dive.md
