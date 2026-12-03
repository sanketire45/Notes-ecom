# DEVOPS_ROADMAP.md — Ecommerce project → Dublin-interview-ready (end-to-end plan)

> **Purpose.** Turn the Spring Boot ecommerce microservices project into ONE flagship,
> well-documented, end-to-end DevOps portfolio project that (1) gives real hands-on across the
> full 2026 Dublin non-negotiable stack, (2) fills the gaps in the DevOps masterclass notes,
> and (3) rehearses Sanket's real Whirlpool CI/CD story with the exact interview question-types
> Dublin asks. Built practical-first, concept-by-concept, then the industry way.
>
> **Grounded in:** deep research on the Dublin DevOps market + interview formats (2026), a
> coverage audit of the DevOps masterclass notes, and the Whirlpool canonical story.
> **Date:** 2026-07-03.

---

## 1. The target — Dublin DevOps market reality (2026)

**The non-negotiable stack** (shows up in nearly every interview, all sources agree):
`Git · Docker · Kubernetes · Terraform · one CI/CD tool (GitHub Actions or Jenkins) · one cloud (AWS)`.
Kubernetes + Terraform appear in *almost every* interview regardless of company size.

**The structural shift:** "DevOps" is maturing into **Platform Engineering** — building internal
developer platforms (IDPs) and golden paths as a product. GitOps is now the *default* Kubernetes
delivery model (64%+ of enterprises; ArgoCD ~50% vs Flux ~11%), usually ArgoCD + Argo Rollouts for
progressive delivery (canary / blue-green).

**Two Dublin clusters** (speak to both by mastering concepts, not one vendor):
- **(a) AWS product / scale-ups** — Stripe, Intercom, HubSpot, Tines, Datadog, Workday, Ryanair, LearnUpon.
  High deploy frequency, GitHub Actions/Jenkins, K8s/ECS, Terraform + GitOps. **This is Sanket's lane** (matches Whirlpool AWS+EKS+Helm).
- **(b) Azure enterprise / banking** — AIB, Bank of Ireland, Citi, Northern Trust, Version 1.
  Azure DevOps/Jenkins, AKS/OpenShift, compliance-driven (DORA regulation, approval gates), AZ-400 valued.

**Interview format — 5 rounds** (from the honest 2026 guide + Dublin company threads):
1. **Recruiter screen** (~20m) — background, comp.
2. **Technical phone** (~45–60m) — fundamentals + tool depth.
3. **Live troubleshooting** (~60–90m) — a *real broken system*, screen-shared. (CrashLoopBackOff, unresponsive API server, deploy-succeeded-but-app-down, flaky pipeline.)
4. **System design** (~60m) — "design a CI/CD pipeline for 200 microservices", "how do you do zero-downtime releases". No single right answer; they want trade-off reasoning.
5. **Behavioral / on-call** (~45m) — STAR incident stories, conflict, blameless postmortems. *Often decides the offer.*

**Tool-depth is probed in 3 levels** — for any tool on your resume:
`Level 1 definition → Level 2 "walk me through one YOU built" → Level 3 architecture/trade-off`.

**Foundations** (Linux, networking, DNS, TCP) are tested in **separate** rounds → covered by the masterclass topic notes, not this project.

**Certs that pay** (10–15% premium): CKA/CKAD, AWS (SAA-C03 / DOP-C02), HashiCorp Terraform Associate.

**Salary bands:** entry €60k · mid €68–86k (Dublin) · senior €100–125k · specialized cloud/platform €120–160k+ · contract €550–750/day.

---

## 2. Gap analysis — masterclass notes vs the market (what THIS project must fill)

Notes coverage audit (`/Users/sanketwalunj/Desktop/DevOps masterclass`):

