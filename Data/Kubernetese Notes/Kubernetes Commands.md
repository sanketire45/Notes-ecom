# Kubernetes Commands — My Personal Cheat-Sheet

> Every command I've actually used, in order, with what it does and when to reach for it.
> Story + concepts live in `Kubernetese Notes.md`. This file = fast command lookup for revision / other projects.

### 🔎 Index (Cmd-F the number, e.g. "## 20")
- **Cluster & nodes:** 1 Cluster (kind) · 2 Images (build/load) · 6 Node & scheduling inspect · 27 Node capacity
- **Objects & rollouts:** 3 Apply & view · 5 Deployments & self-heal · 10 Namespaces · 11 Rollout & verify · 21 Rollout & rollback
- **Networking:** 8 Services/Endpoints/DNS · 9 port-forward · 19 External exposure (NodePort/Ingress) · 26 Readiness→endpoints
- **Config & storage:** 12 ConfigMaps & Secrets · 7 Storage (PV/PVC) · 13 StatefulSet & headless · 14 Persistence
- **Health & resources:** 15 Health probes · 16 Resources/QoS/metrics · 18 Init / Jobs / CronJobs
- **Scaling & scheduling:** 20 Autoscaling (HPA) · 22 Scheduling (taints/affinity) · 23 DaemonSet · 24 Quotas/LimitRange · 28 PDB & graceful shutdown
- **Debugging:** 4 Why it broke · 25 The break-it loop + 5 failures · 29 Ephemeral debug (`kubectl debug`) · 17 Endpoints
- **Per-day error logs:** Day 1 (Jul 6) → Day 6 (Jul 11) — real errors decoded

---

## 1. Cluster (kind) — create & inspect

| Command | What it does | When to use |
|---|---|---|
| `kind create cluster --name ecom` | Creates a Kubernetes cluster named `ecom` — each node is a Docker container on the Mac | Spin up a local practice cluster |
| `kind get clusters` | Lists all kind clusters | Check what clusters exist |
| `kubectl get nodes` | Lists the cluster's nodes + their status (Ready/NotReady) | First health check after creating a cluster |
| `kubectl cluster-info` | Shows the API-server URL (e.g. `https://127.0.0.1:61841`) | Confirm kubectl is talking to the right cluster |
| `kubectl get pods -n kube-system` | Lists the control-plane + node components (api-server, etcd, scheduler, coredns, kube-proxy, kindnet) | See the "brain + muscle" parts running |
| `kind delete cluster --name ecom` | Deletes the whole cluster | Tear down / start fresh |

---

## 2. Images — build & load into kind

| Command | What it does | When to use |
|---|---|---|
| `docker build -t product-category:v1 ./ProductAndCategoryMicroservice` | Builds the app image, tags it `product-category:v1` | Before running your own app in K8s |
| `docker images \| grep product-category` | Confirms the image was built (name, tag, size) | Verify the build |
| `kind load docker-image product-category:v1 --name ecom` | Copies a LOCAL docker image straight into the kind node's store (no registry, no internet) | Run a locally-built image in kind |
| `docker exec ecom-control-plane crictl images \| grep product-category` | Lists images INSIDE the kind node (containerd's store) — proves the load worked | Verify `kind load` succeeded |

> Note: local kind images need `imagePullPolicy: IfNotPresent` in the manifest, else K8s tries to pull from DockerHub and fails with `ErrImagePull`.

---

## 3. Running objects — apply & view

| Command | What it does | When to use |
|---|---|---|
| `kubectl apply -f k8s/pod.yml` | Sends the manifest's desired state to the api-server (saved in etcd) | Create/update any object from YAML |
| `kubectl get pods` | Lists pods + STATUS + RESTARTS + AGE | Quick status check |
| `kubectl get pods -o wide` | Same, plus pod IP + which node it landed on | See scheduling + networking details |
| `kubectl delete -f k8s/pod.yml` | Deletes the object defined in the file | Clean up |

---

## 4. Debugging — why did it break?

| Command | What it does | When to use |
|---|---|---|
| `kubectl describe pod product-category` | Full pod detail — esp. the **Events** at the bottom (Scheduled → Pulled → Created → Started → BackOff) | Infra-level triage: image pull, scheduling, restarts |
| `kubectl logs product-category` | Prints the container's stdout/stderr (your app's own logs / stack trace) | App-level triage: why the app itself crashed |
| `kubectl logs product-category --previous` | Logs from the PREVIOUS (crashed) container instance | When a pod is restarting and current logs are empty |

> **Triage rule I learned:** `describe` (Events) tells you if it's an **infra** problem (ErrImagePull, Pending, can't schedule). `logs` tells you if it's an **app** problem (crash, bad config). Two different classes — check which one first.

---

## 5. Deployments & self-healing

| Command | What it does | When to use |
|---|---|---|
| `kubectl apply -f deployment.yml` | Creates a Deployment → which auto-creates a ReplicaSet → which creates N pods | Run apps the real way (never bare Pods) |
| `kubectl get deployment` | Shows READY / UP-TO-DATE / AVAILABLE replica counts | Check rollout health |
| `kubectl get rs` | Lists ReplicaSets (the "keep N alive" counter the Deployment owns) | See the middle layer + its pod-template-hash |
| `kubectl get pods --show-labels` | Pods + their labels (incl. `pod-template-hash`) | Understand which RS owns which pods / selector debugging |
| `kubectl delete pod <deployment-pod>` | Deletes one managed pod — controller instantly recreates it | PROVE self-healing (vs a bare pod which stays dead) |
| `kubectl scale deployment/<name> --replicas=N` | Change desired replica count | Scale up/down |

