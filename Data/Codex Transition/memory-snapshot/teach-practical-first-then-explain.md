---
name: teach-practical-first-then-explain
description: "Sanket wants concepts proven by running real commands FIRST, then explained — never assert untested claims"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 20373609-7af5-497a-8222-da8bac2f85f3
---

When teaching Sanket ([[user-sanket-devops-goal]]) any concept, PROVE it practically first (run the actual command / experiment / query and observe real output), THEN explain based on what was observed. Do not "throw things in the air" — no asserting behavior from memory before verifying it live.

**Why:** He caught a real case (2026-07-03) where I predicted Eureka-on-Docker service calls would fail without `prefer-ip-address=true`. When we actually tested it (curl over the docker user-defined network), the container-ID hostname DID resolve and calls worked — my untested claim was wrong for his setup. Testing first turned a wrong assertion into an accurate, nuanced lesson.

**How to apply:** For each new concept, use the industry-pro practical approach: (1) run it / break it / inspect it with real tools first, (2) show the actual output, (3) then explain the mechanism grounded in that output, (4) note when it differs across environments. Aim teaching at real day-to-day DevOps work and interview readiness. If I can't test something, say so explicitly rather than asserting.

**Agreed cadence (2026-07-03):** go **concept by concept, THEN the industry way** — teach one concept at a time, make it land, then show how it's actually done in industry, before moving to the next. Per-concept format that works for him (mirrors the DevOps masterclass DEPTH METHOD in [[ecommerce-project-devops-learning-vehicle]]): (1) **why-first** — the problem it solves, grounded in his own real setup/pain; (2) **do/break/inspect** with real output; (3) **decode that output** line by line; (4) **"common WRONG mental model" box**; (5) **environment caveats** (e.g. compose vs plain docker vs EKS); (6) **Whirlpool + Dublin interview hook** with a crisp answer. Wait for his "go" before advancing to the next concept.
