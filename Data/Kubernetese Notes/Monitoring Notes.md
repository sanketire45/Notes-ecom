# Kubernetes Monitoring — Prometheus & Grafana (masterclass notes)

> **What this is:** my step-by-step, plain-language guide to monitoring a Kubernetes cluster with the
> **kube-prometheus-stack** (Prometheus + Grafana + Alertmanager + exporters). Built from a real setup I
> ran (minikube on an EC2 Ubuntu box). Covers the concepts, the exact commands, the gotchas I hit, the
> industry reality, and an interview Q&A. Part of the DevOps stack ON TOP of Kubernetes (goes with Helm,
> CI/CD, GitOps).

---

## 0. Why monitoring even exists (the problem)
Once my app is running on Kubernetes, I'm **blind**. Is it slow? Is memory creeping up? Is a pod quietly
restarting every 10 minutes? Is the node about to run out of disk? Without monitoring I only find out when a
user complains — or when it's already down.

**Monitoring gives the cluster a dashboard** — like the gauges in a car (speed, fuel, engine temp). You
watch the numbers, spot trouble early, and get **alerted** before it becomes an outage. The one-liner:
**"you can't fix what you can't see."**

**Interview line:** *"Monitoring turns a black-box cluster into something observable — I collect metrics
over time, visualise them, and alert on them, so I catch problems (latency, memory leaks, crash loops,
disk pressure) before users do."*

---

## 1. The 3 pillars of observability (know this — it's a guaranteed interview question)
"Observability" = being able to understand what's happening inside a system from the outside. It has
**three pillars**:
1. **Metrics** — numbers over time (CPU %, request count, memory used). Cheap, great for dashboards +
   alerts. → **Prometheus** (this doc).
2. **Logs** — text lines of what happened (`ERROR: connection refused`). → **Loki**, or the **ELK/EFK**
   stack (Elasticsearch + Kibana).
3. **Traces** — the path of ONE request across many services (order → product → mysql, with timing at each
   hop). → **Jaeger** / **Tempo** (OpenTelemetry).

**Prometheus + Grafana handles the METRICS pillar.** (Grafana can also show logs/traces if you add Loki/
Tempo — that's why teams standardise on Grafana as the single "single pane of glass".)

---

## 2. What to monitor (the frameworks interviewers love)
- **The 4 Golden Signals** (Google SRE) — the four things to watch on any service:
  **Latency** (how slow), **Traffic** (how much load), **Errors** (how many failures), **Saturation**
  (how full — CPU/memory/disk).
- **RED method** (for request-driven services): **R**ate, **E**rrors, **D**uration.
- **USE method** (for resources like nodes/disks): **U**tilization, **S**aturation, **E**rrors.

If someone asks "what would you monitor?", answer with the **4 golden signals** — it shows you think like
an SRE, not just "CPU and memory."

---

## 3. The stack — what `kube-prometheus-stack` actually installs
The magic of the `kube-prometheus-stack` Helm chart is that **ONE install gives you the whole monitoring
system** — six pieces that fit together. Know what each does:

| Piece | Plain-words job | Analogy |
|---|---|---|
| **Prometheus** | the **metrics database + collector** — pulls metrics every ~15s and stores them as time-series; query with **PromQL** | the nurse who walks around taking everyone's vitals and writing them in a logbook |
| **Grafana** | the **dashboards** — draws the metrics as graphs | the wall of screens showing the vitals |
| **Alertmanager** | **fires alerts** (Slack/email/PagerDuty) when a metric crosses a threshold; dedupes, groups, silences | the alarm that pages the doctor when a vital goes critical |
| **node-exporter** | a **DaemonSet** (one per node) exposing **node/OS metrics** — CPU, RAM, disk, network per machine | the sensor bolted onto each machine |
| **kube-state-metrics** | exposes **Kubernetes object state** — pod phase, deployment replicas, restarts, PVC status | the clipboard tracking every object's status |
| **Prometheus Operator** | **manages** Prometheus/Alertmanager for you via simple config objects (CRDs like `ServiceMonitor`, `PrometheusRule`) — so you never hand-edit prometheus.yml | the manager who configures everything from a request form |

**node-exporter vs kube-state-metrics** (classic interview trap): node-exporter = **the machines'** health
(is the *node* out of RAM?); kube-state-metrics = **Kubernetes' view** (is the *deployment* missing
replicas? is a *pod* CrashLooping?). Different layers.