> **Deployment → ReplicaSet → Pod.** Pod name decodes it: `deployment-name`-`replicaset-hash`-`random`. The RS selects on `app` + `pod-template-hash` so it only ever adopts its OWN pods, never a stray one sharing `app=`.

---

## 6. Node & scheduling inspection

| Command | What it does | When to use |
|---|---|---|
| `kubectl get nodes` | Lists nodes + roles (control-plane / worker) | See if single-node or multi-node |
| `kubectl describe node <node> \| grep -A2 Taints` | Shows the node's taints (the "keep out" signs) | Diagnose "Pod stuck Pending, resources free" → taint w/ no toleration |
| `kubectl get pods -o wide` | Shows which NODE each pod landed on | See how the scheduler spread pods across nodes |
| `docker exec <node> crictl images` | Lists images inside a kind node's own store | Verify `kind load` landed the image |

> Single-node kind cluster = control-plane + worker combined, with the control-plane taint REMOVED (`Taints: <none>`) so pods can schedule. Real clusters keep control-plane tainted so only workers run your apps.
>
> **Two layers:** cluster creation (kind config / Terraform — Layer 1, infra) is SEPARATE from workloads (`deployment.yaml` / Helm — Layer 2, app). A Deployment never creates nodes. The same node-agnostic manifest runs unchanged on 1 node or 100 — the scheduler decides placement.

---

## Day 1 (Jul 6) — real errors decoded

- **`CrashLoopBackOff` / `STATUS: Error`, RESTARTS climbing** → container starts then dies repeatedly; kubelet backs off between restarts.
  - Events showed `Pulled: image already present` → infra was fine → problem was the app.
  - `kubectl logs` revealed: `Failed to bind properties under 'server.port'... Value: "${PORT}"... NumberFormatException`.
  - **Cause:** `application.properties` has `server.port=${PORT}`; Docker Compose supplied `PORT` via `env_file`, but the bare Pod passed NO env → placeholder unresolved → crash.
  - **Lesson:** a Pod only runs the container; it does NOT read your `.env`. Env must be given explicitly (leads into `env:` / ConfigMaps).

- **`Forbidden: pod updates may not change fields other than spec.containers[*].image`** → a live Pod is (almost) immutable; can't add env to a running pod. Fix: `kubectl delete -f` then `apply`. **Lesson:** this is WHY Deployments exist (they do delete+recreate for you, safely).

- **`UnknownHostException: mysql: Name or service not known`** (bottom-most `Caused by:` = true root cause) → app tried to reach host `mysql`, but no such name exists in the cluster. In Compose, Docker DNS resolved `mysql`; in K8s nothing owns that name yet. **Lesson:** need a **Service** (owns a DNS name) → backed by a MySQL Pod → PV → StatefulSet (Jul 8).

- **`found a tab character that violates indentation`** → YAML forbids tabs, spaces only. Fix in vim: `:%s/\t/  /g`; prevent: `:set expandtab shiftwidth=2 tabstop=2`.

- **`unknown field "spec.template.spec.value"`** → the field path tells you exactly where indentation broke; `value:` floated to the wrong level. Fix: align `value:` directly under `name:` (same-map keys share a column).

---

## 7. Storage — PV / PVC / StorageClass

| Command | What it does | When to use |
|---|---|---|
| `kubectl get storageclass` | Lists StorageClasses + the default (kind: `standard` → `rancher.io/local-path`) | See which provisioner/backend fulfills PVCs |
| `kubectl get pvc` | Lists claims + STATUS (`Pending` → `Bound`) + the PV they bound to | Check storage is provisioned |
| `kubectl get pv` | Lists the auto-created PersistentVolumes | Confirm dynamic provisioning worked |
| `kubectl apply -f mysql-pvc.yml` | Creates a PVC (a claim/contract — NOT a container) | Request persistent storage for a stateful pod |

> PVC `Pending` is NORMAL with `volumeBindingMode: WaitForFirstConsumer` — the PV isn't created until a pod actually uses the claim. PVC is namespaced; PV & StorageClass are cluster-scoped.

---

## 8. Services, Endpoints & DNS

| Command | What it does | When to use |
|---|---|---|
| `kubectl apply -f mysql-service.yml` | Creates a Service (stable name + virtual IP in front of pods) | Give a Deployment a stable address + DNS name |
| `kubectl get svc` | Lists Services + their ClusterIP (`10.96.x.x`) | Get the stable IP; contrast with pod IP (`10.244.x.x`) |
| `kubectl get endpoints <svc>` | Shows the live pod IP:ports behind a Service | Debug "service reaches no pods" (empty = selector/readiness issue) |
| `kubectl exec -it deploy/order-service -- sh` | Shell into a pod (via the Deployment, no pod-name lookup) | Poke around inside a running container |
| `cat /etc/resolv.conf` (inside a pod) | Shows `nameserver 10.96.0.10` (CoreDNS) + search domains + ndots | Understand/debug DNS resolution |
| `getent hosts mysql` (inside a pod) | Resolves a Service name → its ClusterIP (proves K8s DNS) | Prove/troubleshoot name resolution |
| `kubectl get pods -n kube-system -l k8s-app=kube-dns` | Lists the CoreDNS pods | Check DNS is healthy when resolution fails |
| `kubectl get svc -n kube-system kube-dns` | The kube-dns Service = `10.96.0.10` (the nameserver) | See that CoreDNS is itself fronted by a Service |

