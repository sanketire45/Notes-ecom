---
name: ecommerce-devops-roadmap-and-dublin-market
description: The end-to-end roadmap for the ecommerce DevOps project + researched Dublin market/interview facts (2026)
metadata: 
  node_type: memory
  type: reference
  originSessionId: 20373609-7af5-497a-8222-da8bac2f85f3
---

Full end-to-end plan for developing the ecommerce project into a Dublin-interview-ready flagship portfolio lives at `/Users/sanketwalunj/Desktop/java projects/Ecommerce-Spring/DEVOPS_ROADMAP.md` (written 2026-07-03, grounded in deep Dublin market research + a masterclass-notes coverage audit). Relates to [[ecommerce-project-devops-learning-vehicle]] and [[master-whirlpool-cicd-before-kt-session]].

**Roadmap phases (project climb):** 0 baseline (done: Dockerfiles + manual containers) → 1 Docker+Compose (here) → 2 local K8s (kind, break-it troubleshooting labs) → 3 Helm (values-per-env, rollback) → 4 CI pipeline (GitHub Actions + Jenkinsfile, Trivy/Sonar scan → registry) → 5 GitOps ArgoCD + Argo Rollouts (canary/blue-green) → 6 Terraform + real AWS EKS/ECR/IAM/RDS/Secrets Manager → 7 observability (Prometheus/Grafana/Loki/Alertmanager, SLOs) → 8 DevSecOps/secrets (External Secrets, RBAC, NetworkPolicies) → 9 SRE/production-readiness + capstone README/postmortem → 10 stretch: IDP/Backstage golden paths.

**Dublin DevOps market facts (2026, researched):**
- Non-negotiable stack: Git, Docker, Kubernetes, Terraform, one CI/CD (GitHub Actions or Jenkins), one cloud (AWS). K8s + Terraform in nearly every interview.
- Shift: DevOps → Platform Engineering (IDPs, golden paths, Backstage baseline). GitOps is default (64%+ enterprises; ArgoCD ~50% vs Flux ~11%); ArgoCD + Argo Rollouts for progressive delivery.
- Two Dublin clusters: (a) AWS product/scale-ups (Stripe, Intercom, HubSpot, Tines, Datadog, Workday, Ryanair) — Sanket's lane, matches Whirlpool; (b) Azure enterprise/banking (AIB, BOI, Citi, Version 1) — compliance/DORA, AZ-400.
- Interview = 5 rounds: recruiter → technical phone (tool depth) → LIVE troubleshooting (screen-shared broken system: CrashLoopBackOff, unresponsive API server, deploy-ok-but-app-down, flaky pipeline) → system design ("CI/CD for 200 microservices", zero-downtime, trade-offs) → behavioral/on-call STAR (often decides offer).
- Tool depth probed 3 levels: definition → "walk me through one YOU built" → architecture/trade-off. Foundations (Linux/net/DNS/TCP) tested in separate rounds.
- Certs (10-15% premium): CKA/CKAD, AWS SAA-C03/DOP-C02, Terraform Associate. Salary: entry €60k, mid €68-86k Dublin, senior €100-125k, specialized €120-160k+.

**TIMELINE (critical):** Hard deadline **Tue 25 Aug 2026** to be Dublin-interview-ready (~7.5 weeks from 2026-07-04). **Chosen strategy (his call, informed of the depth risk): MAX CRAM — all 9 phases in July (Jul 4-31), then DEEPEN each layer in August + apply + interview + CKA.** July = breadth/get-everything-working; August = depth pass while interviewing. Golden rule agreed: if a phase isn't clicking, get it working, note it, move on — don't block the chain. Interactive tracker at `/Users/sanketwalunj/Desktop/java projects/Ecommerce-Spring/july-tracker.html` (open in browser, localStorage-persisted checkboxes, all 9 phases across 28 days: Kickoff Compose → W1 K8s/kind → W2 Helm+CI → W3 GitOps+Terraform/EKS → W4 monitoring+security+capstone, start applying Jul 28). Day-by-day tickable schedule also at `/Users/sanketwalunj/Desktop/java projects/Ecommerce-Spring/DAILY_PLAN.md` (kickoff weekend Jul 4-5 = finish Compose; W1 kind; W2 K8s troubleshooting+Helm start; W3 Helm; W4 CI; W5 GitOps+start applying; W6 Terraform+EKS; W7 observability+security; Aug 24-25 capstone+mock interviews). He can commit **50+ hrs/week (near full-time)** — so the full 8-week roadmap at real depth + interview drilling + CKA cert + mock interviews + filling the empty Helm/CI-CD masterclass notes are all achievable. Emphasis: **balanced** (build project AND drill interview/Whirlpool STAR in parallel every week). This forces prioritization: hands-on the non-negotiable stack + interview-tested scenarios first; park deep-primitive rabbit holes. **Depth rule:** go deep enough to answer ~2 interview follow-ups (Level 3 tool-depth), then STOP — don't chase kernel/NAT internals mid-sprint. He's a Java dev, so app-code fluency is an ADVANTAGE (platform-engineering edge), not a distraction — lean into it.

**Notes gaps this project fills:** Helm (dedicated masterclass EMPTY), CI/CD (only raw research dumps, not restructured), unified AWS/cloud hands-on (scattered), and the missing flagship portfolio project itself. Linux/Networking/Scripting/Containers/K8s/Terraform/SRE notes are already complete (theory).