---

## 4. How Prometheus works (the important mechanism)
**Prometheus PULLS, it doesn't wait to be pushed.** Every ~15 seconds it does an HTTP GET on each target's
**`/metrics`** endpoint (a plain text page of numbers) and stores what it reads. Your app/exporter just
**exposes** `/metrics`; Prometheus comes and **scrapes** it.

**Why pull (not push)?**
- Prometheus controls the timing (consistent scrape interval).
- If a scrape **fails**, Prometheus instantly knows that target is **DOWN** (a free health signal).
- Easy **service discovery** — it asks the Kubernetes API "what pods/services are there?" and scrapes them
  automatically as they come and go.
- (Push exists too, via **Pushgateway**, but only for **short-lived batch jobs** that die before a scrape
  could catch them.)

**How it finds targets on Kubernetes (Operator way):** you don't edit config files. You create a
**`ServiceMonitor`** (a small CRD) that says *"scrape the `/metrics` of any Service with this label"* — the
Operator notices it and reconfigures Prometheus. Declarative, GitOps-friendly. (There's also `PodMonitor`
for pods directly.)

**Storage reality:** Prometheus stores data **locally on its own disk**, and is **single-node** by default
(not HA, limited retention ~15 days). For long-term storage, HA, and a global view across clusters, teams
add **Thanos** or **Cortex/Mimir** (see §11).

---

## 5. Metric types (you'll be asked this)
Every Prometheus metric is one of four types:
- **Counter** — only ever goes **up** (resets to 0 on restart). E.g. `http_requests_total`,
  `errors_total`. Like a car's **odometer**. You almost always wrap it in `rate()` to get per-second.
- **Gauge** — goes **up and down**. E.g. `memory_usage_bytes`, `pods_running`, `temperature`. Like a
  **fuel gauge**.
- **Histogram** — buckets observations (e.g. request durations into `<0.1s`, `<0.5s`, `<1s`…). Lets you
  compute **percentiles** (p95/p99 latency) on the Prometheus side.
- **Summary** — similar, but percentiles are computed **client-side**. (Histogram is usually preferred.)

---

## 6. PromQL — a quick taste (Prometheus' query language)
You type these in the Prometheus UI (`:9090`) or in Grafana panels:
```promql
up                                              # 1 if a target is up, 0 if down
rate(http_requests_total[5m])                   # requests per second, averaged over 5 min (counter → rate)
sum by (pod) (container_memory_working_set_bytes) # memory per pod
100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])))  # node CPU % used
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))  # p95 latency
```
Key idea: **`rate(counter[5m])`** turns an ever-increasing counter into a meaningful per-second number.

---

## 7. Step-by-step: install the whole stack (my real commands, cleaned up)
**Prereqs:** a running cluster (I used **minikube** with the **docker** driver on an EC2 Ubuntu box, 6 GB /
2 CPU), plus **Helm** and **kubectl** installed.
```bash
# minikube needed a driver — installed docker first, then:
minikube start --driver=docker --memory=6000 --cpus=2
```

**1) Make a namespace** (keep monitoring separate from apps):
```bash
kubectl create namespace monitoring
```

**2) Add the Helm repo** (where the chart lives) and refresh:
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

**3) Install the ENTIRE stack with one Helm command** (Prometheus + Grafana + Alertmanager + exporters +
operator — all of §3 at once):
```bash
helm install prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.service.type=NodePort    --set grafana.service.nodePort=31000 \
  --set prometheus.service.type=NodePort --set prometheus.service.nodePort=30090
```
> This is *the* payoff of Helm: a huge, wired-together system installed and configured from one line.
> `--set … NodePort` just exposes Grafana + Prometheus on fixed node ports so they're reachable.