> FQDN = `<service>.<namespace>.svc.cluster.local`. Short name works only same-namespace (first search domain = your namespace). Two steps: DNS (name→Service IP via CoreDNS), then routing (Service IP→pod via kube-proxy).

---

## 9. port-forward (reach an internal Service from your laptop)

| Command | What it does | When to use |
|---|---|---|
| `kubectl port-forward svc/product-category 8080:8080` | Tunnels `localhost:8080` → into the cluster (`LOCAL:REMOTE`) | Test/hit a ClusterIP service from your Mac (dev only) |
| `kubectl port-forward svc/eureka-server 8761:8761` | Same, for the Eureka dashboard at localhost:8761 | View internal web UIs |

> Blocks until Ctrl+C, so two services = two terminals. Dev/debug ONLY — prod external access uses NodePort/LoadBalancer/Ingress.

---

## 10. Namespaces (moving the app into `ecommerce`)

| Command | What it does | When to use |
|---|---|---|
| `kubectl create namespace ecommerce` | Creates a namespace (logical group) | Isolate an app from default/kube-system |
| `kubectl apply -n ecommerce -f k8s/...` | Creates objects IN a namespace (same file, `-n` targets namespace) | Deploy the stack into its namespace |
| `kubectl delete -n default -f k8s/...` | Deletes those same objects FROM default | Remove the old copies after a move |
| `kubectl config set-context --current --namespace=ecommerce` | Makes a namespace the default so you stop typing `-n` | After moving in |
| `kubectl config view --minify \| grep namespace` | Shows the current context's default namespace | Verify the context change |
| `kubectl get all -n ecommerce` / `kubectl get namespace` | List everything in a namespace / all namespaces | Verify the move |

> Gotcha: PVC is namespaced → the new mysql gets a FRESH empty volume → re-run `CREATE DATABASE`. Manifest filenames don't matter to K8s; objects are tracked by kind+name+namespace.

---

## 11. Rollout & end-to-end verify

| Command | What it does | When to use |
|---|---|---|
| `kubectl rollout restart -n ecommerce deploy/product-category` | Recreates pods (picks up new env/config) | Apply an env/config change without editing the image |
| `kubectl rollout status deploy/order-service` | Waits/reports "successfully rolled out" | Confirm a deploy finished |
| `kubectl exec deploy/mysql -- mysql -uroot -pSanket@123 order_db -e "SELECT ... FROM order_item;"` | Query the DB to prove data landed | End-to-end proof (e.g. `price_per_unit=7999` came via Feign) |

---

## Day 2 (Jul 7) — real errors decoded

- **`kind load docker-image mysql:8.0` → `ctr: content digest ... not found`** → Docker Desktop's containerd image store clashing with kind. **Fix/lesson:** don't `kind load` registry images at all — the node pulls `mysql:8.0` from DockerHub itself. Only LOCAL-only images (your builds) need `kind load`.

- **`MYSQL_ROOT_PASSWORD` typo'd as `MY_SQL_ROOT_PASSWORD`** → passes `apply`, then mysql won't initialize. **Lesson:** the mysql image only reads the exact env name.

- **`Could not resolve placeholder 'FAKESTORE_BASE_URL'`** (product) → a missing env var, NOT a MySQL problem. **Lesson:** read the *last* `Caused by`; don't assume. Fix = add the env (`FAKESTORE_BASE_URL`), no rebuild (image config was already correct from `src/`).

- **`UnknownHostException: product-category-6bb7666fd5-955bl`** (order→product Feign 500) → Eureka registered the product **pod hostname**, which K8s DNS can't resolve. **The #1 Eureka-on-K8s gotcha.** Fix: `eureka.instance.prefer-ip-address=true` (registers the routable pod IP) — set via env `EUREKA_INSTANCE_PREFERIPADDRESS=true`, no rebuild. Better fix: drop Eureka, point Feign at the `product-category` Service.

- **`Access denied for user 'root'@'localhost'` on the fresh ecommerce mysql** → NOT a real auth error — the fresh PVC triggered a full first-time init (~3.5 min) during which root auth isn't ready. Waited for init to finish, then root worked. (No readiness probe on mysql, so `Running` ≠ mysql-ready.)

- **`bind: address already in use` (port-forward 7878)** → a previous port-forward still held the port. Fix: Ctrl+C the old one / free the port.

- **`the path "k8s/..." does not exist`** → ran `apply -f k8s/...` from the wrong directory. Fix: `cd` to the project root first (paths are relative to CWD).

---

## 12. ConfigMaps & Secrets

| Command | What it does | When to use |
|---|---|---|
| `kubectl create secret generic mysql-secret --from-literal=password='Sanket@123'` | Creates an Opaque Secret from an inline key=value | Quick secret (also `--from-file`) |
| `kubectl get secret mysql-secret -o yaml` | Shows the Secret; `data.password` is base64 | Inspect how it's stored |
| `kubectl get secret mysql-secret -o jsonpath='{.data.password}' \| base64 -d` | Decodes the value → plaintext | PROVE base64 = encoding, not encryption |
| `kubectl apply -f ecom-config.yml` | Creates/updates a ConfigMap | Externalize non-secret config |
| `kubectl get configmap ecom-config -o yaml` | Shows the ConfigMap (values in plaintext) | Verify keys |
| `kubectl exec deploy/product-category -- printenv \| grep PORT` | Lists env vars inside the pod | Confirm ConfigMap/Secret got injected |

