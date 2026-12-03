---
name: master-whirlpool-cicd-before-kt-session
description: "Sanket wants to master BOTH the Whirlpool CI (2 yrs real hands-on) and CD parts, framed by how Dublin interviews actually ask them"
metadata: 
  node_type: memory
  type: project
  originSessionId: 20373609-7af5-497a-8222-da8bac2f85f3
---

Sanket ([[user-sanket-devops-goal]]) wants to master **both parts** of his Whirlpool experience for Dublin interviews — not just CD:

**CI (2 years of ACTUAL hands-on — his strongest, most authentic ground):** KitchenAid M63 oven Android apps. Managed Linux build infra + Sunday Jenkins patching; GitHub Actions commit-trigger on KitchenAid repo → SonarQube → Jenkins CI on a pre-baked Android Docker agent → checkout → env setup → git tag generation → unit tests → lint → build → sign APKs → upload to BMS (AWS); then UI-test pipeline: pull APK → env → start emulator (separate server) → install → run UI tests → report; Google Chat scripts post per-stage status + summary to a stakeholder space. Real problems he can speak to: flaky Android emulator UI tests, Jenkins agent capacity/queueing, build-duration cuts (Gradle caching, parallel stages), signing-key security, patching windows, notification noise.

**CD (worked it; some pieces are "used-adjacent / would-implement" stretch):** detailed in `whirlpool_cd.docx` + `WHIRLPOOL_CANONICAL.md` — Jenkins declarative + Python automation, Maven multi-module + common-lib version gating, Docker→ECR (Service Catalog), Helm→EKS multi-account, Sonar/Veracode(SAST+SCA+DAST)/Wiz scans, K8s Gateway API + NGINX + NLB + Route53 + API Gateway + Lambda authorizers, MSK Kafka, KEDA/HPA, blue-green, helm rollback, AWS Secrets Manager, Datadog + Google Chat, IAM cross-account. ~50+ Java microservices (+ Python lambdas).

**Why:** (1) A KT session with a current Whirlpool colleague is coming — pre-mastering makes it smooth and lets him extract more. (2) He is **NOT yet aware of the TYPES of questions Dublin interviews ask** on this CI/CD experience — a key gap to close. Dublin will ask real scenario-based questions on BOTH parts.

**How to apply:** For each CI/CD topic, teach practical-first ([[teach-practical-first-then-explain]]), tie to hands-on on [[ecommerce-project-devops-learning-vehicle]] where the flow maps, and — critically — surface the **actual Dublin interview question TYPES** for that topic (scenario-based, "why did you choose X", "what broke and how did you fix it", "how would you scale/secure/roll back") with crisp model answers grounded in his real CI work. Aim for depth so he fields follow-ups even on pieces he didn't personally build. Be honest about which parts are authentic hands-on (CI) vs adjacent/story (some CD).
