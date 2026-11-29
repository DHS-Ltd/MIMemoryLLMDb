---
name: feedback-sonnet-builds-opus-verifies
description: "Code builds go to a Sonnet subagent; Opus designs the brief and verifies the result (user rule, all projects)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: ca006585-18e9-4d53-a70f-64cf09c666e6
  modified: 2026-11-29T02:07:43.478Z
---

When something is to be built, Opus (the main session) designs it and writes the build brief, a **Sonnet** subagent
does the build, and Opus verifies the result (diff review, tests, live run) before the user judges.

**Why:** the user's standing practice across projects ("Opus designs and checks, Sonnet builds",
`E:\Self_project\AILearning\Agent_Harness\PLAN.md:34`); restated for DHV on 2026-11-29 when starting Patient Disc P2
("remember to build something use the sonnet model. Verify with opus").

**How to apply:** spawn the builder with `model: "sonnet"` and a self-contained brief (files, exact behaviour,
tests to write, build commands, traps from [[dhv-build-pipeline-traps]]). Never hand-build a whole phase in the main
session; small fixes found while verifying are fine. Say "verified" only after the Opus check shows proof.