> Inject: `envFrom.configMapRef` = all keys (bulk); `env[].valueFrom.configMapKeyRef` / `secretKeyRef` = one key. Env-injected needs a pod restart; volume-mounted config hot-updates. Spring relaxed-binding: env `SPRING_DATASOURCE_PASSWORD` overrides property `spring.datasource.password` (no rebuild).

---

## 13. StatefulSet & headless Service

| Command | What it does | When to use |
|---|---|---|
| `kubectl apply -f mysql-headless-service.yml` | Creates a headless Service (`clusterIP: None`) | Give a StatefulSet stable per-pod DNS |
| `kubectl apply -f mysql-statefulset.yml` | Creates the StatefulSet (stable names + volumeClaimTemplates) | Run a stateful workload the right way |
| `kubectl get statefulset` | Shows the StatefulSet + READY | Check rollout |
| `kubectl get pvc` | Shows `data-mysql-0` Bound (auto-made per pod) | Verify volumeClaimTemplates |
| `kubectl exec mysql-0 -- mysql ...` | Exec by the STABLE pod name (no random suffix) | The StatefulSet payoff |
| `getent hosts mysql-0.mysql.<ns>.svc.cluster.local` (in a pod) | Resolves the stable per-pod DNS name | Address a specific replica (primary/replica) |

> Deployment storage = 3 parts (separate PVC file → `volumes` nickname → `volumeMounts`); one shared PVC. StatefulSet = `volumeClaimTemplates` merges the PVC file + `volumes` and mints a PVC PER POD (`data-mysql-0`). `serviceName` must match the headless Service.

---

## 14. Persistence proof & rollout

| Command | What it does | When to use |
|---|---|---|
| `kubectl delete pod -l app=mysql` | Deletes the pod by LABEL (name has a random suffix) | Prove data survives a pod death |
| `kubectl get pods -l app=mysql --show-labels` | Shows the new pod + its labels (`pod-template-hash`) | Read the name: deploy-`rshash`-`podid` |
| `kubectl rollout restart deploy/product-category deploy/order-service` | Recreates pods to pick up new config/secret | After a ConfigMap/Secret change |

---

## Day 3 (Jul 8) — real errors decoded

- **`unknown field "spec.template.spec.containers[0].envFrom[0].name"`** → wrote `- ConfigMapRef:` (capital C — must be `configMapRef`) AND put `name:` at the wrong indent. Fix: `- configMapRef:` then `name: ecom-config` nested UNDER it (a child, not a sibling).

- **`error: unknown command "secret" for "kubectl"`** → ran `kubectl secret ...` (missing the verb). Fix: `kubectl get secret ...`.

- **`command not found: kube` / `get`** → typed `kube` or `get` alone. It's always the full `kubectl get ...`.

- **base64 lesson (not an error, the point of Task 1):** `kubectl get secret -o jsonpath='{.data.password}' | base64 -d` returns `Sanket@123` → a Secret is base64-ENCODED, not encrypted; protect with RBAC + encryption-at-rest + a secrets manager.

---

## 15. Health probes

| Command | What it does | When to use |
|---|---|---|
| `kubectl exec deploy/product-category -- curl -s localhost:8080/actuator/health/liveness` | Hit the app's health URL from inside the cluster | Verify actuator endpoints (local fails — no DB) |
| `kubectl get pods` (READY column) | `1/1` only when the **readiness** probe passes | Readiness working = `1/1`; `0/1 Running` = not ready |
| `kubectl describe pod <name>` (Liveness/Readiness/Startup lines) | Shows the probes registered on the container | Confirm probes are wired |
| `kubectl describe <type> <name>` | Full detail — need the TYPE (`pod`/`deploy`) first | `describe <name>` alone fails ("no resource type") |

> 3 probes: **startup** (boot grace; holds off the others) · **liveness** fail = restart · **readiness** fail = drop from Service Endpoints (no restart). Methods: `httpGet` / `tcpSocket` / `exec`. Never make liveness check the DB.

---

## 16. Resources, QoS & live usage (metrics-server)

| Command | What it does | When to use |
|---|---|---|
| `kubectl get pod -o custom-columns='NAME:.metadata.name,QOS:.status.qosClass'` | Print each pod's QoS class | Verify Guaranteed / Burstable / BestEffort |
| `kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml` | Install metrics-server | Enable `kubectl top` + HPA |
| `kubectl patch deployment metrics-server -n kube-system --type=json -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'` | Add the kind-required flag | metrics-server on kind (self-signed kubelet cert) |
| `kubectl top pod` / `kubectl top nodes` | Live CPU/memory per pod / per node | Right-size requests/limits; watch usage |
| `kubectl exec <pod> -- cat /sys/fs/cgroup/memory.current` | Container's exact RAM used (bytes), no metrics-server needed | Quick memory check inside a container |

> request = reserved (scheduler) · limit = max. **CPU over-limit → throttled; memory over-limit → OOMKilled (137 = 128+9 = SIGKILL).** `restartPolicy` (not the probe) is what restarts a dead container.

---