**4) Check it came up:**
```bash
kubectl get pods -n monitoring     # alertmanager, prometheus, grafana, operator, kube-state-metrics, node-exporter — all Running
kubectl get svc  -n monitoring     # see the grafana (31000) + prometheus (30090) NodePorts
```

---

## 8. Access Grafana + Prometheus
**Get the Grafana admin password** (the chart auto-generates it into a Secret; user is `admin`):
```bash
kubectl get secret prometheus-stack-grafana -n monitoring \
  -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```
(base64 again — remember, Secrets are only *encoded*, not encrypted.)

**Reach the UIs.** On a cloud VM, `port-forward` with **`--address=0.0.0.0`** so it binds to *all* network
interfaces (not just the VM's own localhost) — then you hit it via the **VM's public IP** (with the
security group / firewall opened for those ports). Run each in the background with `&`:
```bash
kubectl port-forward svc/prometheus-stack-grafana 3000:80 -n monitoring --address=0.0.0.0 &
# → Grafana at  http://<EC2-public-ip>:3000   (login: admin / <the decoded password>)

kubectl port-forward svc/prometheus-stack-kube-prom-prometheus 9090:9090 -n monitoring --address=0.0.0.0 &
# → Prometheus at  http://<EC2-public-ip>:9090
```
- **Grafana** = the pretty dashboards. **Prometheus** (`:9090`) = the raw query UI + "Status → Targets"
  (see everything it's scraping and whether each is UP).

---

## 9. Grafana — the dashboards
- Grafana connects to a **data source** — here, Prometheus (the chart wires this up automatically).
- Grafana runs **PromQL** queries against Prometheus and draws the results as panels.
- The **kube-prometheus-stack ships dozens of pre-built dashboards** (cluster overview, node health, pod
  CPU/memory, etc.) — you get a full Kubernetes cockpit out of the box (left menu → Dashboards).
- You can import community dashboards by **ID** from grafana.com (e.g. "Node Exporter Full" = 1860).
- **Data source vs dashboard:** the data source is *where the numbers come from* (Prometheus); a dashboard
  is *how you draw them*. One Grafana can point at many data sources (Prometheus for metrics, Loki for
  logs) — the single pane of glass.

---

## 10. Alerting (the part that wakes you up)
- You write **alert rules** as a **`PrometheusRule`** CRD — a PromQL expression + a threshold + a duration,
  e.g. *"if a pod's memory > 90% of its limit for 5 minutes, fire `HighMemory`."*
- Prometheus evaluates the rule; when it trips, it hands the alert to **Alertmanager**.
- **Alertmanager** does the human-facing part: **groups** related alerts, **dedupes** them, **silences**
  during maintenance, and **routes** them to **Slack / PagerDuty / email / Opsgenie**.
- So: **Prometheus decides *when* to alert; Alertmanager decides *who* gets told and *how*.**

---

## 11. Industry reality (so I don't over-value the toy)
- **Prometheus is single-node by default** (local storage, ~15-day retention, no HA). For real scale you add:
  - **Thanos** or **Cortex / Grafana Mimir** → long-term storage (S3), high availability, and a **global
    view** across many clusters.
- **Managed options** (less ops):
  - **Amazon Managed Service for Prometheus (AMP)** + **Amazon Managed Grafana (AMG)** — the AWS way.
  - **Grafana Cloud** — hosted Prometheus/Loki/Tempo/Grafana.
- **How apps expose metrics:** libraries (Micrometer for Spring Boot → `/actuator/prometheus`, prom-client
  for Node) publish `/metrics`; then a `ServiceMonitor` tells Prometheus to scrape them. (My Spring
  services would expose `/actuator/prometheus` via `micrometer-registry-prometheus`.)
- **kube-prometheus-stack is the de-facto standard** for self-hosted K8s monitoring — knowing it is
  directly employable.

---

## 12. Gotchas I actually hit (real errors, decoded)
- **`helm install … Error: namespaces "monitoring" not found`** → I ran the install before the namespace
  existed (and had typo'd `namesapce`/`namspace` earlier so it never got created). Fix: create the
  namespace first — or just add **`--create-namespace`** to the `helm install`.
- **`kubectl create namspace`** / **`namesapce`** → typos; the command is `namespace`. (Spelling matters.)
- **`-0` vs `-o`** → `kubectl get secret … -0 …` failed; the flag is **`-o`** (output).
- **`prometheus-stac-grafana` / `graphana`** → typo'd resource names → `NotFound`. Copy names from
  `kubectl get svc` exactly.
- **`port-forward … bind: address already in use`** → I'd already started a port-forward on that port in
  the background (`&`). One listener per port — kill the old job (`jobs` → `kill %1`) or use a new port.
- **`--address=0.0.0.0`** was required to reach the UI from my laptop — without it, port-forward only
  listens on the VM's localhost, unreachable from outside. (And the EC2 **security group** must allow the
  port.)
- **minikube `DRV_NOT_DETECTED`** → no container driver installed; I had to `apt-get install docker.io`,
  add my user to the `docker` group (`usermod -aG docker $USER && newgrp docker`), *then* `minikube start`.
- **`kubectl not found`** after `minikube start` → minikube doesn't install a standalone kubectl; I
  installed `kubectl` separately (or use `minikube kubectl -- …`).

---

## 13. Interview Q&A (the crammable set)
- **What is Prometheus?** A **pull-based** metrics system: a time-series database that **scrapes** `/metrics`
  endpoints on a schedule, stored + queried with **PromQL**.
- **Pull vs push, and why pull?** Prometheus pulls (scrapes) targets → it controls timing, gets a free
  "is it up?" signal when a scrape fails, and auto-discovers targets. Push (via **Pushgateway**) is only
  for short-lived batch jobs.
- **What's in kube-prometheus-stack?** Prometheus + Grafana + Alertmanager + **node-exporter** +
  **kube-state-metrics** + the **Prometheus Operator**.
- **node-exporter vs kube-state-metrics?** node-exporter = **node/OS** metrics (CPU/RAM/disk of the
  machine); kube-state-metrics = **Kubernetes object** state (pod phase, replicas, restarts).
- **What is the Prometheus Operator / ServiceMonitor?** The Operator manages Prometheus via CRDs; a
  **ServiceMonitor** declaratively says "scrape this Service's `/metrics`" — no hand-editing config.
- **Metric types?** counter (up-only), gauge (up/down), histogram + summary (for percentiles).
- **How do you alert?** A **PrometheusRule** (PromQL + threshold) fires an alert → **Alertmanager** groups/
  dedupes/routes it to Slack/PagerDuty. Prometheus = when; Alertmanager = who/how.
- **4 golden signals?** Latency, Traffic, Errors, Saturation.
- **3 pillars of observability?** Metrics (Prometheus), Logs (Loki/ELK), Traces (Jaeger/Tempo).
- **What is Grafana?** Visualization — dashboards over data sources (Prometheus/Loki), the "single pane of
  glass." It doesn't store metrics; it queries them.
- **Prometheus limits / scaling?** Single-node, local storage, limited retention → use **Thanos / Mimir**
  for HA + long-term + global view, or managed **AMP/Grafana Cloud**.
- **How does a Spring Boot app expose metrics?** `micrometer-registry-prometheus` → `/actuator/prometheus`,
  then a ServiceMonitor scrapes it.

---

## One-line summary
> **Prometheus scrapes `/metrics` from your nodes (node-exporter), your K8s objects (kube-state-metrics),
> and your apps every ~15s and stores them as time-series. Grafana draws them as dashboards. Alertmanager
> pages you when a rule trips. The `kube-prometheus-stack` Helm chart installs all of it in one command.
> That's the metrics pillar of observability — pair it with Loki (logs) and Tempo (traces) for the full
> picture.**
