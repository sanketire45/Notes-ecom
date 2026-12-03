# 📍 WHERE WE ARE — resume point (snapshot Jul 29, 2026)

## The journey so far (all hands-on on the kind cluster)
- **Jul 6** — kind cluster + first Pod; Pod → Deployment; ReplicaSet/self-healing; image supply
  chain (`kind load` vs registry pulls).
- **Jul 7** — the WHOLE app on K8s: MySQL + Eureka + product + order; Services (ClusterIP/NodePort/
  headless); CoreDNS + the FQDN scheme; end-to-end order transacting (Feign + Eureka).
- **Jul 8** — config OUT of the image (ConfigMap `envFrom` + Secret `secretKeyRef`, base64 ≠
  encryption); the full networking internals (kube-proxy iptables DNAT, EndpointSlice controller,
  CoreDNS); Deployment → StatefulSet for MySQL (headless service, `volumeClaimTemplates`).
- **Jul 9** — health probes (liveness = restart / readiness = drop-from-endpoints / startup =
  boot-grace); resources requests/limits + QoS (Guaranteed/Burstable/BestEffort); OOMKill lab
  (137 = SIGKILL); init containers (`wait-for-mysql`) + sidecar; Job + CronJob MySQL backup; the
  full local-kind-vs-real-EKS physical model.
- **Jul 10** — external exposure (port-forward → NodePort → Ingress L4/L7 concept); **HPA + a
  load-test INCIDENT** (the "death spiral": node ceiling → probe timeouts killed healthy pods →
  cascade); zero-downtime rolling updates (maxSurge/maxUnavailable); scheduling (taints/tolerations,
  node affinity, pod anti-affinity — all demoed); DaemonSet; ResourceQuota + LimitRange.
  **← This closed Phase 2 (core Kubernetes).**
- **Jul 11 (IN PROGRESS)** — Break-it labs: diagnosing the **5 classic pod failures** cold (the
  Dublin **live-troubleshooting** skill).

---

## Jul 11 — exact ticket status (from `july-tracker.html`, which has 10 tickets that day)

### ✅ DONE
- **#1 CrashLoopBackOff** — broke product's DB URL (`SPRING_DATASOURCE_URL` → `wrong-mysql-host`) →
  Exit 1 → read the Java "onion" down to the **last `Caused by:` = `UnknownHostException`** = DNS
  can't resolve. Taught `restartPolicy: Always` + exponential backoff (10→20→40s…→5 min cap).
- **#2 ImagePullBackOff** — wrong image tag → `docker.io/library/<name>` Docker-Hub-default gotcha
  (tied to `kind load`) → "pull access denied / repo doesn't exist OR unauthorized" ambiguity →
  answer 100% in `describe` Events. *(Done on a throwaway pod; tracker technically wanted it on the
  `order` deployment — optional to redo there.)*
- **#3 Readiness fail → zero (ready) endpoints** — nginx demo with a readiness probe on a wrong port
  → pod `0/1 Running` (not Ready) → dropped from the Service's routing. **Key nuance learned:** an
  **EndpointSlice KEEPS the not-ready pod** but flags `conditions.ready: false` (kube-proxy skips it);
  the legacy `kubectl get endpoints` shows it as empty/`<none>`. `get endpointslices` names are
  `<service>-<random>` because a Service can have many slices (sharding, ~100 endpoints each).
- **#4 Pending / unschedulable** — a pod requesting `cpu: 64` + `memory: 200Gi` → `FailedScheduling`
  from `default-scheduler` (`Insufficient cpu/memory`) → scheduler counts **requests (reservations)**,
  not usage → fix by right-sizing. (Contrast: this Pending = "can't schedule"; the ImagePull Pending
  = "scheduled but can't create container".)
- **#6 CreateContainerConfigError** — `envFrom` a missing ConfigMap → image pulls fine but config
  assembly fails (`Error: configmap "X" not found`) → answer in `describe` Events. `optional: false`
  = required.
- **#5 OOMKilled** — effectively covered **Jul 9** on product (64Mi limit → Exit 137). The tracker
  wants it redone on the **order** service (see below).

### ❌ REMAINING (resume here — in this order)
- **#5 — OOMKilled on the `order` service.** In `k8s/order-deployment.yml` set
  `resources.limits.memory: "128Mi"` (below the JVM heap), hit the order endpoint a few times to
  force allocation, then read `Last State: Terminated, Reason: OOMKilled, Exit Code: 137`. Fix: raise
  to `1Gi` and optionally add env `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=75.0` so the JVM sizes its
  heap to the container limit. *(Teach the 137 = 128+9 = SIGKILL story; `--previous` logs cut off
  abruptly with no graceful shutdown.)*