## 17. Endpoints (readiness → traffic)

| Command | What it does | When to use |
|---|---|---|
| `kubectl get endpoints <service>` (or `get endpointslice`) | The pod IPs currently receiving traffic (ready pods only) | Prove readiness gating: broken pod's IP disappears |

---

## 18. Init containers & Jobs / CronJobs

| Command | What it does | When to use |
|---|---|---|
| `kubectl get pods -w` (STATUS `Init:0/1`) | Watch the init-container phase before the app starts | Confirm an init container ran first |
| `kubectl logs <pod> -c <initContainer>` | Logs of a specific container (`-c`) in a multi-container pod | Read init/sidecar logs |
| `kubectl get jobs` | Jobs + `COMPLETIONS 1/1` | Check a Job finished |
| `kubectl get pods -l job-name=<job>` | The Job's pod (STATUS `Completed`) | A Job pod stops (vs Deployment's Running) |
| `kubectl logs job/<name>` | Logs of a Job's pod | See the backup output |
| `kubectl get cronjob` | CronJobs + schedule + last run | Check the schedule |
| `kubectl create job --from=cronjob/<name> <newname>` | Fire a CronJob's Job immediately | Test a CronJob without waiting for the clock |

> Job = run-to-completion (`restartPolicy: OnFailure`, `backoffLimit`). CronJob = Job on a `schedule` (`0 2 * * *` = 2AM daily) via `jobTemplate`. Init container = runs before the app to completion; sidecar = runs alongside the app for its whole life.

---

## Day 4 (Jul 9) — real errors decoded

- **`unknown field "...env[1].valueFrom.key/.name"`** → the `secretKeyRef` block had `name`/`key` at the same indent as `secretKeyRef:` (so they fell under `valueFrom`). Fix: indent `name`/`key` UNDER `secretKeyRef:`.

- **`mapping values are not allowed in this context`** (eureka) → a stray duplicate `startupProbe:` line pasted at a bad indent (a `key:` where YAML can't accept one). Fix: delete the stray line.

- **actuator `curl` fails locally (connection refused)** → NOT an error in the setup — the app can't reach `mysql` (cluster-only name) locally, so Flyway crashes it at boot before anything listens. Verify inside the cluster instead.

- **eureka showed `BestEffort`** → forgot to add/apply the `resources` block to `eureka-deployment.yml`. Add it + `apply` → `Burstable`.

- **`error: Metrics API not available` right after installing metrics-server** → it's still pulling its image / taking its first scrape. Wait ~30–60s (or `kubectl rollout status deploy/metrics-server -n kube-system`), then `kubectl top` works.

- **OOMKill (`Reason: OOMKilled, Exit Code: 137`)** → memory usage exceeded the `limits.memory` (set `64Mi` on purpose). `137 = 128 + 9` = SIGKILL by the kernel OOM killer. Fix: raise the limit (measured real need ≈ 383Mi).

---

## 19. External exposure — NodePort & Ingress

| Command | What it does | When to use |
|---|---|---|
| `kubectl port-forward svc/<svc> 8080:8080` | Temporary tunnel Mac→Service (only while running) | One-person debug; **not** how users connect |
| `kubectl expose deploy/<name> --type=NodePort --port=8080 --target-port=8080` | Quick imperative NodePort (or write a `type: NodePort` manifest with `nodePort: 30080`) | Open a fixed 30000–32767 port on every node |
| `kubectl get svc <svc>` (see `PORT(S) 8080:30080/TCP`) | Shows the `port:nodePort` mapping | Confirm the NodePort assigned |
| `docker exec ecom-control-plane curl -s localhost:30080/actuator/health` | Reach the NodePort **through** the kind node container | kind-Mac wrinkle: node isn't directly reachable from macOS |
| `kubectl get ingress` / `kubectl describe ingress <name>` | Ingress rules (host/path → Service) | L7 routing; **needs an Ingress Controller installed** |

> Service types stack: `LoadBalancer ⊃ NodePort ⊃ ClusterIP`. Three ports: **nodePort** (node) → **port** (Service) → **targetPort** (pod). **Service = L4 (routes by port); Ingress = L7 (routes by URL host/path) + TLS**, but does nothing without a controller (NGINX/Traefik/ALB).

---

## 20. Autoscaling — HPA & load test

| Command | What it does | When to use |
|---|---|---|
| `kubectl autoscale deploy/product-category --cpu-percent=50 --min=2 --max=4` | Create an HPA imperatively (or `autoscaling/v2` manifest) | Auto-scale replicas on CPU target |
| `kubectl get hpa -w` | Watch `TARGETS` (e.g. `99%/50%`) and `REPLICAS` change live | See the thermostat react to load |
| `kubectl describe hpa <name>` | Events: `New size: 4; reason: cpu resource utilization above target` | Explain WHY it scaled |
| `kubectl run load --image=busybox --restart=Never -- /bin/sh -c "while true; do wget -q -O- http://product-category:8080/...; done"` | Generate CPU load from inside the cluster | Trigger the HPA in a lab |
| `kubectl top nodes` / `docker stats` | Node's REAL capacity (kind node ≈ 3.83 GiB, not the Mac's 8 GB) | Understand the scheduling ceiling |

