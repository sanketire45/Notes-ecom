---
name: cka-industry-reality-research-goal
description: "For CKA Masterclass, the priority research gap is the INDUSTRY-REALITY layer (Dublin architectures, real interview Qs, day-to-day work) — not K8s learning content"
metadata: 
  node_type: memory
  type: project
  originSessionId: e3491c3c-0f46-445d-a56c-536436c81862
---

For the CKA Masterclass (`~/Desktop/CKA masterclass/`), the user determined (2026-06-11) that the **Kubernetes
learning/teaching content is already well-covered** (Claude's own knowledge + live kubernetes.io while writing).
The **priority research gap to fill via deep web research** is the **industry-reality layer**:

1. **Dublin/Ireland company K8s architectures** — publicly disclosed (eng blogs, KubeCon talks, case studies, postmortems)
   for as many companies as possible (Intercom, HubSpot, Stripe, Workday, Ryanair, banks, etc.). NOTE: "leaked" reframed
   to **publicly disclosed** — confidential leaks aren't a trustworthy/ethical source.
2. **Real interview questions** — CKA + K8s platform/SRE/DevOps roles: technical, scenario-based, and **system-design**.
3. **Scenario-based questions** + how to reason through them.
4. **Actual day-to-day industry work** — on-call, runbooks, GitOps PR workflow, what platform engineers really do.

Claude ADDED these aligned gaps: production **war stories / public postmortems**; **behavioral/"tell me about a time"
framing**; freshest **2025/26 CKA exam-taker reports** (post-revision gotchas to sharpen Doc 2 drills).

**Mechanism decided:** do NOT use the deep-research *workflow* (it crashed twice, ~1.15M tokens wasted). Use a
structured, many-wave **direct WebSearch/WebFetch** campaign — trusted sources (company eng blogs, conference talks,
official docs, reputable outlets), go deep, flag inferred vs verified. Save outputs as new numbered reports in
`deep research gathered info/` (continuing from report #8 / the cost reference). Relates to [[cka-notes-dual-goal]].
