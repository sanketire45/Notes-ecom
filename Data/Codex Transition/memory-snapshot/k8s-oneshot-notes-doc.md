---
name: k8s-oneshot-notes-doc
description: "Ongoing Kubernetes one-shot HTML revision doc, extended incrementally as Sanket writes raw notes"
metadata: 
  node_type: memory
  type: project
  originSessionId: 9ae6fcf7-31f3-4b03-938c-fd3126023a38
---

Sanket is building a **Kubernetes one-shot revision + reference doc** as a self-contained HTML file, to escape tutorial hell by pairing the Train-with-Shubham K8s one-shot playlist with his real Ecommerce-Spring microservices project.

**Files** (in `/Users/sanketwalunj/Desktop/DevOps masterclass/8_Kubernetes/One_Shot_Notes/`):
- `kubernetes-oneshot.html` — the deliverable (dark One-Dark theme, sidebar TOC + progress bar, search, ⚡ Revision Mode toggle, inline SVG diagrams, 6 blocks per section: 🔑 one-liner · 💡 why · 🧭 diagram · 🧪 your-lab · 🛒 ecommerce tie-in · 🎤 interview flashcards + ⚠️ pitfalls).
- `PLAN.md` — the build plan, source strategy, note-writing strategy, and progress/change log.

**THE GOLDEN RULE:** only write sections up to where his OWN raw notes have reached. As he adds raw notes for a new topic, extend the HTML one section at a time and advance the frontier (update the progress bar + sidebar pill + PLAN.md change log).

**As of 2026-07-06:** written through Section 8 (frontier = Deployments/ReplicaSets/Rolling Updates/Scaling). Sections 9–18 (Services onward) are stubs. **Services is next.**

Content is triangulated: Shubham syllabus = skeleton, the `01`–`16` masterclass files = depth well (mine best WHY/diagram/Q&A via a parallel extraction workflow), his raw lab logbook = anchor (real errors: matchLables typo, nginx-latest hyphen→ImagePullBackOff, two-ReplicaSet zero-downtime rollout). Ties to [[ecommerce-project-devops-learning-vehicle]] and [[ecommerce-devops-roadmap-and-dublin-market]]. Follows [[teach-practical-first-then-explain]].