> `desiredReplicas = ceil(current × currentUtil / target)`. HPA scale-up is **rate-limited (doubles)**, not an instant jump. **HPA adds pods, NOT nodes** — when a pod goes `Pending / Insufficient memory`, that's where a **Cluster Autoscaler / Karpenter** would add an EC2 node. Set `maxReplicas` to the node's REAL capacity (a safety guardrail, not just cost).

---

## 21. Rolling updates & rollback

| Command | What it does | When to use |
|---|---|---|
| `kubectl rollout status deploy/<name>` | Blocks until the roll finishes (or stalls) | Confirm a deploy went healthy |
| `kubectl rollout history deploy/<name>` | List revisions (old ReplicaSets kept at 0/0) | See what you can roll back to |
| `kubectl rollout undo deploy/<name>` | Instant rollback to previous revision (zero-downtime) | A bad build shipped |
| `kubectl rollout restart deploy/<name>` | Recreate all pods, SAME image (new pods) | Pick up a changed ConfigMap/Secret; cycle pods |
| `kubectl get rs` (see `pod-template-hash`, old RS 0/0) | The ReplicaSets behind the rolling update | Watch new RS scale up as old scales down |

> Roll triggers = **pod template change + `apply`** (new version) OR `rollout restart` (same version). Changing `replicas`/`strategy` alone does NOT roll. **Zero-downtime = `maxUnavailable: 0` + `maxSurge: 1`** (default is `RollingUpdate 25%/25%`). `Recreate` = kill-all-then-start (deliberate downtime). The **readiness probe gates it** — a broken build never becomes Ready, so it never replaces the running version (rollout just stalls).

---

## 22. Scheduling — taints, node labels & affinity

| Command | What it does | When to use |
|---|---|---|
| `kubectl taint nodes <node> demo=true:NoSchedule` | NODE repels pods without a matching toleration | Reserve a node (e.g. GPU, control-plane) |
| `kubectl taint nodes <node> demo=true:NoSchedule-` | Remove the taint (trailing `-`) | Undo |
| `kubectl label nodes <node> disktype=ssd` | Add a label a pod's node affinity can match | Steer pods to node types |
| `kubectl get nodes --show-labels` | See node labels | Find the label to target |
| `kubectl describe pod <pod>` (Events: `untolerated taint` / `didn't match node affinity` / `didn't match pod anti-affinity rules`) | The exact reason a pod is `Pending` | Decode a scheduling failure |