| Topic | Notes status | This project's job |
|---|---|---|
| Linux, Networking, Scripting | ✅ complete (theory) | tested in separate rounds — not this project |
| Containers / Docker | ✅ very complete (incl. Compose, registries, CICD, internals) | **give hands-on** |
| Kubernetes | ✅ very complete (incl. GitOps, EKS, platform-eng, observability, CKA) | **give hands-on** |
| Terraform, Ansible | ✅ complete (theory) | **give hands-on (Terraform)** |
| SRE (SLO, observability, incident, system design) | ✅ very complete | **give hands-on** |
| **Helm** | ❌ dedicated masterclass EMPTY (only lightly in K8s/09) | **FILL — build a real chart** (also his Whirlpool CD tool) |
| **Kustomize** | ❌ dedicated masterclass EMPTY | fill lightly (Helm-vs-Kustomize interview point) |
| **CI/CD** | ⚠️ only raw research dumps, NOT restructured/learnable | **FILL — build a real pipeline** (his CORE experience + non-negotiable) |
| **Cloud / AWS (unified)** | ⚠️ scattered (Networking VPC, K8s EKS, TF) — no unified hands-on | **FILL — provision real AWS via Terraform** |
| **A flagship portfolio project** | ❌ none — notes are theory | **THIS IS IT.** Recruiters want 3–5 deep, documented projects > 10 shallow. |

**Verdict:** the notes are strong on *theory*; the market rewards *practical pipeline design + live
troubleshooting + a documented project*. This project is the missing **experiential engine** and it
specifically closes the four ❌/⚠️ gaps above (Helm, CI/CD, AWS, portfolio) plus turns the ✅ theory into muscle memory.

---

## 3. The phased roadmap (current state → flagship)

Each phase is built **practical-first, concept-by-concept, then the industry way**, and lists: what we
build · notes it activates/fills · the Whirlpool mapping · the Dublin interview question-types it arms · "done when".

**Current state (Phase 0 — DONE):** 4 services (product/category, order, Eureka, MySQL) each with its own
multi-stage Dockerfile, running as hand-started containers on a user-defined network `ecommerce-network`;
`order_db` + `ecommerce_db` created; order-service dotenv crash fixed; learned Eureka container-hostname DNS resolution.

---

### Phase 1 — Docker mastery + Docker Compose  *(we are here)*
- **Build:** optimize the multi-stage Dockerfiles (layer caching, non-root, healthchecks); collapse all the
  manual `docker run` commands into ONE `docker-compose.yml` — networks, volumes, env, `depends_on` with
  healthcheck conditions, an init-SQL script to auto-create both DBs. `docker compose up` recreates the whole stack.
- **Notes activated:** Containers/03,04,06,09.
- **Whirlpool map:** the "pre-baked Docker agent" + containerized services; imperative→declarative shift.
- **Interview arms:** imperative vs declarative, image optimization, healthchecks/probes, "why not publish the DB port", compose vs run.
- **Done when:** one command brings the whole stack up healthy, reproducibly, from a clean machine.

### Phase 2 — Local Kubernetes (kind or minikube)
- **Build:** translate compose → K8s manifests (Deployment, Service, ConfigMap, Secret, resources,
  liveness/readiness/startup probes, HPA). Deploy the whole stack locally. Deliberately **break** things to
  practice the live-troubleshooting round (CrashLoopBackOff, ImagePullBackOff, failing readiness, OOMKilled).
- **Notes activated:** Kubernetes/01–08, 11, 14 (troubleshooting).
- **Whirlpool map:** EKS workloads — same objects, local first.
- **Interview arms:** the #1 live round — `kubectl describe` → previous logs → exec; probes; Deployment vs StatefulSet vs DaemonSet; Services/DNS; scaling.
- **Done when:** stack runs on kind; you can diagnose any of the 4 classic pod failures out loud in <5 min.

### Phase 3 — Helm  *(FILLS the empty Helm masterclass)*
- **Build:** package the manifests into a Helm chart; `values-dev/staging/prod.yaml`; templating, helpers,
  `helm upgrade`/`rollback`; a shared chart + per-service values. (Optional: a Kustomize overlay of the same
  app to speak to Helm-vs-Kustomize.)
- **Notes activated / filled:** IaC Helm masterclass (currently empty) + K8s/09.
- **Whirlpool map:** **direct** — "Helm charts, values per env, helm rollback" is literally his CD.
- **Interview arms:** Helm vs Kustomize, values/overrides, chart structure, rollback, templating pitfalls.
- **Done when:** `helm upgrade --install` deploys any env; `helm rollback` demonstrably reverts.