- **#9 — PodDisruptionBudget + graceful shutdown.** A **PDB** (`minAvailable`) protects against
  **voluntary** disruptions (drain/upgrade); `kubectl get pdb` shows `ALLOWED DISRUPTIONS`. Plus a
  `preStop` hook (`sleep 10`) + `terminationGracePeriodSeconds: 30` for true zero-downtime shutdown.
  ⚠️ **Single node → do NOT run a real `kubectl drain`** (it would evict the whole app with nowhere
  to reschedule). Demonstrate the PDB via the `ALLOWED DISRUPTIONS` number instead, and explain the
  drain interaction verbally.
- **#10 — `kubectl debug` / ephemeral containers.** The app images are slim (no shell/curl), so you
  can't always `exec` in. Attach a debug container:
  `kubectl debug -it <pod> --image=nicolaka/netshoot --target=<container>`, then run curl/nslookup
  from inside. Note: ephemeral containers do NOT restart the pod (safe on a live pod).
- **#7 — troubleshooting decision-tree flowchart in `README.md`.** *(Documentation task — YOU write
  it.)* Encode: universal first move (`get pods` → `describe`) → one branch per failure with the
  discriminator + next command (CrashLoop → `logs --previous`; ImagePull → describe Events +
  `kind load`; `0/1` Ready → check endpoints; Pending → `FailedScheduling`; 137 → OOMKilled;
  missing key → CreateContainerConfigError).
- *(#8 — a timed out-loud narration recording — is HIS personal drill, not yours to do.)*

### After Jul 11
- **Jul 12 = REST day** (optional: re-read the troubleshooting cheat-sheet).
- **Jul 13 = Phase 3 begins — Helm.** First a concept note (why Helm / templating / values / releases
  beats raw `kubectl` for the ecommerce stack), then scaffold an umbrella chart `ecom` for all four
  services. Then Phase 4 (CI + GitOps/ArgoCD), Phase 5 (Terraform/EKS), monitoring, security.

---

## The universal diagnostic loop he's mastered (for your reference)
`kubectl get pods` (classify STATUS + RESTARTS) → `kubectl describe pod` (Events + Last State + Exit
Code) → `kubectl logs --previous` (CrashLoop — the dead instance) / `logs -c <container>` (init or
multi-container) → `kubectl exec` (live proof). **Exit codes:** 0 clean · 1 app error · 137 SIGKILL/
OOM · 143 SIGTERM · 139 segfault. **Where the answer lives:** ImagePull/ConfigError/Pending →
`describe` Events (no logs); CrashLoop → `logs --previous`; Init hang → `logs -c <init>`; OOMKilled →
`describe` Last State.

---

## Current cluster state (live, Jul 29 ~22:15)
```
eureka-server-6f5d87b8b-kxrbr        1/1 Running
mysql-0                              1/1 Running
order-service-6847b686d-s6gwx        1/1 Running   (17 restarts historically — was fine)
product-category-7b9666656f-tkbls    1/1 Running
product-category-7b9666656f-zzpnc    1/1 Running
HPA product-category-hpa: min 2 / max 4, ~5% CPU (at rest — harmless; leftover from Jul 10)
```
⚠️ **Leftover demo to clean up:** a pod `readiness-demo-pod-...` is still `0/1 Running` (from
ticket #3's readiness lab, deliberately broken). Clean it:
```bash
kubectl delete deployment readiness-demo-pod
kubectl delete svc readiness-demo-service
```

Cluster: kind, single node `ecom-control-plane` (~3.8 GiB RAM, 8 CPU), namespace `ecommerce`,
`kubectl` context already set to it.

---

## The gap-map (what's ahead for full mastery — living checklist is at the bottom of `Kubernetese Notes.md`)
**Security:** RBAC · NetworkPolicy · secrets-management (External Secrets/Vault) · PodDisruptionBudget.
**Delivery:** Ingress hands-on · Helm · CI (GitHub Actions/Jenkins) · GitOps/ArgoCD.
**Platform:** observability (Prometheus/Grafana/Loki) · Terraform + real EKS (IRSA, node groups).
**Optional (if he chases CKA):** etcd backup/restore, `kubeadm` cluster upgrades, static pods.