> **Taint = node repels** (toleration = the pass; ALLOWS, doesn't FORCE). Effects: `NoSchedule` / `PreferNoSchedule` / `NoExecute` (evicts). **Node affinity = pod picks a node by label** (`required…` = hard, `preferred…` = soft; `nodeSelector` = the simple form). **Pod anti-affinity + `topologyKey: kubernetes.io/hostname` = spread replicas across nodes (HA)** — on 1 node the 2nd replica stays `Pending`.

---

## 23. DaemonSet — one pod per node

| Command | What it does | When to use |
|---|---|---|
| `kubectl get daemonset -A` (or `-n kube-system`) | DaemonSets + `DESIRED = node count` | See that `kube-proxy` & `kindnet` ARE DaemonSets |
| `kubectl apply -f demo-agent-ds.yml` (kind `DaemonSet`, **no `replicas`**) | One pod on every node, automatically | Node-level agents: logs (Fluent Bit), metrics (node-exporter) |

> Deployment = N replicas anywhere; **DaemonSet = exactly one per node** (add a node → it gets a pod automatically). Real DaemonSets carry **tolerations** so they also run on tainted control-plane nodes.

---

## 24. Namespace budgets — ResourceQuota & LimitRange

| Command | What it does | When to use |
|---|---|---|
| `kubectl apply -f quota.yml` (kind `ResourceQuota`, `spec.hard`) | Cap the namespace TOTAL (requests/limits + object counts) | Multi-tenant fairness |
| `kubectl describe resourcequota <name>` | The **Used vs Hard** table (e.g. `requests.memory 1712Mi / 6Gi`, `pods 5/20`) | See the namespace's live budget |
| `kubectl apply -f limitrange.yml` (kind `LimitRange`, `default`/`defaultRequest`/`max`/`min`) | Per-container defaults + min/max bounds | Auto-fill missing requests/limits; cap sizes |
| `kubectl describe limitrange <name>` | The default/min/max rules | Confirm the bounds |

> **ResourceQuota = namespace total ceiling** (once set, every new pod MUST declare requests/limits or it's rejected). **LimitRange = per-container defaults (auto-injected — annotation `LimitRanger plugin set: …`) + min/max** (a pod over `max` is rejected: *"maximum memory usage per Container is 1Gi, but limit is 2Gi"*). Together = multi-tenancy.

---

## Day 5 (Jul 10) — real errors & incidents decoded

- **`curl localhost:8080` → `Connection refused` after Ctrl-C** → the port-forward is only a tunnel; killing it removes the only path. A ClusterIP Service is internal-only — expected, not a bug.

- **Can't `curl 172.19.0.2:30080` from the Mac** → the kind node is a container inside Docker's Linux VM; the node IP isn't routable from macOS. Reach it **through** the node: `docker exec ecom-control-plane curl localhost:30080` (or use kind `extraPortMappings`).

- **HPA load test → 8th pod `Pending`: `0/1 nodes are available: 1 Insufficient memory`** → node had `3702Mi (94%)` **requested** (not used — the scheduler counts reservations). HPA can't add nodes; this is the Cluster-Autoscaler boundary. Fix in the lab: `maxReplicas: 4` (fits the node) + scale back to 2.

- **The cascade / death-spiral** → CPU-starved node made 6 JVMs boot slowly → `timeoutSeconds: 1` liveness probes on eureka's heavy `/` dashboard timed out → kubelet killed **healthy** pods → restarts → more CPU demand → HPA wanted MORE. `Running` ≠ `Ready`. Fix: `timeoutSeconds: 5` + more CPU headroom + a sane `maxReplicas`.

- **`too many requests` / pod stuck `Pending` with free-looking resources** → check `kubectl describe pod` Events for `untolerated taint`, `didn't match node affinity`, or `didn't match pod anti-affinity rules` — a placement rule, not a capacity problem.

- **`pods "toobig" is forbidden: maximum memory usage per Container is 1Gi, but limit is 2Gi`** → the LimitRange `max` rejected it at creation (the pod never exists). Working as intended.

---

## 25. Troubleshooting — the break-it loop & the 5 classic failures

| Command | What it does | When to use |
|---|---|---|
| `kubectl get pods` | STATUS + RESTARTS | Step 1: classify which of the ~5 failures it is |
| `kubectl describe pod <pod>` | Events (bottom) + each container's Last State / Reason / Exit Code | Step 2: THE first move — cracks image/schedule/config/OOM |
| `kubectl logs <pod> --previous` (`-p`) | Logs of the **dead previous** instance of a restarting container | CrashLoopBackOff — the death message is in the corpse |
| `kubectl logs <pod> -c <container>` | Logs of a **specific container** in a multi-container pod | Init hang / sidecar — aim at the init container by name |
| `kubectl exec -it <healthy-pod> -- sh` | Shell inside a running pod | Step 4: live proof (`nc -z mysql 3306`, `env|grep …`) |
| `kubectl run <name> --image=<img> --restart=Never` | One-off throwaway pod | Reproduce a failure (bad image / bad config) in isolation |
| `kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- sh -c 'nslookup <name>'` | Ephemeral DNS test (auto-deletes) | Prove a name resolves (or NXDOMAIN) from inside the cluster |
| `kubectl scale statefulset mysql --replicas=0` / `=1` | Take a dependency down / up | Simulate a DB outage (drives the Init hang) |
| `kubectl rollout restart deployment <name>` | Recreate pods (same image) | Force a fresh pod to re-run its init gate |

> **The map:** `ImagePullBackOff`/`CreateContainerConfigError` → **describe → Events** (no logs); `CrashLoopBackOff` → **logs --previous**; `Init:0/1` → **logs -c \<init\>**; `Pending` → **describe → Events** (schedule OR image/config); `OOMKilled` (137) → **describe → Last State**. **Exit codes:** 0 clean · 1 app error · 137 SIGKILL/OOM · 143 SIGTERM · 139 segfault. **`--previous` = which dead instance (time); `-c` = which container (space).**

---

## Day 6 (Jul 11) — real errors decoded

- **`CrashLoopBackOff` + `java.net.UnknownHostException: wrong-mysql-host`** → a bad datasource URL. Read the **LAST `Caused by:`** in `logs --previous` for the true root cause (Spring stack traces are onion-layered; the bottom line is the real one). `CrashLoopBackOff` = process exits → kubelet restarts (`restartPolicy: Always`) → waits an exponentially-growing delay (10→20→40s…→5min cap) so it doesn't hot-loop.

- **`nc: bad address 'mysql'` inside an init container** → a **headless** service with **0 pods** = empty EndpointSlice = **no DNS record** = the name won't resolve at all. (A normal ClusterIP service would resolve to its stable VIP and give "connection refused" instead — that difference *proves* headless.)

- **`Init:0/1` forever** → an init container's wait-loop never passes (dependency down). It's **not** a crash (nothing exits), so no restart/backoff — a silent freeze. Read it with **`logs -c <initContainer>`**, NOT `--previous` (there's no dead instance; `--previous` errors with "previous terminated container not found"). `describe` shows `Initialized: False` + app container Waiting `PodInitializing` with empty Container ID.

- **`pull access denied, repository does not exist or may require authorization` (ImagePullBackOff)** → a bad tag **OR** a private repo with no `imagePullSecret` (deliberately ambiguous). Note Kubernetes expands a bare name to **`docker.io/library/<name>`** (Docker Hub) — `kind load`ed local images aren't on Docker Hub, so a not-loaded tag falls back to Hub and fails. No app logs — answer is in `describe → Events`.

- **`Error: configmap "X" not found` (CreateContainerConfigError)** → a referenced ConfigMap/Secret/key is missing. The image pulls fine (there's a `Pulled` success event) but **config assembly** fails one step later. `Optional: false` = required; set `optional: true` to make a missing ref non-fatal. No logs — answer in `describe → Events`.

---

## 26. Readiness → endpoints (routing)

| Command | What it does | When to use |
|---|---|---|
| `kubectl get pods` (READY `0/1`, STATUS `Running`) | Running but NOT Ready | Spot a readiness failure (no restart) |
| `kubectl get endpoints <svc>` | The **routable** (ready) pod IPs — `<none>` if all not-ready | Quick "is my Service getting traffic?" check |
| `kubectl get endpointslice -l kubernetes.io/service-name=<svc> -o yaml` | Full slice incl per-endpoint `conditions.ready` | See `ready: false` on a not-ready pod (slice KEEPS it, flagged) |
| `kubectl get pods -o wide` | Adds the pod IP column | Map a slice's IP back to a pod name |

> `get endpointslices` **lists** not-ready pods (with `ready: false`); the legacy `get endpoints` shows only **ready** ones (`<none>` when none). Slices are named `<svc>-<random>` (a Service can have many — sharded ~100 endpoints each). A **label** is a tag, not a name; the Deployment selector (manage) and Service selector (route) both use the same tag independently.

---

## 27. Scheduling & node capacity (Pending)

| Command | What it does | When to use |
|---|---|---|
| `kubectl describe pod <pod>` (`Node: <none>`, `PodScheduled: False`, `FailedScheduling`) | The scheduler's decision + reason | Diagnose a never-scheduled `Pending` pod |
| `kubectl describe node <node>` | `Capacity` / `Allocatable` + the "Allocated resources" (Requests) table | Prove `pod.requests > allocatable − already-requested` |
| `kubectl top nodes` | Live node usage | Sanity-check real headroom |

> Scheduler places a pod only if `requests ≤ (Allocatable − already-requested)` — it counts **reservations, not usage**. `Allocatable = Capacity − system/kube-reserved` (equal on kind). "preemption not helpful" = even evicting everything wouldn't fit. `describe node` also lists the control-plane pods (etcd/apiserver/scheduler/…).

---

## 28. PodDisruptionBudget & graceful shutdown

| Command | What it does | When to use |
|---|---|---|
| `kubectl apply -f pdb.yml` (kind `PodDisruptionBudget`, `spec.minAvailable`) | Cap voluntary evictions | Protect an app during drains/upgrades |
| `kubectl get pdb <name>` (read `ALLOWED DISRUPTIONS`) | `= currentHealthy − minAvailable` | The live number a `drain` obeys |
| `kubectl patch pdb <name> --type=merge -p '{"spec":{"minAvailable":1}}'` | Change the floor in place | Watch ALLOWED DISRUPTIONS move |
| `time kubectl delete pod <pod>` | Measure a pod's real shutdown duration | Decide if `preStop` is even needed (ours ≈ 6s) |

> PDB guards **voluntary** disruptions only (drain/evict) — NOT crashes/OOM. `preStop: ["sh","-c","sleep 10"]` + `terminationGracePeriodSeconds: 30` = graceful shutdown; the grace period is a **deadline** (SIGTERM → wait UP TO 30s → SIGKILL only if still alive). **OOMKill bypasses it entirely** (instant kernel SIGKILL). ⚠️ Don't `kubectl drain` a single-node cluster.

---

## 29. Debug a slim pod — ephemeral containers

| Command | What it does | When to use |
|---|---|---|
| `kubectl exec -it <pod> -- curl …` (may fail: `curl: not found`) | Try the app's own tools | Slim/distroless images have no shell/curl |
| `kubectl debug -it <pod> --image=nicolaka/netshoot --target=<container> --profile=general` | Inject a tool-packed **ephemeral container** into a live pod | Debug without rebuilding or restarting |
| (inside) `curl localhost:8080/…` · `nslookup mysql` · `nc -zv mysql 3306` · `ps aux` | Test the app from *inside* its namespaces | localhost = the app (shared network); `ps` sees the app's PID 1 (shared process via `--target`) |

> Ephemeral containers share the pod's **network** (localhost = the app) and, with `--target`, the container's **process** namespace. They do **NOT** restart the pod (safe on prod). Each `kubectl debug` adds a new `debugger-xxxxx` (can't be removed). First `netshoot` pull is big (~300MB) — wait for it, don't Ctrl-C.

---

## Day 6 (Jul 11) — more errors & gotchas decoded

- **`Running` but `0/1` and the Service returns nothing** → readiness failing. The pod's IP is still IN the EndpointSlice but flagged `ready: false` (kube-proxy skips it). `get endpoints <svc>` → `<none>`. Not a crash — no restart.

- **`get endpointslice <podname>` → NotFound** → slices are named after the **Service** (`<svc>-random`), not pods. Look them up with `-l kubernetes.io/service-name=<svc>`.

- **`apply` says `configured` but nothing rolls** → the change wasn't an *effective* template change (e.g. setting a field to its default). `apply` still updates the `last-applied-configuration` annotation → `configured`. Verify a field landed via `-o yaml`; force a cycle with `kubectl rollout restart` (which ignores your file and stamps a timestamp).

- **`-XX:MaxRAMPercentage` set but still OOMKilled** → it sizes only the **heap**; a Spring Boot app's non-heap floor (metaspace + ~200 threads + code cache + native) is ~200Mi+, so a 128Mi limit can't hold it regardless. Raise the limit to ≥ real footprint (~383Mi → use 512Mi).

- **`CrashLoopBackOff` with `Last State: OOMKilled/137`** → CrashLoopBackOff is only the loop wrapper; the real cause is in **Last State → Reason**. OOM dies silently (log cuts off); an app error dies loudly (stack trace, Exit 1).

- **`time kubectl delete pod` ≈ 6s** → the app shuts down gracefully on SIGTERM well within the 30s grace; `preStop` (which only helps the endpoint-removal race) isn't needed on a single-node, no-traffic cluster. Measure before adding it.

- **stray shell commands pasted INTO a YAML file** (`kubectl … ` at the top) → invalid manifest. Clean the file; `kubectl apply` will parse-error and point at the line.