### Phase 4 — CI pipeline (GitHub Actions + Jenkins — BOTH, decided)  *(FILLS the un-restructured CI/CD topic)*
- **Build:** on push/PR → checkout → build → unit tests → lint → **security scan (Trivy image + SonarQube/SonarCloud)**
  → build image → push to registry (GHCR locally, ECR later) → tag by git SHA/semver. (Do it in **GitHub Actions**
  for modern Dublin scale-ups AND a **Jenkinsfile** to mirror Whirlpool — both are cheap to keep.)
- **Notes activated / filled:** CI/CD topic (raw → real), Containers/14.
- **Whirlpool map:** **direct** — his real CI (SonarQube/Veracode gate, build, sign/scan, push to registry).
- **Interview arms:** "walk me through your pipeline", pipeline-as-code, secrets in pipelines, caching/optimization, CD vs Continuous Deployment, GitHub Actions vs Jenkins trade-off.
- **Done when:** a commit auto-produces a scanned, pushed, versioned image with no manual steps.

### Phase 5 — GitOps with ArgoCD (+ Argo Rollouts)  *(the modern platform-eng tilt)*
- **Build:** ArgoCD watches the Git repo; on Helm-values change it auto-syncs to the cluster (app-of-apps).
  Add **Argo Rollouts** for canary + blue-green with automated analysis/rollback.
- **Notes activated:** Kubernetes/10 (GitOps), 13 (platform engineering).
- **Whirlpool map:** the honest "we used Git as source of truth; I'd run ArgoCD to reconcile EKS" integration story.
- **Interview arms:** GitOps (Git as source of truth, drift/self-heal, rollback velocity), ArgoCD vs Flux, canary vs blue-green vs rolling (blast radius/cost trade-off), progressive delivery.
- **Done when:** a git commit to values is what deploys; a bad version auto-rolls-back via canary analysis.

### Phase 6 — Terraform + real AWS (EKS)  *(FILLS the AWS/IaC hands-on gap)*
- **Build:** Terraform (modules + S3 remote state + locking) provisions VPC/subnets, EKS, ECR, IAM (IRSA),
  RDS (MySQL), Secrets Manager. Push images to ECR; ArgoCD/Helm deploy to EKS. (Cost-guard: smallest nodes,
  destroy when idle — or stay on kind and Terraform only the ECR/IAM/registry bits.)
- **Notes activated:** Terraform 00–10, K8s/12 (EKS), Networking/09 (VPC).
- **Whirlpool map:** **direct** — multi-account AWS, ECR, cross-account IAM, EKS.
- **Interview arms:** TF state/locking/remote backend, modules, drift, `count` vs `for_each`, import/taint, multi-AZ, ALB vs NLB, IAM roles vs users, EKS node/IRSA.
- **Done when:** `terraform apply` builds the cloud footprint; app is reachable on EKS; `terraform destroy` cleans up.

### Phase 7 — Observability (Prometheus + Grafana + Loki + Alertmanager)
- **Build:** instrument the Spring services (Micrometer → Prometheus), scrape metrics, Grafana dashboards
  (golden signals: latency/traffic/errors/saturation), Loki for logs, Alertmanager → a webhook (mirrors his
  Google Chat alerting). Define 1–2 **SLOs** with burn-rate alerts.
- **Notes activated:** SRE/01,02,06,11; Kubernetes/11.
- **Whirlpool map:** the "Prometheus+Grafana/Datadog watching agents + microservices, alerts → Google Chat" story.
- **Interview arms:** four golden signals, metrics vs logs vs traces, Prometheus architecture (pull/scrape/PromQL), SLI/SLO/error budget, alert design, RED/USE.
- **Done when:** a dashboard shows the golden signals; an induced error fires an alert to a channel.

### Phase 8 — Security / DevSecOps + secrets
- **Build:** Trivy scan as a hard gate; K8s NetworkPolicies; RBAC least-privilege; **External Secrets Operator
  ← AWS Secrets Manager** (no secrets in Git); non-root, read-only rootfs, dropped capabilities; image signing (cosign, optional).
