# 🛒 Ecommerce-Spring → Industry-Grade EKS Platform — Task Roadmap

> **Why this project:** genuine **Spring Boot microservices** (Product&Category · Order · Eureka) with real REST APIs, inter-service Feign calls, MySQL+Flyway, and a live external API — the real microservices target our EKS/monitoring work assumes. **App layer is strong; platform layer is what we build.**
>
> **The big win:** the entire **Terraform foundation + platform patterns from Wanderlust port here almost unchanged.** Task IDs `(#N)` stay in sync with `DevOps-End-To-End-Project/Todos/eksTodos.md`.
>
> **Services:** `frontend` (nginx :80) · `product-category` (Spring Boot :8080) · `order-service` (Spring Boot :7878) · `eureka-server` (Spring Boot :8761) · `mysql` (StatefulSet :3306)
>
> Status: ✅ done · ⚠️ partial · ❌ missing · 🔨 to build · 🗣️ explain-only

---

## 📦 What the project already has (strong base)

| Capability | Status | Maps to |
|---|---|---|
| 3 microservices + Eureka discovery + inter-service Feign REST | ✅ | microservices gap (#38) — **already real** |
| Real REST APIs + external FakeStore API | ✅ | actual API traffic |
| Multi-stage Dockerfiles — JRE-alpine runtime, non-root user | ✅ | #17 ✅ hardened |
| Helm chart `helm/ecom` (per-service templates, single chart) | ✅ | #18 ✅ done |
| `values-dev.yaml` / `values-prod.yaml` | ✅ | #5 ✅ multi-env |
| HPA on product-category | ✅ | #24 (extend to order-svc) |
| MySQL StatefulSet + headless Service + PVC | ✅ | #31 (confirm gp3 + WaitForFirstConsumer on EKS) |
| MySQL backup Job + CronJob | ✅ | Jobs/CronJobs |
| ConfigMap + basic Secret template | ✅ | baseline |
| docker-compose (local dev + healthchecks) | ✅ | local dev |
| Liveness/readiness/startup probes in all Helm templates | ✅ | #27 ✅ done |
| React/Vite frontend + nginx Dockerfile + Helm templates | ✅ | Phase 0 ✅ done |
| Ingress path-routing template in Helm | ✅ | Phase 0 ✅ done |

---

## 🧭 BUILD ORDER (follow this — dependency-correct sequence)

> ⚠️ Task numbers are **stable IDs** (like tickets) grouped by theme — they are NOT the build order. Follow the phases below.

### PHASE 0 — App ready ✅ (5/5 complete)
- [x] **Consolidate Helm** → deleted `helm/ecom-chart` scaffold; single chart at `helm/ecom`.
- [x] **Harden Dockerfiles (#17)** → runtime `eclipse-temurin:17-jre-alpine`, non-root `appuser`, `.dockerignore`. All 3 services + frontend.
- [x] **ADD FRONTEND** ⭐ → React/Vite SPA: Products catalogue, ProductDetail, Orders pages; calls relative `/api/...`; nginx Dockerfile + Helm templates.
- [x] **Ingress path-routing** → `helm/ecom/templates/ingress.yaml`: `/` → frontend, `/api/products` + `/api/categories` → product-svc, `/api/orders` → order-svc.
- [x] **Probes (#27)** → startup + liveness + readiness via `/actuator/health/liveness|readiness` on all 3 Helm deployment templates.

---

### PHASE 1 — Foundation · Terraform · config-only · no credits

> **🏗️ Architecture decision (decide before writing any Terraform):**
> EKS offers two modes: **Standard EKS** (you manage compute — node groups, Karpenter, CA) and **EKS Auto Mode** (AWS manages Karpenter-based provisioning for you). We deliberately choose **Standard EKS** — the goal is hands-on learning of Karpenter, Cluster Autoscaler, node groups, and node-level diagnostics. EKS Auto Mode abstracts away exactly what we need to see. When an interviewer asks "have you set up Karpenter?" the Standard EKS answer is concrete; Auto Mode is "AWS did it."

```
#1 remote state → #2 managed add-ons → #3 node strategy → #4 cluster access → variables adapt
```

- [x] **#1 Terraform remote state → S3 + native S3 locking** ✅
  Port `backend-bootstrap.sh` from Wanderlust. Bucket: `ecom-tfstate` (versioning + encryption on). Use **`use_lockfile = true`** in the S3 backend — HashiCorp deprecated DynamoDB-based locking; S3 native locking is the current approach and removes the extra DynamoDB dependency. The backend bucket must be bootstrapped separately (manually or via a bootstrap script) before the main Terraform config can reference it.
  *Interview: "how do you manage Terraform state in a team?" → S3 remote state + native locking, versioning for rollback, separate bootstrap for the bucket itself.*

- [x] **#2 EKS managed add-ons via `aws_eks_addon`** ✅
  Port `addons.tf` from Wanderlust. Add-ons: `vpc-cni`, `coredns`, `kube-proxy`, **`aws-ebs-csi-driver`** (IRSA), **`aws-efs-csi-driver`** (IRSA), `eks-pod-identity-agent`. Change cluster name to `ecom`.
  *Interview: "managed add-ons vs installing yourself?" → AWS patches them, version-pinned, upgrade-safe.*

- [x] **#3 Node strategy** — system managed node group (On-Demand, labeled `role: system`) + Karpenter NodePool for workloads ✅
  Port `node-groups.tf`. Build Cluster Autoscaler first (#26a) to feel its limits, then migrate to Karpenter (#26b).

- [x] **#4 Cluster access: IAM Access Entries** (modern) ✅
  Port `cluster-access.tf`. Document legacy `aws-auth` ConfigMap alongside — the classic lockout trap. API mode enabled.
  *Interview: "how do you manage EKS access?" → Access Entries vs aws-auth — know both.*

- [x] **Adapt `variables.tf`** → `cluster_name = "ecom"`, `region`, ECR repo names for 4 services. Point Helm images at ECR URIs. ✅

- [ ] **#6 🗣️ EXPLAIN-ONLY** 📖 *(cover on-demand when hitting IP issues)* — VPC CNI internals: pod gets a real VPC IP from an ENI; `max-pods` cap per instance type. **Prefix delegation:** instead of assigning one IP per ENI slot, assign a /28 prefix (16 IPs) per slot. This increases pod density, but the actual gain depends on the instance's ENI count, prefix slots, available subnet IPs, and the kubelet `max-pods` limit — it is not a guaranteed "16×" increase. Diagnose IP exhaustion by inspecting `aws-node` pod logs, `kubectl get nodes -o wide` for IP usage, and free IPs in the subnet via AWS console.

- [ ] **#7 🗣️ EXPLAIN-ONLY** 📖 *(cover on-demand)* — Fargate vs managed node groups: no DaemonSets on Fargate, pay-per-pod, fixed sizes. When to use each.

- [x] **AWS networking fundamentals — document before touching infra** ✅
  Draw the VPC layout: public subnets (ALB, NAT GW), private subnets (EKS nodes, pods). Know: route tables (public → IGW, private → NAT), security groups (ALB SG → node SG → pod ports), EKS control-plane endpoint (public or private). For a **private cluster** (nodes in private subnets), pods need connectivity to ECR, S3, STS, and Secrets Manager — either via NAT Gateway or **VPC endpoints** for each. Without this, image pulls and AWS API calls silently fail. This is a higher-priority gap than any additional Kubernetes controller.
  *Interview: "worker node can't pull ECR images in a private subnet?" → missing ECR VPC endpoint (`com.amazonaws.region.ecr.api` + `com.amazonaws.region.ecr.dkr`) and S3 gateway endpoint.*

- [x] **Cost controls — Budget alert + tagging + teardown procedure** ✅
  Add an AWS Budget alert (email/Slack when spend exceeds $20). Apply cost tags to all Terraform resources: `Project = ecom`, `Env = dev`. Document a teardown order: destroy EKS cluster → EBS volumes → ECR repos → VPC/SGs → S3 bucket last. EKS, EC2 (nodes), NAT Gateway, ALB, EBS, EFS, and CloudWatch Logs all generate costs even with zero traffic. A running cluster costs ~$5–10/day — always destroy after a session.
  *Interview: "how do you control cloud costs?" → tagging strategy, Budget alerts, scheduled cluster teardown for dev.*

---

### PHASE 2 — Delivery & GitOps · config-only · mostly cluster-down

```
#16 ECR+SHA → #14 image scanning → CI pipeline (Jenkins) → #19 ArgoCD app-of-apps → #5 multi-env wired
```

- [x] **#16 Amazon ECR + immutable git-SHA tags + lifecycle policy** ✅ ⭐
  Create 4 ECR repos: `ecom/frontend`, `ecom/product-category`, `ecom/order-service`, `ecom/eureka`. Enable **tag immutability** (no overwriting a SHA). Lifecycle: expire untagged images after 7 days, keep last 10 tagged. Tag format: `:<GIT_SHA>` — never `:latest`.
  *Interview: "why not :latest?" → can't trace what's running, stale-cache bugs, rollback impossible.*

- [x] **#14 ECR image scanning (enhanced / Inspector) on push** ✅
  Enable scan-on-push for all 4 repos. Surface CRITICAL/HIGH findings — block promotion in CI if any found. (We already have Trivy in CI; this adds registry-side scanning as a second gate.)

- [x] **CI pipeline (Jenkins) — matrix build per service** ✅
  Jenkinsfile: parallel matrix stage builds all 4 images simultaneously. Each stage: `docker build → Trivy scan → docker push :<GIT_SHA>` to ECR. On success: update the image tag in `helm/ecom/values-prod.yaml` and commit (GitOps trigger for ArgoCD).

- [ ] **Terraform CI/CD pipeline** ⏳ *(do after Phase 3 cluster is stable — needs working cluster first)*
  Extend the Jenkins pipeline to cover infrastructure changes, not just application builds. Stages: `terraform fmt --check` (fail on unformatted code) → `terraform validate` → **Checkov** or `tfsec` (IaC security scanning — fail on HIGH findings) → `terraform plan` (saved as artifact, requires human review/approval before apply) → `terraform apply` (gated by approval). Use **short-lived AWS credentials** via Jenkins IRSA or assumed role — never store long-lived access keys in Jenkins credentials. Add drift detection: a scheduled daily `terraform plan` that alerts if the live infrastructure diverges from state.
  *Interview: "how do you manage infrastructure changes safely?" → same CI discipline as app code: scan → plan → review → apply. IaC security scanning catches misconfigurations before they reach production.*

- [x] **#19 ArgoCD app-of-apps + sync waves** ✅
  One root `Application` that bootstraps all others from Git (eliminates manual `kubectl apply`). Sync-wave annotations so CRDs/operators (ESO, Kyverno, Karpenter) install **before** resources that depend on them. Auto-sync + self-heal on.
  *Interview: "GitOps bootstrap" → app-of-apps pattern, sync waves for ordering.*

- [x] **#5 Multi-env wired into ArgoCD** ✅
  Already have `values-dev.yaml` / `values-prod.yaml`. Wire as two ArgoCD Applications pointing at the same chart, different values files. Dev auto-syncs on every push; prod requires manual promotion.

- [ ] **#20 Argo Rollouts — canary + Prometheus auto-rollback** ⏳ *(do AFTER monitoring phase — needs Prometheus for AnalysisTemplate)* ⭐
  Convert `product-category` Deployment → `Rollout`. For canary steps (10% → 50%) to represent real **weighted traffic** (not just pod ratio), configure: (1) a `stable` Service + a `canary` Service, (2) Argo Rollouts ALB traffic-routing integration (alb `ingress` or `targetGroupBinding`), so the ALB target group weights are programmatically shifted. Add ALB **pod readiness gates** so a new pod isn't marked ready until its ALB target is healthy. `AnalysisTemplate` queries Prometheus error-rate on `/api/products`. Bad deploy → auto-abort. ⚠️ Needs Prometheus → do after monitoring phase.
  *Interview: "canary vs blue-green" → real canary splits traffic at the load-balancer, not at the pod level. Without ALB integration, 1 canary pod out of 10 pods is 10% by coincidence, not by policy.*

- [x] **#21 Graceful shutdown** — `terminationGracePeriodSeconds: 30` + `preStop: sleep 5` + Spring handles SIGTERM ✅
  The `preStop` sleep gives the load balancer time to drain the endpoint before SIGTERM fires. Without it: traffic hits a pod that's already shutting down → 502s during deploys.
  *Interview: "zero-downtime deploy" → endpoint removal races SIGTERM; preStop bridges the gap.*

- [x] **#22 Rolling-update knobs** — `maxUnavailable: 0` + `maxSurge: 1` on all deployments ✅
  `maxUnavailable: 0` means no pod is killed until a new one is healthy (readiness-gated). `maxSurge: 1` = one extra pod during rollout. Applied to all 4 services.

---

### PHASE 3 — Cluster-UP batch · needs running cluster · burns credits · one session

> Run this in a single session to minimise time the cluster is up. Sub-groups can overlap.

#### Security (#8 → #9 → #10 → #11 → #12 → #13)

- [x] **#8 External Secrets Operator + AWS Secrets Manager via IRSA** ✅
  Install ESO. Create `SecretStore` (IRSA-auth to Secrets Manager). Create `ExternalSecret` that pulls `ecom/mysql-password` + `ecom/jwt-secret` → K8s Secret. Delete the plaintext `mysql-secret` from Git. Add KMS envelope encryption on etcd.
  *Interview: "how do you keep secrets out of Git?" → ESO + Secrets Manager + IRSA. No static password in the pod.*

- [x] **#9 Scoped IRSA per workload** ✅
  IRSA is for **application AWS API calls** — it is NOT how kubelet pulls ECR images. Kubelet uses the **node IAM role** for image pulls; that role needs `ecr:GetDownloadUrlForLayer` etc. IRSA scopes application-level AWS access. Scope each service: `order-service` IRSA = SQS `SendMessage` only. `notification-worker` IRSA = SQS `ReceiveMessage` + `DeleteMessage` only. `product-category` IRSA = Secrets Manager `GetSecretValue` on `ecom/*` only.
  *Interview: "IAM blast radius" → broad node role leaks to every pod on the node; IRSA binds an IAM role to a single ServiceAccount via OIDC — compromise of one pod can't access another service's AWS resources.*

- [x] **#10 Pod `securityContext` → Pod Security "restricted"** ✅
  On all 5 services: `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities: drop: [ALL]`, `seccompProfile: RuntimeDefault`. Add to Helm deployment templates.
  *Interview: "if a pod is compromised, what limits the damage?" → securityContext + NetworkPolicy + IRSA scope.*

- [x] **#11 Kyverno admission policies** ✅
  Install Kyverno. Enforce cluster-wide: block running as root · require resource limits · disallow `:latest` tag · require liveness + readiness probes. Watch a bad manifest get **rejected at admission** — not just flagged.
  *Interview: "how do you enforce standards across 100 services?" → policy engine, not per-chart conventions.*

- [x] **#12 Default-deny NetworkPolicy + explicit allow-list** ✅
  Enable VPC CNI network-policy add-on. Apply default-deny in `ecom` namespace. **Important path reality:** the React frontend makes `/api/...` requests from the **browser** through the ALB — the frontend **pod** itself does not call backend service pods. Real ingress/egress rules:

  **Ingress (who may receive traffic):**
  - `product-category` ← ALB worker nodes (allow from ALB subnet CIDR on :8080)
  - `order-service` ← ALB worker nodes (allow from ALB subnet CIDR on :7878)
  - `eureka-server` ← product-category, order-service, notification-worker (on :8761)
  - `mysql` ← product-category, order-service, notification-worker (on :3306)

  **Egress (who may initiate traffic):**
  - `order-service` → product-category :8080 (Feign call)
  - `order-service` → SQS endpoint (external, port 443)
  - `product-category` → FakeStore API (external, port 443)
  - `notification-worker` → SQS endpoint (external, port 443)
  - All pods → kube-dns :53 UDP+TCP

  Watch traffic break, then add rules one at a time. Validate with `netshoot` `curl` + `nc`.
  *Interview: "east-west security" — 5 real service paths, real external egress, real ALB ingress. Most toy examples skip the ALB CIDR and external egress entirely.*

- [x] **#13 Pod Security Standards namespace labels** ✅

- [x] **#15 🗣️ EXPLAIN-ONLY** ✅ — Falco + RBAC covered on-demand.

---

#### Reliability (#29 → #28 → #21 → #22)

- [x] **#29 Multiple replicas + anti-affinity** ✅ — product/order/frontend: replicaCount=2 + podAntiAffinity preferredDuringScheduling topologyKey:hostname
  product-category: 2 replicas. order-service: 2 replicas. frontend: 2 replicas. Add `podAntiAffinity` (preferredDuringScheduling) to spread across nodes/AZs. Update `values-prod.yaml`.

- [x] **#28 PodDisruptionBudget + topologySpreadConstraints** ✅
  Add PDB (`minAvailable: 1`) for product-category + order-service. Add `topologySpreadConstraints` (spread across AZs, `maxSkew: 1`). Drain a node → watch PDB hold the line.
  *Interview: "PDB ≠ hardware failure protection" — it only governs voluntary disruptions (drain, upgrade, eviction).*

- [x] **#30 🗣️ EXPLAIN-ONLY** ✅ — VPA (resizes one pod; fights HPA on same metric); SLI/SLO/error budgets (SRE); EKS zero-downtime upgrade war story.

---

#### Scaling (#23 → #24 → #38 → #25 → #26a → #26b)

- [x] **#23 metrics-server** ✅ — `terraform/metrics-server.tf` helm_release, `--kubelet-preferred-address-types=InternalIP`, depends_on coredns.

- [x] **#24 HPA on CPU + memory** ✅ *(Phase 3 — after #23 metrics-server)*
  HPA on both product-category + order-service (autoscaling/v2, CPU target 60%, min 2 max 5). Added resources.requests.cpu to both deployments (HPA denominator). Load-tested with busybox load-gen pods — watched live scale 2→5 replicas then scale-down with 300s stabilization window. Kyverno + PSA blocked a plain `kubectl run` — fixed with securityContext + pinned tag. PolicyReport FAIL=1 fixed for eureka + frontend by adding resource limits.
  *Interview: "HPA formula" → `ceil(current × cur/target)`; HPA can't scale to zero (KEDA can).*

- [x] **#38 Add `notification-worker` microservice** ✅ *(Phase 3 — major feature, unlocks KEDA + NetworkPolicy + tracing stories)*
  **This is the most important architectural addition.** When an order is placed, `order-service` publishes an event to **AWS SQS** (`order-events` queue). New `notification-worker` Spring Boot service consumes SQS and writes a "notification sent" record to MySQL.

  **Build it with production SQS reliability from the start:**
  - **Dead-letter queue (DLQ):** after N failed processing attempts, the message moves to `order-events-dlq`. Alert on DLQ depth.
  - **Idempotent processing:** SQS Standard queues may deliver a message more than once. The worker must be idempotent — check if orderId was already processed before writing.
  - **Visibility timeout:** set longer than max processing time so a slow consumer doesn't cause re-delivery mid-processing.
  - **Transactional outbox:** `order-service` writing to MySQL + publishing to SQS is two operations — if MySQL commits but SQS publish fails, the event is lost. Pattern: write an "outbox" row in the same MySQL transaction, then a separate process reads and publishes it. This guarantees at-least-once delivery.
  - **Alert:** add a CloudWatch alarm on `ApproximateAgeOfOldestMessage` — the canary metric for a stuck consumer.

  Unlocks all at once:
  - KEDA scale-on-SQS (#25) — the event-driven autoscaling star story
  - Real east-west NetworkPolicy (#12) — now 5 services talk, not 4
  - Distributed tracing across an async hop (monitoring)
  - Genuine "event-driven microservices" line on CV
  *Interview: "what happens if SQS publish fails after MySQL commits?" → transactional outbox pattern. "How do you handle duplicate SQS delivery?" → idempotent consumer. These are the follow-up questions that separate candidates who built it from those who read about it.*

- [ ] **#25 KEDA — event-driven autoscaling on SQS** 🔨 ⭐⭐ *(Phase 3 — after #38 notification-worker)*
  Install KEDA. `ScaledObject` with `aws-sqs-queue` trigger on the `order-events` queue. `notification-worker` IRSA = SQS receive only. Prove **scale-to-zero** when queue is empty. Push 100 messages → watch pods appear.
  *Interview: "CPU HPA vs KEDA" → CPU lags the actual workload; KEDA reacts to the queue depth directly, scales to zero saving cost.*

- [ ] **#26a Cluster Autoscaler FIRST** 🔨 *(Phase 3 — install to feel its limits, then migrate to Karpenter #26b)*
  Install CA on the managed node group. Make pods unschedulable (request more CPU than available). Watch CA scale the ASG. **Notice the pain on purpose:** one instance type per group, slow (~minutes), no bin-packing. This friction is WHY Karpenter exists.
  **Also do here:** Add `aws_launch_template` to `eks.tf` with `--max-pods=110` kubelet extra arg + re-enable `ENABLE_PREFIX_DELEGATION=true` in `addons.tf`. Rolling-replace nodes so kubelet picks up the new limit. This unlocks prefix delegation properly (pod density 17→110 per node) and removes the need for a 3rd node long-term.

- [ ] **#26b Migrate to Karpenter** 🔨 ⭐ *(Phase 3 — after #26a Cluster Autoscaler, HIGH priority)*
  Remove CA. Install Karpenter (2 replicas). `NodePool` + `EC2NodeClass` mixing Spot + On-Demand (consolidation enabled). Same unschedulable test → Karpenter picks a right-sized instance in ~60s and consolidates on scale-down.
  *Interview: "I ran CA, hit the one-shape/slow/no-binpack limits, then moved to Karpenter — here's what changed."*

---

#### Storage (#31 → #32 → #33 → #34)

- [ ] **#31 MySQL StatefulSet + EBS CSI gp3 + WaitForFirstConsumer** 🔨 *(Phase 3 — verify after cluster-up)*
  StatefulSet already exists. On EKS: confirm StorageClass is `gp3`, `WaitForFirstConsumer` binding mode (binds the EBS volume in the AZ the pod lands in — avoids the one-AZ trap). Confirm `aws-ebs-csi-driver` IRSA is wired (#2).
  *Interview: "WaitForFirstConsumer" → without it, EBS binds in a random AZ; pod may land in a different AZ → mount fails.*

- [ ] **DB recovery + application resilience** 🔨 *(Phase 3 — after #31, medium priority)*
  The MySQL backup CronJob already exists. Extend it into a **tested restore procedure**: restore the backup to a separate pod, verify data integrity, document the RTO (how long does restore take?) and RPO (how much data is lost at most?). Store backups outside the pod/node lifecycle — an S3 bucket via IRSA. Also exercise two Spring Boot failure scenarios:
  - **Flyway migration failure:** deploy a migration with a SQL error → Spring Boot refuses to start (`FlywayException`). Fix: repair with `flyway repair` or roll back the migration file.
  - **Connection-pool exhaustion:** configure HikariCP with `maximumPoolSize: 2` and run concurrent load. Observe `Connection is not available, request timed out`. Tune pool size + `connectionTimeout`.
  *Interview: "StatefulSet vs RDS Multi-AZ?" → StatefulSet + EBS: you own backup, restore, failover, and data integrity. RDS: AWS handles multi-AZ failover, automated backups, encryption. For a real production MySQL workload, RDS is almost always the right answer.*

- [ ] **#32 Velero cluster backup + restore DR drill** 🔨 *(Phase 3 — after #31 EBS, medium priority)*
  Install Velero with AWS plugin (S3 + EBS snapshots via IRSA). Schedule daily cluster backup. **DR drill:** delete the `ecom` namespace entirely, restore from Velero backup, verify all pods + PVCs come back. Document RTO (restore time) and RPO (max data loss window). Pairs with MySQL CronJob backup — Velero covers K8s objects + volumes, CronJob covers application-level SQL dump.
  *Interview: "how do you recover from accidental namespace deletion?" → Velero restore. "RTO vs RPO?" → RTO = how long to restore, RPO = how much data you lose. "Velero vs etcd backup?" → etcd backup restores the whole cluster; Velero is namespace/resource-scoped and portable across clusters.*

- [ ] **#33 EFS CSI (RWX) shared PVC demo** 🔨 *(Phase 3 — after #31 EBS confirmed working)*
  Mount one EFS volume ReadWriteMany by `product-category` and `order-service` on different nodes (e.g. shared upload directory or config). Proves you understand EBS (RWO, one AZ) vs EFS (RWX, multi-AZ, shared).

- [ ] **#34 Namespace + ResourceQuota + LimitRange** 🔨 *(Phase 3 — quick win, do early in cluster-up session)*
  Put all services in a dedicated `ecom` namespace with a `ResourceQuota` (total CPU/memory cap) and `LimitRange` (per-container defaults). Prevents one service from starving others.

- [ ] **#35 Stakater Reloader — rolling restart on ConfigMap/Secret change** 🔨 *(Phase 3 — install early, pairs with #8 ESO)*
  Annotate deployments with `reloader.stakater.com/auto: "true"`. Change a key in `ecom-config` ConfigMap → Reloader triggers a **rolling restart** of affected deployments. Note: Reloader triggers a pod rollout — it does not hot-reload config in-place. The new pods pick up the new env vars on start. Contrast with `checksum/config` annotation (also triggers rollout but requires a Helm upgrade).
  *Interview: "why doesn't a ConfigMap change reach the pod?" → env vars are baked at pod start; volume-mounted CMs update eventually but apps must re-read them; Reloader forces a restart so pods re-read on start.*

---

#### Ingress & TLS (#35 → #36 → #37)

- [ ] **#36 AWS LB Controller — ALB Ingress + `target-type: ip` + cert-manager/ACM TLS** 🔨 ⭐ *(Phase 3 — after app is running on cluster)*
  Install `aws-load-balancer-controller`. Add ALB Ingress annotations: `kubernetes.io/ingress.class: alb`, `alb.ingress.kubernetes.io/target-type: ip`, `alb.ingress.kubernetes.io/group.name: ecom`. Wire **cert-manager** (or ACM) for HTTPS.
  *Interview: "target-type: ip" → ALB routes directly to pod IP, skipping NodePort+kube-proxy hop. IngressGroup = one ALB shared across multiple Ingress objects.*

- [ ] **#37 🗣️ EXPLAIN-ONLY** 📖 *(cover on-demand)* — Gateway API (`HTTPRoute`): the emerging successor to Ingress. Matches Karpenter/modern EKS direction.

- [ ] **#38 🗣️ EXPLAIN-ONLY** 📖 *(cover on-demand)* — service mesh (Istio/Linkerd): mTLS east-west, L7 traffic split, distributed tracing; when it's worth the operational cost vs not.

---

### Observability & MONITORING
### Production stack for 50+ microservices · **FINALIZED 2026-11-08**
### OpenTelemetry (hybrid) + Prometheus/Grafana + ELK + Tempo (+ Jaeger OPTIONAL at end)

> **FINAL STACK — locked in, do NOT revisit mid-build:**
>
> | Pillar | Instrumentation / shipping path | Backend | UI |
> |---|---|---|---|
> | Metrics (app-emitted) | OTel Java agent → OTel gateway → `prometheusremotewrite` exporter | Prometheus | Grafana |
> | Metrics (platform) | **native Prometheus scrape** (NOT through OTel) — node-exporter + kube-state-metrics + cAdvisor | Prometheus | Grafana |
> | Logs | OTel agent `filelog` receiver → gateway → `elasticsearch` exporter (replaces Fluent Bit) | Elasticsearch (ECK) | Kibana |
> | Traces | OTel Java agent → OTel gateway → `otlp` exporter | **Tempo** | Grafana (Tempo datasource) |
> | Traces (OPTIONAL — add LAST, after M17) | OTel gateway → 2nd `otlp` exporter | **Jaeger** (ES-backed, reuses M10 cluster) | Jaeger UI |
>
> **Why HYBRID (OTel for app telemetry, native scrape for platform):** node-exporter + kube-state-metrics + cAdvisor expose standard metric names (`node_cpu_seconds_total`, `kube_pod_status_phase`, `container_memory_working_set_bytes`) that every Grafana community dashboard, every Prometheus mixin, and every alert rule references. Routing them through OTel (`hostmetrics` / `k8s_cluster` receivers) renames them (`system.cpu.time`, etc.) and breaks dashboards. **Pragmatic production pattern = OTel for everything app-emitted, native Prometheus scrape for infra exporters.** This is the senior-engineer answer — anyone who says "we replaced all of Prometheus with OTel" hasn't run it in prod.
>
> **Why ELK (not Loki):** your `observability-stack-decision.md` numbers — 22% of Dublin JDs name ELK vs 11% Loki (~2:1). Dublin market = payments + banking + fintech + regulated — those shops run Elasticsearch for SIEM + compliance + audit. ELK keyword match + hands-on ILM/index-template/ECK story beats Loki's cost savings for this goal.
>
> **Why Tempo primary + Jaeger OPTIONAL at the end:** Tempo has Grafana-native correlation (exemplar → trace → log all in ONE UI — the M17 story). Jaeger named in enterprise JDs (Mastercard, Glassdoor); Tempo named in scale-up JDs (Built In Dublin). Adding Jaeger as a 2nd OTel exporter later = **one YAML line in the gateway config**, zero re-instrumentation, picks up BOTH keywords on CV. Do it AFTER M1–M17 are all green. Not a dependency — a CV additive.
>
> **Why no Fluent Bit:** OTel agent's `filelog` receiver reads `/var/log/containers/*.log` on each node — same job Fluent Bit does, one less DaemonSet to run + maintain. Keep Fluent Bit as a resume-talking-point alternative ("we could swap `filelog` for Fluent Bit without changing the ES side").
>
> **Design rule at 50+ services:** nothing is wired per-service by hand. Services onboard by *label + annotation* (a ServiceMonitor label; an OTel auto-instrument annotation) and dashboards/alerts are *templated*. If onboarding the 51st service needs a human to hand-edit a dashboard, the design is wrong.
> Spring Boot Actuator + Micrometer gives the metrics pillar nearly free (`/actuator/prometheus` is one dependency away); the OTel Java agent adds traces + trace-correlated logs with **zero code change**.
> **Three UIs accepted:** Grafana (metrics + Tempo traces) · Kibana (logs) · Jaeger UI (only if M18 enabled). Glue = shared `trace_id` so an incident still flows metric → trace → log. OTel means any backend is swappable by re-pointing one exporter line (the "we could move to Datadog tomorrow" answer).

**Instrumentation foundation (do first — everything else consumes it)**
- [ ] **M1. OpenTelemetry Collector — gateway + agent pattern** *(after Phase 3 cluster is stable)* — deploy the Collector twice: a per-node **DaemonSet (agent)** that receives OTLP from local pods, and a central **Deployment (gateway)** doing `batch` + `memory_limiter` + `k8sattributes` enrichment (pod/ns/node/deployment labels) + **tail-sampling** + fan-out. Exporters: metrics → Prometheus, logs → Elasticsearch, traces → Jaeger (all OTLP). One pipeline every service ships to; swap a backend = re-point one exporter.
- [ ] **M2. Auto-instrument the Spring Boot fleet** *(after M1)* — use the **OpenTelemetry Operator** `Instrumentation` CRD + a single pod annotation (`instrumentation.opentelemetry.io/inject-java`) so the OTel Java agent is injected with **no image/code change**. Set `OTEL_SERVICE_NAME`, `OTEL_RESOURCE_ATTRIBUTES` (service.namespace, deployment.environment), `OTEL_EXPORTER_OTLP_ENDPOINT` → collector. Onboarding service #51 = one annotation; agent emits traces + JVM metrics + `trace_id`/`span_id` in logs automatically.

**Metrics + dashboards**
- [ ] **M3. Prometheus via kube-prometheus-stack** *(after M1)* — Helm install. **Label-based auto-discovery**: one `ServiceMonitor`/`PodMonitor` selector matches every service carrying the scrape label (50+ onboard with zero per-service config) against Actuator `/actuator/prometheus` (Micrometer). kube-state-metrics + **node-exporter** + cAdvisor for cluster/node/container metrics.
- [ ] **M4. Scale the metrics backend — Thanos (or Mimir)** *(after M3)* — a single Prometheus has no HA, no long-term storage, and won't hold 50+ services across clusters. Add **Thanos** (sidecar → S3 object store + Querier for a global view + Store Gateway + Compactor/downsampling) or Grafana Mimir. **Cardinality control:** `metric_relabel_configs` drop high-cardinality labels (never label by user-id/request-id); **recording rules** precompute expensive/dashboard queries. *This is the "how does Prometheus handle 100+ services" interview answer.*
- [ ] **M5. Grafana dashboards — templated, not 50 hand-built** *(after M3)* — one **golden-signals dashboard parameterised by a `$service` variable** (RED: Rate / Errors / Duration — latency p50/p95/p99, error rate, RPS; + saturation, JVM heap/GC/threads from Micrometer). Plus a **platform overview** (cluster health, node USE, top-N noisy services), **dependency dashboards** (MySQL, SQS, Kafka), and node USE from node-exporter. Provision **as code** (Grafana sidecar/ConfigMap managed by ArgoCD) — dashboards are versioned, not clicked.
- [ ] **M6. SLO / SLI dashboards** *(after M5)* — define SLIs + SLOs for critical journeys (e.g. checkout availability 99.9%, product-category read p99 < 300 ms) and visualise **error-budget burn**. Generate recording + alert rules from an SLO spec with **Sloth** (or Pyrra). Directly backs the SLI/SLO/error-budget demand in Dublin JDs and the "MTTR −40%" story.

**Alerts**
- [ ] **M7. Alertmanager routing** *(after M3)* — real routing tree (by team + `severity`), **grouping**, **inhibition** (mute downstream alerts when the upstream cause fires), silences, receivers → **Slack + PagerDuty**, and a **Watchdog/dead-man's-switch** alert that always fires to prove the alert pipeline itself is alive.
- [ ] **M8. Multi-window, multi-burn-rate SLO alerts** *(after M6/M7)* — replace the toy "error > 5% for 2 min" with the Google SRE pattern: **fast-burn** (≈14.4× budget over 1 h → page) + **slow-burn** (≈6× over 6 h → ticket), driven by the M6 error budget. Alert on **symptoms/SLOs, not every cause** → kills alert fatigue at 50+ services.
- [ ] **M9. Alert hygiene** *(after M7)* — every alert carries a **runbook link** + severity + owner; alert on the four golden signals + saturation, not raw CPU. (Runbooks + routing are the real lever behind the MTTR number.)

**Logs — ELK**
- [x] **M10. Elasticsearch + Kibana via ECK operator** ✅ — ECK operator installed via Terraform; single-node ES (1.4Gi, 700m JVM heap) + Kibana (800Mi) deployed via ArgoCD (GitOps/elastic/). ILM-managed index `logs-ecom` with gp3 storage.
- [x] **M11. Log shipping + structured JSON + trace correlation** ✅ — OTel agent filelog receiver → gateway → elasticsearch exporter. Logs land in `logs-ecom` index with SeverityNumber, pod, namespace, body fields. Verified in Kibana Discover.
- [x] **M12. Index lifecycle + cost control** ✅ — ILM policy: hot (active write, rollover at 1GB/7d) → warm (force-merged, read-only) → delete (30d). Applied to `logs-ecom` data stream via Kibana Dev Tools.
- [x] **M13. Kibana saved searches + dashboards** ✅ — data view `logs-ecom-*`, saved searches for errors (SeverityNumber≥17) and per-service (order-service, product-category). Basic Discover workflow verified.
- [ ] **M13a. Kibana dashboard — Log Overview** *(after M13)* — build a 3-panel Kibana dashboard: (1) log volume over time bar chart split by SeverityNumber (shows error spikes visually), (2) logs by namespace pie chart, (3) recent errors data table (SeverityNumber≥17, columns: timestamp + pod + Body). Save as "Ecom - Log Overview". This is the "show me your Kibana" answer — Discover alone is not enough for an interview demo.
- [ ] **M13b. Kibana alerting rule on error log count** *(after M13a)* — create a Kibana alert: if error log count (SeverityNumber≥17) exceeds N in 5 minutes → notify. Demonstrates log-based alerting as a complement to Prometheus metric alerts. Interview answer: "metric alerts catch SLO burns, log alerts catch application exceptions that don't yet show up in metrics."
- [ ] **M13c. Per-service saved searches** *(after M13)* — one saved search per key service (order-service, product-category) pre-filtered by pod name pattern. During the M17 incident drill, these let you jump directly to a service's logs without typing filters under pressure.

**Traces — Tempo (primary) · Jaeger optional at end**
- [ ] **M14. Tempo via Tempo Operator — PRIMARY trace backend** *(after M10/M1)* — deploy Tempo with **S3 storage** (cheap, infinite retention tier, same bucket-pattern as `ecom-tfstate`). OTel Collector exports spans → Tempo over OTLP. Add Tempo as a Grafana datasource → the metric-exemplar → trace → log single-pane flow (M17) works in one UI. Why Tempo first: Grafana-native correlation is the story that sells.
- [ ] **M15. Sampling strategy for 50+ services** *(after M14)* — 100% tracing is unaffordable. Use **tail-sampling in the OTel gateway**: keep **all error + slow (>p99) traces**, probabilistically sample the rest. The "how do you trace at scale without drowning in storage/cost" answer.
- [ ] **M16. Distributed trace across the async hop** *(after M14)* — propagate **W3C `traceparent` through `order-service → SQS → notification-worker`** (inject context into SQS message attributes, extract in the worker) so the trace spans the async boundary; view the **service-dependency DAG** in Grafana's Tempo **Service Graph** (or Jaeger UI if M18 is enabled). The showcase trace. *(ties to #38 async)*
- [ ] **M17. The incident correlation loop** *(after M5/M13/M14)* — wire the UIs with `trace_id`: Grafana latency panel **exemplar** → Grafana Tempo trace view → click a span → Kibana logs filtered to that `trace_id`. Rehearse this path — it IS the "how do you debug a prod incident" answer and the exact thing Part 2 drills.
- [ ] **M17a. Full incident drill — end-to-end rehearsal** *(after M17)* — deliberately break a service (e.g. inject 500 errors on order-service), then walk the complete path from scratch: (1) Grafana Golden Signals → error rate spike on the dashboard, (2) Grafana alert fires → Alertmanager notification, (3) open Grafana Tempo exemplar on the latency panel → click through to the failing trace, (4) copy TraceId from Tempo span → paste into Kibana "Ecom - Trace ID Lookup" saved search → see the exact log lines for that request, (5) identify root cause from the log. Rehearse this until you can do it in under 3 minutes without looking anything up. This is the Part 2 interview drill and the single most important thing to practise before interviews.

**Optional — do LAST, resume additive**
- [ ] **M18. (OPTIONAL) Add Jaeger as 2nd OTel trace exporter** *(do AFTER M1–M17 all green)* — install Jaeger via Jaeger Operator with **Elasticsearch storage reusing the M10 ES cluster** (one storage system for logs AND Jaeger traces — clean cost answer). Add one line to the OTel gateway config: `exporters.otlp/jaeger` alongside `otlp/tempo`. Every span now goes to BOTH backends; **zero re-instrumentation, zero app change**. CV picks up BOTH Dublin keywords — Tempo (scale-up postings) + Jaeger (enterprise postings: Mastercard, Glassdoor). Not a dependency for anything else — pure resume additive. *Interview: "OTel lets me run both trace backends simultaneously from the same instrumentation — Tempo for Grafana-native correlation, Jaeger for the standalone UI enterprise teams expect."*

- [ ] **Cross-deps:** Argo Rollouts canary analysis (#20 / F29) queries **Prometheus** — finish **M3** before completing #20. **M3's node-exporter** is what makes F32 ("pod healthy, node dead") detectable; **M11's trace_id-in-logs** is what makes the F-lab "👁️ In our stack" correlation drills possible.

---

## 🧨 PART 2 — TROUBLESHOOTING & FAILURE LABS
### Break it on purpose · watch the real error · answer from memory, not theory

> **7-step method (every time):** 1 OBSERVE symptom → 2 LOCATE layer → 3 UNDERSTAND (`describe` Events first; `logs --previous`; exit code) → 4 HYPOTHESIZE → 5 VERIFY (one change) → 6 FIX → 7 PREVENT.
>
> **Conditions tell you the stuck stage:** `PodScheduled:False` → scheduler · `Initialized:False` → init container · `ContainersReady:False` → probe.
>
> **Toolkit:** `kubectl describe` (Events) · `logs --previous` · `get events --sort-by=.lastTimestamp` · `get endpoints` · `auth can-i [--as=…]` · `-o jsonpath` · `kubectl debug` ephemeral container · `netshoot` pod · `port-forward` · `rollout status/undo` · `cordon`/`drain` (respects PDBs).

### 2.1 Pod-level failures

- [ ] **F1. CrashLoopBackOff** — wrong start cmd / missing env var on `order-service` → `logs --previous`, decode exit code. *(Q25)* 👁️ **In our stack:** Golden Signals → **Replicas (Available / Desired)** drops below desired + **Error Rate (5xx %)** spike as pod cycles; K8s Compute / Pod → **CPU Usage** / **Memory Usage (WSS)** show a sawtooth as the container restarts; `KubePodCrashLooping` alert fires (if un-silenced); Kibana (M10) → filter service + previous container for the crash stacktrace; Tempo (M14) → that service's spans stop arriving.
- [ ] **F2. ImagePullBackOff / ErrImagePull** — know all 4 Event messages: `401/403` (**node IAM role** missing ECR permissions — kubelet pulls images, not the app pod; check the node role, not IRSA) · `manifest unknown / 404` (bad tag / wrong repo URI) · `timeout/refused` (private subnet without ECR VPC endpoint, or NetworkPolicy egress block) · **Docker Hub rate-limit** (100 pulls/6h unauthenticated → use ECR or authenticated pull). Diagnose: `describe pod` Events → check node role policy, image URI, registry reachability. *(Q26)* 👁️ **In our stack:** Golden Signals → **Replicas (Available / Desired)** stuck below desired (new pod never comes up); K8s Compute / Pod → the pod shows **no CPU / Memory** readings at all (container never started); K8s Kubelet → **Pod Start Rate** flat and **Pod Start Duration** irrelevant (image pull errors live in pod Events, not metrics) — so `kubectl describe pod` Events is the primary tool, Grafana just confirms the pod isn't running.
- [ ] **F3. OOMKilled (exit 137)** — set `limits.memory: 64Mi` on `product-category`. Exit 137 = SIGKILL, which can result from OOM killing but does not prove OOM by itself (it also fires on `docker stop` or node pressure eviction). Confirm OOM: check the container's `reason: OOMKilled` in `describe pod` and node Events, not just the exit code. Tune with JVM flags: `-XX:MaxRAMPercentage=75.0` makes the JVM respect the container memory limit. *(Q27)* 👁️ **In our stack:** Grafana → `container_memory_working_set_bytes` pinned at `kube_pod_container_resource_limits` then a restart; `KubeContainerOOMKilled` alert; Kibana → JVM `OutOfMemoryError`/heap-dump line just before the kill.
- [ ] **F4. CreateContainerConfigError** — reference a missing ConfigMap key in `order-service` env (image pulls fine, container never starts). Fix ref or add `optional: true`. 👁️ **In our stack:** Same signature as F2 — Golden Signals → **Replicas (Available / Desired)** short by 1+; K8s Compute / Pod → pod exists but **zero CPU/Memory samples**. The container never started, so there's nothing to graph. `kubectl describe pod` Events is where the `CreateContainerConfigError` string lives.
- [ ] **F5. Init container stuck `Init:0/1`** — `wait-for-mysql` init container stalls if MySQL StatefulSet is down → `logs -c wait-for-mysql`. 👁️ **In our stack:** the MySQL dependency dashboard shows `up == 0` for `mysql-0` and the dependent pod sits not-Ready; Kibana → `wait-for-mysql` init-container logs.
- [ ] **F6. Pod stuck `Terminating`** — add a finalizer to a pod / long preStop → pod hangs. Remove finalizer; tune grace period. 👁️ **In our stack:** Golden Signals → **Replicas (Available / Desired)** mismatch persists even though a rollout "finished"; K8s Kubelet → **Operation Duration 99th quantile** climbs (delete-pod ops stuck); `kubectl get pods` is faster than Grafana here — look for a pod in `Terminating` for >grace-period seconds.
- [ ] **F7. Exit-code decode drill** — `0` clean · `1` app error · `137` OOM/SIGKILL · `143` SIGTERM · `127` bad cmd · `139` segfault. Know cold.

### 2.2 Scheduling / node failures

- [ ] **F8. Pending — insufficient CPU/memory** — request more CPU than any node has → `describe pod` Events; Karpenter should provision a new node. *(Q24)* 👁️ **In our stack:** K8s Compute / Cluster → **CPU Requests Commitment** / **Memory Requests Commitment** near 100% (no headroom left); K8s Compute / Namespace (Pods) → **CPU Utilisation (from requests)** shows the ask; Golden Signals → **Replicas (Available / Desired)** stuck below desired. Karpenter provisions the new node → cluster CPU/Memory Commitment drops as node joins.
- [ ] **F9. Pending — taint, no toleration** — taint the system node → untolerated taint Event → add toleration to the workload. 👁️ **In our stack:** Not a resource exhaustion — K8s Compute / Cluster **CPU/Memory Commitment** stays normal (plenty of room). Golden Signals → **Replicas (Available / Desired)** short. The signal is in Events, not metrics: `kubectl describe pod` → "had untolerated taint".
- [ ] **F9b. Pending — node affinity/selector mismatch** — set `nodeSelector` matching no node label → "didn't match node affinity" → `get nodes --show-labels` (usually a label-key typo). *(Q24)* 👁️ **In our stack:** Same metric footprint as F9 — resources look fine, Replicas is short. Scheduler Events are the signal, not Grafana.
- [ ] **F10. Node NotReady / DiskPressure** — fill node disk → pods evicted. Read node Conditions: MemoryPressure / DiskPressure / PIDPressure. `df -h`, `du -sh /var/log/pods/*`. Cordon + drain where safe, clear disk. **Do not assume Karpenter automatically replaces unhealthy nodes** — Karpenter replaces nodes when pods are Pending; for NotReady nodes, check whether the node is managed by Karpenter or the managed node group and follow the appropriate remediation (terminate via ASG for MNG, Karpenter will replace when pods become unschedulable). *(Q31)* 👁️ **In our stack:** Grafana node-USE → node-exporter `node_filesystem_avail_bytes` dropping + kube-state node Conditions; alerts `KubeNodeNotReady` / `NodeFilesystemAlmostOutOfSpace`. node-exporter (M3) is exactly why this is visible.

### 2.3 Networking / Service failures

- [ ] **F11. Readiness fail → backend error** — break `/actuator/health/readiness` path in `product-category` → endpoints empty, removed from Service. The exact HTTP error depends on the ingress/ALB state: could be 502 (ALB has no healthy targets), 503 (nginx returns no upstream), or 504 (timeout waiting for a target). `get endpoints product-category` will show empty — that's the definitive diagnostic. *(Q4)* 👁️ **In our stack (best multi-signal drill):** Grafana → healthy-targets/`up` drop + 5xx spike + SLO burn alert; Jaeger → the trace shows a 5xx at the gateway with **no downstream span** (request never reached the pod); Kibana → readiness-probe failure logs.
- [ ] **F12. Selector mismatch → no endpoints** — change `product-category` Service selector label → `get endpoints` empty (the most common real bug). *(Q28)* 👁️ **In our stack:** Grafana → `kube_endpoint_address_available == 0` for the Service + caller error-rate jump; Jaeger → calls to it error immediately.
- [ ] **F13. DNS failure** — call `order-service` by wrong name → NXDOMAIN. Use `netshoot` to `nslookup order-service.ecom.svc.cluster.local`. Check CoreDNS logs. *(Q28)* 👁️ **In our stack:** CoreDNS dashboard (its own) → **Responses (by rcode)** shows `NXDOMAIN` share climbing + **Responses (duration)** steady (DNS is answering fast, just answering "no such host"); Golden Signals → **Error Rate (5xx %)** on the *caller* spikes (app returns 5xx on unreachable dependency); Tempo (M14) → span error `UnknownHostException`; Kibana (M10) → app NXDOMAIN logs.
- [ ] **F14. NetworkPolicy silently blocks** — default-deny applied but Feign call from `order-service → product-category` fails with **timeout** (not refused — the silent failure). Add the allow rule. *(Q-SEC2 — the classic "policy applied but CNI isn't enforcing" trap)* 👁️ **In our stack (Jaeger is the hero):** the `order-service → product-category` span shows a long **timeout** that pinpoints the exact blocked hop; Grafana → caller error rate up; Kibana → Feign read-timeout logs.
- [ ] **F15. Liveness death-spiral** — set `timeoutSeconds: 1` on slow `/actuator/health` → healthy pods restarted in a loop. Fix: startup probe + headroom. *(Q29 — a war story)* 👁️ **In our stack:** Golden Signals → **Replicas (Available / Desired)** oscillates below desired as pods cycle; K8s Compute / Pod → **Memory Usage (WSS)** / **CPU Usage** show the sawtooth; K8s Kubelet → **Pod Start Rate** elevated (pods keep restarting); `KubePodCrashLooping` fires (if un-silenced). Kibana (M10) → `/actuator/health` timeout stacktraces.

### 2.4 Storage / config failures

- [ ] **F16. PVC unbound / Pending** — claim a StorageClass that doesn't exist → PVC Pending → MySQL pod Pending. Fix StorageClass name. 👁️ **In our stack:** K8s Persistent Volumes → the PVC simply does **not appear** (Volume Space Usage has no row for it — unbound PVs aren't tracked); K8s Kubelet → **Storage Operation Rate** flat for that volume. Golden Signals (MySQL dependency row) → `up == 0`. Primary evidence: `kubectl get pvc -n ecom` shows `Pending`; Events say the exact StorageClass error.
- [ ] **F17. EBS AZ conflict** — create a **disposable test PVC** (not the real MySQL PVC) using a StorageClass with `Immediate` binding. Schedule its pod in a different AZ → "volume node affinity conflict". Fix: StorageClass with `WaitForFirstConsumer` → volume binds in the AZ where the pod lands. Important: changing the StorageClass does not move an already-provisioned volume — use this disposable PVC for the experiment, not the production MySQL volume. *(Q24; ties to #31)* 👁️ **In our stack:** K8s Kubelet → **Storage Operation Error Rate** spikes (`attach-volume` failing); K8s Compute / Cluster → node count fine, so this is NOT a resource problem. Primary tool: `kubectl describe pod` Events → "node affinity conflict with volume" + the specific AZ.
- [ ] **F18. ConfigMap not updating in pod** — change `ecom-config` CM value → env var in pod unchanged until restart. Prove with `kubectl exec env | grep KEY`. Fix with Reloader (#34). *(Q6)* 👁️ **In our stack:** Not visible in Grafana at all — metrics don't know about ConfigMap drift. The pod behaves correctly with its OLD config. After Reloader is wired (#34), Golden Signals → **Replicas (Available / Desired)** briefly dips as pods roll on ConfigMap change — that dip is the visible signature that Reloader actually fired.

### 2.5 Delivery / access failures

- [ ] **F19. Rollout stuck** — deploy a bad image tag (`:nonexistent`) → rollout stalls, old pods stay up (readiness gates it). Fix: `rollout undo` / `helm rollback` / git revert in ArgoCD. *(Q32)* 👁️ **In our stack:** Golden Signals → **Replicas (Available / Desired)** split (e.g. 3 Desired / 3 Available old + 1 new never arriving); K8s Compute / Workload → CPU/Memory shows the OLD pods still serving. ArgoCD UI is the authoritative view — status stays `Progressing / OutOfSync` for the stuck Application. *(An Argo Rollouts Grafana dashboard would show `rollout_info` directly — not installed yet; add when #20 lands.)*
- [ ] **F20. "Works locally, fails on EKS"** — build `product-category` on Apple Silicon (arm64) → push to ECR → EKS node is amd64 → `exec format error`. Fix: `docker buildx --platform linux/amd64`. *(Q30)* 👁️ **In our stack:** Image pulls fine (passes F2 check) but container exits immediately with 127. Golden Signals → **Replicas (Available / Desired)** short + **Error Rate (5xx %)** spikes as the pod cycles. K8s Compute / Pod → CPU/Memory samples show brief spikes then nothing (container died). `kubectl logs --previous` shows `exec format error` — Grafana can't distinguish this from F1, Events + logs do.
- [ ] **F21. RBAC "Forbidden"** — application pods don't need Kubernetes API access just to read env vars injected from Secrets. Use a **legitimate example**: create a `metrics-collector` ServiceAccount for a tool that reads pod/node info via the K8s API. Without a Role it gets 403 Forbidden. Verify: `kubectl auth can-i list pods --as=system:serviceaccount:ecom:metrics-collector`. Add a Role + RoleBinding with only `get,list` on `pods`. Also explain: RBAC is Kubernetes API access only — it has nothing to do with AWS IAM. Those are completely separate. *(Q21)* 👁️ **In our stack:** K8s API server → **Read SLI - Errors** and **Write SLI - Errors** spike for the offending client (403 responses count as errors); **Work Queue Add Rate** on that dashboard shows the retrying client. Not a Golden Signals event — this is an API-plane problem.
- [ ] **F22. ECR pull denied** — pod SA missing ECR perms → ImagePullBackOff "not authorized to perform ecr:GetDownloadUrlForLayer". **Root cause: node IAM role** is missing ECR permissions — kubelet pulls images using the node role, not the pod's IRSA role. Fix: add `AmazonEC2ContainerRegistryReadOnly` to the **node IAM role** (or add the specific ECR actions). Also check: correct ECR repo region, private subnet needs ECR VPC endpoint or NAT. *(Q26; ties to #16)* 👁️ **In our stack:** Identical dashboard signature to F2 — pods stuck without starting. Distinguished from F2 by the Event message text (`ecr:GetDownloadUrlForLayer`) not Grafana.

### 2.6 At-scale / production failures

- [ ] **F23. VPC CNI IP exhaustion / max-pods hit** 🗣️+note — too many pods per node → pods Pending "failed to allocate IP address". Diagnose: inspect `aws-node` pod logs on the node (`kubectl logs -n kube-system -l k8s-app=aws-node`), check free IPs in the subnet (AWS console → Subnets → Available IPs), check the instance ENI limit, check the kubelet `max-pods` setting. Fix options: enable prefix delegation (increases IPs per ENI slot, but actual gain depends on instance type/ENI limits/subnet space), add a secondary CIDR to the VPC, use larger subnets, or spread across more node types. *(Q-EKS1)* 👁️ **In our stack:** K8s Compute / Cluster → node count fine, **CPU/Memory Commitment** not saturated — distinguishes this from F8 resource exhaustion. Pods sit Pending with the specific Event "failed to allocate IP". VPC-CNI metrics (`awscni_assigned_ip_addresses` vs `awscni_total_ip_addresses`) are NOT on any installed dashboard — query them directly in **Prometheus / Overview** or add a VPC-CNI dashboard. Primary tools: `kubectl describe pod` Events + `kubectl logs -n kube-system -l k8s-app=aws-node`.
- [ ] **F24. PDB blocks node drain** 🔨 — with 2 healthy replicas and `minAvailable: 1`, draining a node that holds one of them will generally succeed (1 replica remains). To make the PDB actually block: first make one replica unavailable (e.g. deploy a bad image to one pod so it's not ready), then drain the node holding the last healthy pod. PDB now blocks the eviction because availability would fall below `minAvailable: 1`. Fix: bring the other pod back to healthy first, then drain. *(ties to #28)* 👁️ **In our stack:** Golden Signals → **Replicas (Available / Desired)** stays at 1/2 after drain attempt (eviction blocked); K8s Compute / Node (Pods) → the node's pod list refuses to drop the protected pod. Signal is in `kubectl drain` output and pod Events (`Cannot evict pod — PDB`), not graphs.
- [ ] **F25. Karpenter consolidation disruption** 🔨 — Karpenter consolidates a node mid-request. PDB prevents eviction below `minAvailable`, but PDB alone does not guarantee every in-flight HTTP request survives. You also need: graceful shutdown (`terminationGracePeriodSeconds` + `preStop` sleep to drain connections, #21) + readiness-gated rollout (#22). Demonstrate: enable consolidation, watch a pod get evicted, observe brief 5xx spike if graceful shutdown is absent, then add `preStop` and retry. *(ties to #21/#26b/#28)* 👁️ **In our stack:** Grafana error-rate panel → the brief 5xx blip exactly at consolidation; Jaeger → the failed in-flight requests. This is where you literally *see* whether graceful shutdown worked.
- [ ] **F26. CoreDNS throttling / `ndots:5` latency** 🗣️ — `ndots:5` means: if a name has fewer than 5 dots, the resolver tries it with each search-domain suffix before attempting it as an absolute name. It does NOT mean 5 DNS lookups per every call — the number depends on the name and search list. At scale this adds latency. **Diagnose first:** measure DNS query volume with CoreDNS Prometheus metrics and actual latency before tuning. Fix options: use FQDNs in service calls (e.g. `product-category.ecom.svc.cluster.local`), lower `ndots` to 2 in pod spec, or add NodeLocal DNSCache as a DaemonSet to bypass CoreDNS for cached queries. 👁️ **In our stack:** Grafana CoreDNS dashboard → request volume + p99 latency ARE the "measure before tuning" panels; a Jaeger span shows the DNS-resolution time inside the request.
- [ ] **F27. Secret rotation breaks pods** 🔨 — ESO rotates `ecom/mysql-password` in Secrets Manager but running pods cached the old value → MySQL auth fails. Fix: Reloader + ESO `refreshInterval`. *(ties to #8/#34)* 👁️ **In our stack:** Grafana → DB connection-error rate climbs right after rotation; Kibana → MySQL `Access denied` auth-failure logs.
- [ ] **F28. AZ capacity-loss simulation** 🗣️+partial🔨 — cordon all nodes in one AZ (controlled simulation — not a real AZ outage; a real AZ failure involves infrastructure beyond your control). Watch: topologySpread shifts stateless workloads to remaining AZs; `mysql-0` StatefulSet with a single-AZ EBS volume does NOT recover automatically — the PVC is bound to the failed AZ. Document this limitation. This is why production databases use RDS Multi-AZ (automatic failover) rather than a single StatefulSet + EBS. *(ties to #28/#31)* 👁️ **In our stack:** K8s Compute / Cluster → node count drops; Node Exporter / Nodes → the cordoned nodes still show metrics (cordoned ≠ gone) but no new pods scheduled there; Golden Signals (mysql service) → `up == 0` (mysql-0 cannot restart — PVC bound to the dead AZ); K8s Persistent Volumes → the `mysql-0` PV row stays but **Volume Space Usage** goes flat. A per-AZ pod-distribution panel would make the shift obvious — not installed, add if AZ visibility matters for your interview demo.
- [ ] **F29. Argo Rollouts auto-rollback** 🔨 — push a bad `product-category` build → Prometheus analysis detects error-rate spike → canary automatically aborted, traffic returns to stable. *(ties to #20)* 👁️ **In our stack (the showcase):** the Rollout's **Prometheus AnalysisTemplate query** is what triggers the abort — watch the error-rate spike in Grafana → canary auto-rolled-back on the Argo Rollouts dashboard; Jaeger shows the canary pods' errors.
- [ ] **F30. 🗣️ EXPLAIN-ONLY:** etcd/API throttling at scale; zero-downtime EKS cluster upgrade (kubent/Pluto → new node group → drain respecting PDBs); Velero backup/DR (RTO/RPO).

### 2.7 Cluster / control-plane / node-join failures

- [ ] **F31. EKS worker node won't join** 🔨 — new node stuck NotReady / never appears → wrong node IAM role, missing Access Entry, bad bootstrap/user-data, or no subnet route to API. *(Q-EKS2)* 👁️ **In our stack:** K8s Compute / Cluster → node count stays at N when ASG says N+1; K8s Kubelet → **Running Kubelets** doesn't tick up (it only counts Kubelets actually talking to the API); Node Exporter / Nodes → the new node never appears (node-exporter DaemonSet never scheduled there). Confirm via EC2 console: instance is "running" but K8s has no record of it.
- [ ] **F32. 🗣️ EXPLAIN-ONLY ⭐ — OS/CNI-level failure "pod healthy, node networking dead"** — Datadog March 2023: systemd-networkd restart flushed routing rules → 60%+ of nodes lost pod networking across 5 regions while pod readiness probes **passed**. Lesson: pod health ≠ node health → need `node_exporter` node-level metrics + canary OS updates + staggered regional windows. *(Datadog Dublin near-certain question)* 👁️ **In our stack (lesson made concrete):** pod readiness stays green while **node-exporter `node_network_*` / node-level probes** show the break — watching node-level metrics (M3), not just pod readiness, is the detection. Ties to M3/M17.
- [ ] **F33. 🗣️ EXPLAIN-ONLY (CKA / self-managed):** etcd disk full → `etcdctl compact + defrag`; etcd snapshot restore (update BOTH `--data-dir` AND the hostPath volume in the static-pod manifest — the classic restore trap); control-plane static-pod won't start; kubelet won't start (`journalctl -u kubelet`). *On EKS, AWS owns all of this.*

### 2.8 Production real-world incidents (at-scale, often asked)

> **Why this section exists:** F1–F33 cover the Kubernetes/EKS "textbook" failures. These four are the ones a real 50-service company hits weekly and that Dublin interviews probe to filter for real operational experience. Each one teaches a signal chain that spans *multiple* dashboards + a non-metric source (traces/logs/UI).

- [ ] **F34. Observer blindness — Prometheus target DOWN / silent alerting** 🔨 — the "we're flying blind and don't know it" scenario. Simulate three variants:
  1. **Target DOWN** — delete a service's label that the `ServiceMonitor.selector` matches → scrape stops → Grafana panels for that service go "No data" → **no alert fires** because the alert's query returns no series at all.
  2. **Watchdog missing** — accidentally silence the `Watchdog` alert in Alertmanager → the dead-man's-switch stops firing → next hour, a real page fires but you don't notice because you expected silence.
  3. **High-cardinality metric** — add a `request_id` label to a Micrometer counter → Prometheus RAM climbs rapidly → eventually OOM-kills itself → ALL alerts stop firing.
  Fix each: (1) ServiceMonitor selector audit + `up == 0` meta-alert; (2) always-on Watchdog receiver → pager if silent >5 min; (3) `metric_relabel_configs` drop high-cardinality labels at scrape, enforce in CI with `promtool check rules` / cardinality lint. *(The "how do you know your alerting works?" interview filter.)* 👁️ **In our stack:** **Prometheus / Overview** → **Targets** panel shows the count drop; **Scrape failures** panel rises; **Appended Samples** either flatlines (variant 1) or hockey-sticks (variant 3); **Head Series** climbs for cardinality explosion; **Alertmanager / Overview** → **Alerts receive rate** flatlines across the board (ominous — more informative than any fire). Primary tool: Prometheus UI `/targets` endpoint shows DOWN state and the exact error. Kibana (M10) → Prometheus pod's own logs if it OOM'd.

- [ ] **F35. Slow DB query — the #1 real-world incident** 🔨 — the latency SLO burns, no errors, infra fine, and a single query is the culprit. Simulate: disable the index on `product_category(name)` → run `GET /api/categories?name=X` under load → p95 climbs from 80ms to 1.5s. Triage flow: Golden Signals → confirm no errors (so it's not F11/F12), latency is up, DB pool starts saturating → suspect query → open Tempo trace of a slow request → find the span with `db.statement` attribute whose `duration > 1s` → run `EXPLAIN` in MySQL → missing index → add index, redeploy, verify SLO stops burning. *The most common real-world prod incident type at every company.* 👁️ **In our stack:** Golden Signals → **Request Latency (p50 / p95 / p99)** diverges (p99 climbs faster than p50), **DB Pool Used %** climbs toward 90%, **DB Pool pending waits** > 0, **Error Rate (5xx %)** stays near 0; **SLO — Ecom Services** → **Burn Rate (1h)** starts at >1× then accelerates. Tempo (M14, prereq) is the hero — without it, fallback is `kubectl exec -n ecom mysql-0 -- mysql -e "show processlist"` + `show full processlist` to spot the hanging query. Kibana (M10) → the slow query may log via Hibernate's SQL logger (enable `logging.level.org.hibernate.SQL=DEBUG` in dev, never in prod).

- [ ] **F36. SQS consumer stuck / DLQ filling** 🔨 — producer ships messages, but the `notification-worker` consumer got stuck (crashed, poisoned message, back-pressure). Simulate: push a malformed JSON message to the `order-events` queue → worker can't parse → repeatedly re-processes until visibility timeout + max-receive-count → message lands in DLQ. Second variant: scale notification-worker to 0 → watch `ApproximateAgeOfOldestMessage` climb → KEDA (#25) should notice and scale back up based on queue depth. Triage: Golden Signals (notification-worker) → error rate up or **Replicas** dropped to 0; AWS console / CloudWatch → SQS metrics `ApproximateNumberOfMessagesVisible` climbing + DLQ count > 0; app logs → the parse exception stacktrace. Fix: handle the malformed message (parse-then-ack vs ack-then-parse pattern), add a DLQ redrive policy, alert on `ApproximateAgeOfOldestMessage > 5m`. *(Ties to #25 KEDA + #38 async; also the "what happens when the consumer falls behind?" interview probe.)* 👁️ **In our stack:** Golden Signals → notification-worker Error Rate + Replicas; K8s Compute / Workload → worker CPU flat (no processing happening) or spiking (re-processing same message); Tempo (M14, M16) → the trace with `messaging.system = sqs` shows which handler is failing. **Missing from installed dashboards:** no SQS queue-depth panel — use CloudWatch console directly, or add a Grafana CloudWatch datasource for an `ApproximateAgeOfOldestMessage` panel. This is a real gap for interview demos on queue failures.

- [ ] **F37. ArgoCD Application stuck Degraded** 🔨 — the YAML applied but the workload never goes Healthy. Three sub-variants to simulate:
  1. **Sync wave ordering wrong** — give an Application that creates a `PrometheusServiceLevel` CR a lower sync wave than the Sloth operator → Application syncs, CR creation errors "no matches for kind". Fix: raise the wave number so Sloth installs first.
  2. **Helm template error** — bad `values.yaml` for a Helm-based Application → sync fails at template render. Fix: `helm template` locally before pushing.
  3. **Pruning removed something you wanted** — `syncPolicy.automated.prune: true` + a stale manifest path → ArgoCD deletes resources you expected to keep. Fix: `.argocd-allow-empty` annotation, or restructure the manifest paths so prune only removes true deletions.
  👁️ **In our stack:** ArgoCD UI is authoritative — `kubectl get applications -n argocd` or the web UI shows `OutOfSync` / `Degraded` with the exact sync-operation error message; Golden Signals → affected service **Replicas (Available / Desired)** mismatched (variant 1/2) or **Replicas = 0** (variant 3); K8s Compute / Workload → the stuck workload shows no new pods coming up. **Missing from installed dashboards:** no ArgoCD-metrics dashboard — ArgoCD exposes Prometheus metrics (`argocd_app_info`, `argocd_app_sync_total`) but nothing scrapes them. Add an ArgoCD dashboard + alerts (`ArgoCDAppNotHealthy` after 10 min) for a complete GitOps story. *(Primary source for this incident type is the ArgoCD UI, not Grafana — know both.)*

- [ ] **F38. Observation drill — spot ES under-provisioning signals** 👁️🔨 — we shrank Elasticsearch to **768Mi container / 512MB JVM heap** (M10 dev sizing). That's below the comfortable production baseline (2Gi / 1GB). Confirm it works AND learn what the *stress symptoms* of an under-sized ES look like in Grafana, so you'd recognise them in a real incident. Three things to look for over time:
  1. **GC pauses under write bursts** — generate synthetic log traffic (`while true; do kubectl logs ... >/dev/null; done` × a few, or a spammy test script in a pod) → watch Node Exporter / Nodes → **Memory Usage** on the ES node + Kubernetes / Compute / Pod → **Memory Usage (WSS)** for `ecom-logs-es-default-0`. If the pod memory pins at the limit AND Kibana search latency climbs, the JVM is GC-thrashing.
  2. **Query-speed degradation on older logs** — once logs accumulate past the heap+off-heap can cache, Kibana Discover queries over "last 7 days" will visibly slow. Not alarming for dev, but the *reason* is Lucene can't cache enough files in RAM.
  3. **The container limit becomes the ceiling** — K8s Compute / Pod → **Memory Quota** panel shows the ratio of used-to-limit. At 768Mi limit, there's no slack for bursts. In a 2Gi limit cluster the JVM could expand briefly without approaching OOM.
  👁️ **Dashboards to use:** Node Exporter / Nodes (OS-level view of the node hosting ES), Kubernetes / Compute / Pod (filter to `ecom-logs-es-default-0` — Memory Usage + Memory Quota are the key panels). When M11 lands and real log traffic flows, come back here and **actually watch** these panels for a day — that's how you build the muscle memory to recognise under-provisioning before an on-call incident forces you to.

---

## 🎯 Mainstream stack decisions (what we pick, and why)

| Layer | ✅ We implement | 🗣️ Also know | Why this one |
|---|---|---|---|
| **IaC** | Terraform + S3 remote state (native `use_lockfile`) | OpenTofu, CloudFormation | Remote state = team table-stakes; DynamoDB locking deprecated |
| **Node autoscaling** | Karpenter (CA first to feel limits, then migrate) | Cluster Autoscaler | Modern AWS standard; faster, bin-packs, spot-aware |
| **Pod autoscaling** | HPA (CPU/mem) + KEDA (SQS trigger, scale-to-zero) | VPA | KEDA = star event-driven story; HPA = baseline |
| **Secrets** | ESO + AWS Secrets Manager + IRSA + KMS etcd | Secrets Store CSI, Sealed Secrets, Vault | Most-recommended 2026 pattern; secrets never in Git |
| **Policy** | Kyverno | OPA/Gatekeeper | YAML-native, easier, most-recommended for new teams |
| **NetworkPolicy** | VPC CNI network-policy add-on | Cilium, Calico | No CNI swap on EKS; Cilium = "I'd use at scale" answer |
| **Registry** | Amazon ECR (immutable SHA + lifecycle + scan) | GHCR, Harbor | ECR = default in AWS shops |
| **Packaging** | Helm (`helm/ecom` + values-dev/prod) | Kustomize | 75% default packager; gives rollback + release lifecycle |
| **GitOps** | ArgoCD (app-of-apps + sync waves) | Flux | ~60% of clusters, 97% prod users |
| **Progressive delivery** | Argo Rollouts (canary + Prometheus analysis) | Flagger, blue-green | Canary + auto-rollback = the senior deploy answer |
| **Storage** | EBS CSI (gp3, WaitForFirstConsumer) + EFS CSI (RWX) | — | Covers one-AZ (EBS) and shared (EFS) stories |
| **Ingress** | NGINX (local/dev) + AWS LB Controller ALB (EKS) + cert-manager TLS | Gateway API (HTTPRoute) | Covers exact AWS-LB-Controller interview follow-ups |
| **Observability** | **OpenTelemetry (hybrid)** + Prometheus/Grafana/Alertmanager (metrics, with native scrape of node-exporter + kube-state-metrics + cAdvisor) · **ELK via ECK** (logs, OTel `filelog` receiver — no Fluent Bit) · **Tempo** (traces, Grafana-native) · **Jaeger OPTIONAL at end** (2nd OTel exporter, ES-backed) · Thanos (scale) | Loki (cheaper, single-pane but weaker Dublin keyword), Fluent Bit (OTel filelog replaces it), Datadog, Splunk, CloudWatch | Dublin JD data: ELK 22% / Loki 11% · Tempo + Jaeger covers both scale-up + enterprise keywords · OTel = instrument once, swap backends; → eks-monitoring.md |

---

## ✅ Progress tracker

- **Phase 0 (app-ready):** **5/5 ✅**
- **Phase 1 (Foundation):** **7/8** *(#6, #7 are explain-only → cover on-demand)*
- **Phase 2 (Delivery):** **7/9** ✅ #16 ECR · #14 scanning · CI pipeline · #19 ArgoCD · #5 multi-env · #21 graceful shutdown · #22 rolling-update — remaining: Terraform CI/CD ⏳ · #20 Argo Rollouts ⏳ (after monitoring)
- **Phase 3 (Cluster-UP):** 🔨 in progress — Security ✅ · Reliability ✅ · Scaling ⏳ (#25 KEDA next)
- **Monitoring:** ⏳ after Phase 3
- **Part 2 Failure Labs:** ⏳ after full platform is built
- **Phase 3 (Cluster-UP):** 13/19 — #8 #9 #10 #11 #12 #13 #15 #29 #28 #30 #23 #24 #38 done · remaining: #25 KEDA · #26a CA · #26b Karpenter · #31 MySQL gp3 · #32 Velero · #33 EFS · #34 ResourceQuota · #35 Reloader · #36 ALB+TLS
- **Monitoring:** 0/17 required + 1 optional (M1–M17: OTel → Prometheus/Thanos/Grafana/SLO → Alertmanager → ELK → **Tempo** · M18 OPTIONAL: Jaeger as 2nd OTel trace exporter, do last)
- **Part 2 Failure Labs:** 0/39  *(F1–F33 "textbook" K8s/EKS failures + F34–F37 production real-world incidents + F38 observation drill on ES under-provisioning)*

**⭐ High-ROI set (start here after Phase 1):** #8 ESO · #9 IRSA · #12 NetworkPolicy · #16 ECR+SHA · #19 ArgoCD · #20 Argo Rollouts · #25 KEDA · #26b Karpenter · #31 MySQL+EBS · #38 notification-worker
