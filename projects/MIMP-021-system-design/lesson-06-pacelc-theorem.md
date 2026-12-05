---
use_when: Designing distributed databases or multi-region replication, choosing between synchronous and asynchronous replication, or tuning read/write quorums for latency vs consistency.
write_up: D:\System_Design\lesson-output\06_PACELC_Theorem_Deep_Dive.md
---

# Lesson 06: PACELC Theorem — Consistency vs. Latency

## Rules

1. **Design primarily for normal operations (Else), not just partitions**
   CAP governs rare network partitions ($P \to A \lor C$), leaving 99.9%+ normal runtime unaddressed. PACELC closes this blind spot: even on a healthy network ($E$), replicating synchronously costs Latency ($L$) while async replication risks stale reads ($C$).

2. **Avoid the slowest-node latency trap ($W = N$)**
   Requiring acknowledgments from all replicas binds every client write to $\max(L_1, \dots, L_N)$, letting one congested WAN link stall the entire cluster.

3. **Use tunable majority quorums ($W + R > N$) as a latency shock absorber**
   Setting $W = \lfloor N/2 \rfloor + 1$ guarantees durability across a crash while masking lagging replicas, provided quorum members reside within low-latency metro availability zones rather than cross-continent WAN links.

4. **Treat consistency as a deployment configuration, not a database brand**
   Engine labels like SQL or NoSQL do not dictate consistency; the replication protocol, write concern, and read concern decide whether a store behaves as PC/EC or PA/EL.

5. **Tier consistency strictly by feature business impact**
   Apply fast eventual consistency (PA/EL) to catalogs, images, and reviews where brief staleness is harmless; enforce strict quorum consistency (PC/EC) on finite inventory, ledgers, and payments where staleness causes financial loss.

## Lesson Write-Up

Lesson write-up: D:\System_Design\lesson-output\06_PACELC_Theorem_Deep_Dive.md