- **Notes activated:** K8s/07, Containers/12, Terraform/08.
- **Whirlpool map:** Veracode/Wiz scanning gates, AWS Secrets Manager, signing-key handling.
- **Interview arms:** secrets management (the recurring follow-up), DevSecOps/shift-left, RBAC, supply-chain/scanning, pod security.
- **Done when:** no plaintext secrets anywhere; a failing scan blocks the pipeline; least-privilege enforced.

### Phase 9 — SRE / production-readiness + capstone (portfolio packaging)
- **Build:** zero-downtime rolling+canary demo; chaos (kill pods/node, watch self-heal); write a **runbook**,
  run an **induced incident + blameless postmortem**; polished `README` with an architecture diagram and a
  "how to run" + "what I learned / trade-offs" section. This is the recruiter-facing artifact.
- **Notes activated:** SRE/03,04,05,07,08,12; system-design.
- **Whirlpool map:** flaky-test stabilization, patching windows, reliability war-stories → STAR answers.
- **Interview arms:** the 2am-page scenario, incident/postmortem STAR story, system-design round, trade-off reasoning.
- **Done when:** repo reads like a senior engineer's; you can whiteboard the whole system and defend every choice.

### Phase 10 (stretch, senior/platform) — Internal Developer Platform polish
- **Build:** a **Backstage** service catalog + a golden-path template ("new microservice" scaffolds repo +
  pipeline + Helm chart + ArgoCD app). Optional service mesh (Istio/Linkerd), KEDA event autoscaling.
- **Interview arms:** the platform-engineering / IDP / golden-paths narrative that senior Dublin roles now want.

---

## 4. Which phases arm which interview round

| Interview round | Armed by phases |
|---|---|
| Technical phone (tool depth L1–L3) | all — every phase = a resume line you can go 3 levels deep on |
| **Live troubleshooting** | 2 (K8s failures), 4 (broken pipeline), 7 (debug via metrics/logs) |
| **System design** | 4+5+6 (design CI/CD for N microservices), 6 (multi-AZ/EKS), 9 (scale/reliability) |
| **Behavioral / on-call STAR** | 9 (incident + postmortem), plus real Whirlpool stories throughout |
| Foundations (separate round) | masterclass notes (Linux/Networking) — not this project |

---

## 5. Sequencing & guidance
- **Order is deliberate:** each phase consumes the previous (compose→K8s→Helm→CI→GitOps→cloud→observe→secure→SRE). Don't skip.
- **Local before cloud:** Phases 1–5 on the laptop (free). Phase 6 introduces real AWS cost — gate it (tiny nodes, `destroy` when idle) or keep kind + Terraform-only-the-registry.
- **Document as you go:** every phase adds to the README. The documentation IS half the portfolio value.
- **Two CI tools on purpose (DECIDED):** build BOTH GitHub Actions (modern Dublin) + a Jenkinsfile (Whirlpool authenticity) — doubles interview coverage.
- **Cloud depth (DECIDED): real AWS EKS end-to-end** in Phase 6 (not local-only). Cost-guard hard: EKS control plane bills ~€0.09/hr (~€65/mo) even idle + node/NAT/RDS cost — so use the smallest nodes, and **`terraform destroy` every time you stop working**. Rebuild is one `terraform apply`. Treat the Terraform as the "off switch".
- **Pair with the story track:** for pieces the project can't build hands-on (Android CI, MSK, cross-account AWS nuance), drill the `whirlpool_cd.docx` + Dublin question-types separately.

---

## 6. Sources (Dublin market research, 2026)
- Cloud/DevOps salary & skills Ireland 2026 — paymetriclabs, morganmckinley, salaryexpert, roleup.ie
- DevOps/SRE interview format & scenarios 2026 — smenode-academy (honest 2026 guide), kodekloud, novelvista, devopstraininginstitute
- Platform engineering / GitOps 2026 — platformengineering.org, spacelift, dev.to (ArgoCD vs Flux), examcert
- Portfolio projects that get hired 2026 — knowledgehut, skillifysolutions, github (dev-portfolio, NotHarshhaa)
- Existing internal research — `DevOps masterclass/.claude/DUBLIN_INTERVIEW_RESEARCH.md`, `9.CICD/*` (Dublin CI/CD deep-dive), `WHIRLPOOL_CANONICAL.md`
