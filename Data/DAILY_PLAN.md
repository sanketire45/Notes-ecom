# 🚀 DAILY_PLAN.md — Dublin DevOps Sprint (Jul 4 → Aug 25, 2026)

> **Mission:** Turn the ecommerce project into a flagship end-to-end DevOps portfolio + be
> Dublin-interview-ready by **Tue 25 Aug 2026**. Commitment: **50+ hrs/week**.
> Companion to [DEVOPS_ROADMAP.md](DEVOPS_ROADMAP.md) (the "why" + phase detail).

---

## 🎯 How to use this (motivation mechanics)
- **Tick every box the moment it's done.** Momentum compounds — a visible streak is the fuel.
- **The 4 Daily Non-Negotiables** below happen EVERY day, on top of that day's build tasks.
- **End each day** by ticking the day, writing one line "today I learned…", and a `git commit`.
- **Sundays are lighter** (review + drill only) — this is a marathon; protect the engine.
- **Weekly reward** when a milestone is ticked (you pick it — walk, meal, episode, whatever).
- **Depth rule (tattoo this):** go deep enough to answer 2 interview follow-ups + tie it to
  something you built → then STOP. No kernel/rabbit-hole detours mid-sprint.

---

## 🔁 The 4 Daily Non-Negotiables (tick these EVERY day)
- [ ] 🗣️ **Narrate** one concept I touched today out loud, as if to an interviewer (record once/week)
- [ ] 📝 **Document** — add today's work/learning to the project `README.md`
- [ ] ❓ **Drill** — answer 1 scenario interview question out loud (from the roadmap's question-types)
- [ ] 💾 **Commit** — `git commit` today's work with a clear message

---

## 🏁 Milestone Tracker (the big wins)
- [ ] **Kickoff** — whole stack runs with one `docker compose up`
- [ ] **Week 1** — stack running on local Kubernetes (kind)
- [ ] **Week 2** — can debug the 4 classic pod failures in <5 min; Helm chart started
- [ ] **Week 3** — Helm chart deploys dev/staging/prod; `helm rollback` works; Helm notes filled
- [ ] **Week 4** — a commit auto-builds→scans→pushes an image (GitHub Actions + Jenkinsfile); CI notes filled
- [ ] **Week 5** — a git commit auto-deploys via ArgoCD (GitOps) + canary rollback; **applied to 10+ jobs**
- [ ] **Week 6** — `terraform apply` builds EKS; app live on real AWS; `terraform destroy` clean
- [ ] **Week 7** — Grafana dashboards + alerts live; secrets externalized (no plaintext anywhere)
- [ ] **Final** — capstone README + architecture diagram done; **passed a full mock 5-round interview**

---

# 📅 KICKOFF WEEKEND — Sat Jul 4 → Sun Jul 5
**Theme:** Finish Docker Compose. Get the whole hand-wired stack into ONE file. *Definition of done: `docker compose up` brings all 4 services up healthy from a clean machine.*

### Day 1 — Sat Jul 4
- [ ] Learn Compose Concept 2: translate the MySQL `docker run` → first compose service (line by line)
- [ ] Add product, order, eureka services to `docker-compose.yml`
- [ ] Wire the shared network + `depends_on` + `env_file`/`environment`
- [ ] `docker compose up` — get all 4 containers running together
- [ ] *(the 4 Daily Non-Negotiables)*

### Day 2 — Sun Jul 5 *(lighter)*
- [ ] Add healthchecks + `depends_on: condition: service_healthy` (fix startup ordering properly)
- [ ] Add an init-SQL script to auto-create `ecommerce_db` + `order_db` (kill the manual `docker exec`)
- [ ] Re-run Postman product + order tests against the compose stack → confirm end-to-end still works
- [ ] Tick the **Kickoff milestone** 🎉 + write the README "how to run" section
- [ ] *(Daily Non-Negotiables)*

---

# 📅 WEEK 1 — Mon Jul 6 → Sun Jul 12
**Theme:** Local Kubernetes (kind). Get the whole stack onto K8s. *Done: all services running as Deployments on kind, reachable.*

### Day 3 — Mon Jul 6
- [ ] Install `kind` + `kubectl`; create a local cluster; learn the control-plane vs node picture (hands-on)
- [ ] Concept: Pod vs Deployment vs Service — why each exists
- [ ] Write the first Deployment (product service) + apply it; `kubectl get/describe pod`
- [ ] *(Daily Non-Negotiables)*

### Day 4 — Tue Jul 7
- [ ] Add Deployments for order, eureka, mysql; load your local images into kind
- [ ] Add Services (ClusterIP) + confirm in-cluster DNS name resolution between services
- [ ] *(Daily Non-Negotiables)*

### Day 5 — Wed Jul 8
- [ ] ConfigMaps (app config) + Secrets (DB creds) — move env out of the manifests
- [ ] Wire the services to read from ConfigMap/Secret; redeploy
- [ ] *(Daily Non-Negotiables)*

### Day 6 — Thu Jul 9
- [ ] liveness / readiness / startup probes — add to every service; watch what each does
- [ ] Resource requests/limits; see an OOMKill on purpose
- [ ] *(Daily Non-Negotiables)*

### Day 7 — Fri Jul 10
- [ ] Expose the app (NodePort / port-forward); run the Postman tests against K8s
- [ ] HPA (autoscaling) — load-test and watch pods scale
- [ ] *(Daily Non-Negotiables)*

### Day 8 — Sat Jul 11
- [ ] Buffer / catch-up day — finish anything unticked; clean up manifests
- [ ] Write the "K8s architecture" section of the README with a diagram
- [ ] *(Daily Non-Negotiables)*

### Day 9 — Sun Jul 12 *(lighter)*
- [ ] Tick **Week 1 milestone** 🎉; review the week; record a 5-min "walk me through my K8s setup"
- [ ] Deeper interview drill: 5 K8s scenario questions out loud
- [ ] *(Daily Non-Negotiables)*

---

# 📅 WEEK 2 — Mon Jul 13 → Sun Jul 19
**Theme:** K8s troubleshooting mastery (the live round) + start Helm. *Done: diagnose the 4 classic failures in <5 min; a basic Helm chart deploys the app.*

### Day 10 — Mon Jul 13
- [ ] Break-it lab: **CrashLoopBackOff** — cause it, diagnose it (`describe`→prev logs→exec), fix it
- [ ] Break-it lab: **ImagePullBackOff** — cause, diagnose, fix
- [ ] *(Daily Non-Negotiables)*

### Day 11 — Tue Jul 14
- [ ] Break-it lab: **failing readiness / service has no endpoints** — diagnose, fix
- [ ] Break-it lab: **OOMKilled / pending (unschedulable)** — diagnose, fix
- [ ] Write a "troubleshooting cheatsheet" in the README (this is live-round gold)
- [ ] *(Daily Non-Negotiables)*

### Day 12 — Wed Jul 15
- [ ] Concept: what Helm is + why (templating, releases) — hands-on `helm create`
- [ ] Start converting your manifests into a chart (templates + `values.yaml`)
- [ ] *(Daily Non-Negotiables)*

### Day 13 — Thu Jul 16
- [ ] Parameterize image/tag/env/replicas via `values.yaml`; `helm install` the stack
- [ ] *(Daily Non-Negotiables)*

### Day 14 — Fri Jul 17
- [ ] Buffer + interview drill (K8s + Helm "walk me through")
- [ ] *(Daily Non-Negotiables)*

### Day 15 — Sat Jul 18
- [ ] Catch-up; polish the chart; commit
- [ ] *(Daily Non-Negotiables)*

### Day 16 — Sun Jul 19 *(lighter)*
- [ ] Tick **Week 2 milestone** 🎉; weekly review + record a troubleshooting walkthrough
- [ ] *(Daily Non-Negotiables)*

---

# 📅 WEEK 3 — Mon Jul 20 → Sun Jul 26
**Theme:** Helm mastery + fill the empty Helm notes. *Done: one chart deploys dev/staging/prod; `helm rollback` reverts.*
> Daily tasks refined at week start. Skeleton:
- [ ] Day 17 (Mon) — `values-dev/staging/prod.yaml`; deploy each env
- [ ] Day 18 (Tue) — helpers/`_helpers.tpl`, named templates, `helm upgrade`
- [ ] Day 19 (Wed) — `helm rollback` demo; revision history; hooks
- [ ] Day 20 (Thu) — (optional) a Kustomize overlay for the Helm-vs-Kustomize interview point
- [ ] Day 21 (Fri) — **fill the empty Helm masterclass notes** from what you learned
- [ ] Day 22 (Sat) — buffer + interview drill (Helm vs Kustomize, values, rollback)
- [ ] Day 23 (Sun, lighter) — tick **Week 3 milestone** 🎉 + weekly review
- [ ] *(Daily Non-Negotiables every day)*

---

# 📅 WEEK 4 — Mon Jul 27 → Sun Aug 2
**Theme:** CI pipeline (GitHub Actions + Jenkinsfile) + fill CI/CD notes. *Done: a commit auto-builds→tests→scans→pushes a versioned image.*
> Skeleton (refined at week start):
- [ ] Day 24 (Mon) — GitHub Actions: checkout→build→unit tests on push
- [ ] Day 25 (Tue) — add lint + Trivy image scan + SonarCloud; fail the build on gate
- [ ] Day 26 (Wed) — build + push image to GHCR, tag by git SHA/semver
- [ ] Day 27 (Thu) — Jenkinsfile mirroring the same pipeline (your Whirlpool authenticity piece)
- [ ] Day 28 (Fri) — secrets in pipelines (GH secrets / Jenkins credentials); **fill CI/CD notes**
- [ ] Day 29 (Sat) — buffer + drill "walk me through your pipeline" + your Whirlpool CI STAR story
- [ ] Day 30 (Sun, lighter) — tick **Week 4 milestone** 🎉 + **polish resume** around project+Whirlpool
- [ ] *(Daily Non-Negotiables every day)*

---

# 📅 WEEK 5 — Mon Aug 3 → Sun Aug 9
**Theme:** GitOps (ArgoCD + Argo Rollouts) + START APPLYING. *Done: a git commit auto-deploys; canary auto-rolls-back on failure.*
> Skeleton:
- [ ] Day 31 (Mon) — install ArgoCD on kind; concept: Git as source of truth, self-heal/drift
- [ ] Day 32 (Tue) — ArgoCD Application watching your Helm chart repo → auto-sync
- [ ] Day 33 (Wed) — app-of-apps pattern; multi-env via ArgoCD
- [ ] Day 34 (Thu) — Argo Rollouts: canary + blue-green; automated rollback on bad metrics
- [ ] Day 35 (Fri) — **START JOB APPLICATIONS — apply to 10+ Dublin roles** (LinkedIn/IrishJobs/company sites)
- [ ] Day 36 (Sat) — buffer + drill GitOps + deploy-strategy trade-offs (canary vs blue-green vs rolling)
- [ ] Day 37 (Sun, lighter) — tick **Week 5 milestone** 🎉 + weekly review
- [ ] *(Daily Non-Negotiables every day)*

---

# 📅 WEEK 6 — Mon Aug 10 → Sun Aug 16
**Theme:** Terraform + real AWS EKS. *Done: `terraform apply` builds the cloud footprint, app live on EKS, `terraform destroy` cleans up.* ⚠️ **destroy every night to control cost.**
> Skeleton:
- [ ] Day 38 (Mon) — Terraform basics hands-on: providers, resources, state (S3 remote + lock)
- [ ] Day 39 (Tue) — module for VPC + networking
- [ ] Day 40 (Wed) — EKS cluster + node group + ECR via Terraform
- [ ] Day 41 (Thu) — push images to ECR; deploy app to EKS via Helm/ArgoCD
- [ ] Day 42 (Fri) — RDS (MySQL) + Secrets Manager; wire the app; **keep applying to jobs**
- [ ] Day 43 (Sat) — Terraform drift/`count` vs `for_each`/import drills; `destroy`
- [ ] Day 44 (Sun, lighter) — tick **Week 6 milestone** 🎉 + weekly review
- [ ] *(Daily Non-Negotiables every day)*

---

# 📅 WEEK 7 — Mon Aug 17 → Sun Aug 23
**Theme:** Observability + Security/DevSecOps. *Done: Grafana golden-signal dashboards + alerts; secrets externalized; scans gate the pipeline.*
> Skeleton:
- [ ] Day 45 (Mon) — Prometheus + instrument Spring services (Micrometer); scrape metrics
- [ ] Day 46 (Tue) — Grafana dashboards: the 4 golden signals; PromQL basics
- [ ] Day 47 (Wed) — Loki for logs + Alertmanager → webhook (mirrors Google Chat); 1 SLO + burn-rate alert
- [ ] Day 48 (Thu) — External Secrets Operator ← AWS Secrets Manager; remove all plaintext secrets
- [ ] Day 49 (Fri) — RBAC least-privilege + NetworkPolicies + non-root/read-only pods
- [ ] Day 50 (Sat) — buffer + drill observability + secrets + incident questions
- [ ] Day 51 (Sun, lighter) — tick **Week 7 milestone** 🎉 + weekly review
- [ ] *(Daily Non-Negotiables every day)*

---

# 📅 FINAL PUSH — Mon Aug 24 → Tue Aug 25
**Theme:** Capstone + mock interviews. *Done: portfolio reads like a senior engineer's; you can defend every choice.*

### Day 52 — Mon Aug 24
- [ ] Capstone: polish README end-to-end + architecture diagram + "what I learned / trade-offs" section
- [ ] Write one induced-incident + blameless-postmortem doc (STAR-ready war story)
- [ ] Full **mock interview round 1–2** (technical phone + live troubleshooting) out loud
- [ ] *(Daily Non-Negotiables)*

### Day 53 — Tue Aug 25 🏆
- [ ] Full **mock interview round 3–5** (system design + behavioral/STAR + your Whirlpool story)
- [ ] Final resume + LinkedIn polish; pin the project repo
- [ ] Tick the **Final milestone** 🎉🎉 — you're interview-ready. Keep applying + iterating.
- [ ] *(Daily Non-Negotiables)*

---

## 🧭 Rules that keep you honest
1. **Applications start Week 5 (Aug 3), not "when ready."** Interviews are practice; pipelines take weeks.
2. **Narrate out loud daily** — interviews are won by *talking through* thinking, not silent knowledge.
3. **CKA cert (optional parallel):** you have the notes — squeeze prep into Sundays; attempt ~Week 6 only if on track. Don't let it block the build.
4. **If a day slips, don't spiral** — use the Saturday buffer to recover. Consistency > perfection.
5. **Every phase → 2 follow-ups deep + tied to something built → STOP.**
