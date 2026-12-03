# Grafana Dashboard Catalog — panel inventory

**Captured:** 2026-11-10, EKS cluster `ecom` (region us-east-2)
**Source:** Live Grafana (`kube-prom-stack-grafana`) via Grafana HTTP API, auth = admin/prom-operator
**Why:** Reference so troubleshooting / failure-lab notes point at REAL panels, not invented ones.
**How to refresh:**
```
kubectl port-forward -n observability svc/kube-prom-stack-grafana 3000:80 &
PASS=$(kubectl get secret -n observability kube-prom-stack-grafana -o jsonpath='{.data.admin-password}' | base64 -d)
curl -s -u "admin:$PASS" "http://localhost:3000/api/search?type=dash-db"   # list
curl -s -u "admin:$PASS" "http://localhost:3000/api/dashboards/uid/<UID>"  # fetch one
```
Script that generated the panel list below: `scripts/` (not committed; see session scratchpad extract_panels.py).

**Coverage:** 25 dashboards — kube-prometheus-stack built-ins + 2 custom (`ecom-golden-signals`, `ecom-slo`).

---

## Alertmanager / Overview (uid=alertmanager-overview)

### ROW: Alerts
  - **Alerts**
  - **Alerts receive rate**
### ROW: Notifications
  - **$integration: Notifications Send Rate**
  - **$integration: Notification Duration**

## CoreDNS (uid=vkQ0UHxik)

- **Requests (total)**
- **Requests (by qtype)**
- **Requests (by zone)**
- **Requests (DO bit)**
- **Requests (size, udp)**
- **Requests (size,tcp)**
- **Responses (by rcode)**
- **Responses (duration)**
- **Responses (size, udp)**
- **Responses (size, tcp)**
- **Cache (size)**
- **Cache (hitrate)**

## Golden Signals — Ecom Services (uid=ecom-golden-signals)

- **Request Rate**
- **Error Rate (5xx %)**
- **p99 Latency**
- **Request Latency (p50 / p95 / p99)**
- **JVM Memory Used**
- **GC Time (rate)**
- **Replicas (Available / Desired)**
- **Pod CPU**
- **Pod Memory (Working Set)**
- **DB Pool Used %**
- **DB Pool connections (active / idle / pending)**
- **DB Pool pending waits**

## SLO — Ecom Services (uid=ecom-slo)

- **Current compliance — $service / $slo (30d)**
- **Target — $slo**
- **Error Budget Remaining**
- **Burn Rate (1h)**
- **$slo compliance over time (1h window)**
- **Burn rate — all windows**

## Grafana Overview (uid=6be0s85Mk)

- **Firing Alerts**
- **Dashboards**
- **Build Info**
- **RPS**
- **Request Latency**

## Kubernetes / API server (uid=09ec8aa1e996d6ffcd6817bbaff4db1b)

- **Notice**
- **Availability (30d) > 99.000%**
- **ErrorBudget (30d) > 99.000%**
- **Read Availability (30d)**
- **Read SLI - Requests**
- **Read SLI - Errors**
- **Read SLI - Duration**
- **Write Availability (30d)**
- **Write SLI - Requests**
- **Write SLI - Errors**
- **Write SLI - Duration**
- **Work Queue Add Rate**
- **Work Queue Depth**
- **Work Queue Latency**
- **Memory**
- **CPU usage**
- **Goroutines**

## Kubernetes / Compute Resources /  Multi-Cluster (uid=b59e6c9f2fcbe2e16d77fc492374cc4f)

- **CPU Utilisation**
- **CPU Requests Commitment**
- **CPU Limits Commitment**
- **Memory Utilisation**
- **Memory Requests Commitment**
- **Memory Limits Commitment**
- **CPU Usage**
- **CPU Quota**
- **Memory Usage (w/o cache)**
- **Memory Requests by Cluster**

## Kubernetes / Compute Resources / Cluster (uid=efa86fd1d0c121a26444b636a3f509a8)

- **CPU Utilisation**
- **CPU Requests Commitment**
- **CPU Limits Commitment**
- **Memory Utilisation**
- **Memory Requests Commitment**
- **Memory Limits Commitment**
- **CPU Usage**
- **CPU Quota**
- **Memory**
- **Memory Requests by Namespace**
- **Current Network Usage**
- **Receive Bandwidth**
- **Transmit Bandwidth**
- **Average Container Bandwidth by Namespace: Received**
- **Average Container Bandwidth by Namespace: Transmitted**
- **Rate of Received Packets**
- **Rate of Transmitted Packets**
- **Rate of Received Packets Dropped**
- **Rate of Transmitted Packets Dropped**
- **IOPS(Reads+Writes)**
- **ThroughPut(Read+Write)**
- **Current Storage IO**

## Kubernetes / Compute Resources / Namespace (Pods) (uid=85a562078cdf77779eaa1add43ccec1e)

- **CPU Utilisation (from requests)**
- **CPU Utilisation (from limits)**
- **Memory Utilisation (from requests)**
- **Memory Utilisation (from limits)**
- **CPU Usage**
- **CPU Quota**
- **Memory Usage (w/o cache)**
- **Memory Quota**
- **Current Network Usage**
- **Receive Bandwidth**
- **Transmit Bandwidth**
- **Rate of Received Packets**
- **Rate of Transmitted Packets**
- **Rate of Received Packets Dropped**
- **Rate of Transmitted Packets Dropped**
- **IOPS(Reads+Writes)**
- **ThroughPut(Read+Write)**
- **Current Storage IO**

## Kubernetes / Compute Resources / Namespace (Workloads) (uid=a87fb0d919ec0ea5f6543124e16c42a5)

- **CPU Usage**
- **CPU Quota**
- **Memory Usage**
- **Memory Quota**
- **Current Network Usage**
- **Receive Bandwidth**
- **Transmit Bandwidth**
- **Average Container Bandwidth by Workload: Received**
- **Average Container Bandwidth by Workload: Transmitted**
- **Rate of Received Packets**
- **Rate of Transmitted Packets**
- **Rate of Received Packets Dropped**
- **Rate of Transmitted Packets Dropped**

## Kubernetes / Compute Resources / Node (Pods) (uid=200ac8fdbfbb74b39aff88118e4d1c2c)

- **CPU Usage**
- **CPU Quota**
- **Memory Usage (w/o cache)**
- **Memory Quota**

## Kubernetes / Compute Resources / Pod (uid=6581e46e4e5c7ba40a07646395ef7b23)

- **CPU Usage**
- **CPU Throttling**
- **CPU Quota**
- **Memory Usage (WSS)**
- **Memory Quota**
- **Receive Bandwidth**
- **Transmit Bandwidth**
- **Rate of Received Packets**
- **Rate of Transmitted Packets**
- **Rate of Received Packets Dropped**
- **Rate of Transmitted Packets Dropped**
- **IOPS (Pod)**
- **ThroughPut (Pod)**
- **IOPS (Containers)**
- **ThroughPut (Containers)**
- **Current Storage IO**

## Kubernetes / Compute Resources / Workload (uid=a164a7f0339f99e89cea5cb47e9be617)

- **CPU Usage**
- **CPU Quota**
- **Memory Usage**
- **Memory Quota**
- **Current Network Usage**
- **Receive Bandwidth**
- **Transmit Bandwidth**
- **Average Container Bandwidth by Pod: Received**
- **Average Container Bandwidth by Pod: Transmitted**
- **Rate of Received Packets**
- **Rate of Transmitted Packets**
- **Rate of Received Packets Dropped**
- **Rate of Transmitted Packets Dropped**

## Kubernetes / Kubelet (uid=3138fa155d5915769fbded898ac09fd9)

- **Running Kubelets**
- **Running Pods**
- **Running Containers**
- **Actual Volume Count**
- **Desired Volume Count**
- **Config Error Count**
- **Operation Rate**
- **Operation Error Rate**
- **Operation Duration 99th quantile**
- **Pod Start Rate**
- **Pod Start Duration**
- **Storage Operation Rate**
- **Storage Operation Error Rate**
- **Storage Operation Duration 99th quantile**
- **Cgroup manager operation rate**
- **Cgroup manager 99th quantile**
- **PLEG relist rate**
- **PLEG relist interval**
- **PLEG relist duration**
- **RPC rate**
- **Request duration 99th quantile**
- **Memory**
- **CPU usage**
- **Goroutines**

## Kubernetes / Networking / Cluster (uid=ff635a025bcfea7bc3dd4f508990a3e9)

- **Current Rate of Bytes Received**
- **Current Rate of Bytes Transmitted**
- **Current Status**
- **Average Rate of Bytes Received**
- **Average Rate of Bytes Transmitted**
- **Receive Bandwidth**
- **Transmit Bandwidth**
- **Rate of Received Packets**
- **Rate of Transmitted Packets**
- **Rate of Received Packets Dropped**
- **Rate of Transmitted Packets Dropped**
- **Rate of TCP Retransmits out of all sent segments**
- **Rate of TCP SYN Retransmits out of all retransmits**

## Kubernetes / Networking / Namespace (Pods) (uid=8b7a8b326d7a6f1f04244066368c67af)

- **Current Rate of Bytes Received**
- **Current Rate of Bytes Transmitted**
- **Current Network Usage**
- **Receive Bandwidth**
- **Transmit Bandwidth**
- **Rate of Received Packets**
- **Rate of Transmitted Packets**
- **Rate of Received Packets Dropped**
- **Rate of Transmitted Packets Dropped**

## Kubernetes / Persistent Volumes (uid=919b92a8e8041bd567af9edab12c840c)

- **Volume Space Usage**
- **Volume Space Usage**
- **Volume inodes Usage**
- **Volume inodes Usage**

## Node Exporter / USE Method / Cluster (uid=3e97d1d02672cdd0861f4c97c64f89b2)

### ROW: CPU
  - **CPU Utilisation**
  - **CPU Saturation (Load1 per CPU)**
### ROW: Memory
  - **Memory Utilisation**
  - **Memory Saturation (Major Page Faults)**
### ROW: Network
  - **Network Utilisation (Bytes Receive/Transmit)**
  - **Network Saturation (Drops Receive/Transmit)**
### ROW: Disk IO
  - **Disk IO Utilisation**
  - **Disk IO Saturation**
### ROW: Disk Space
  - **Disk Space Utilisation**

## Node Exporter / Nodes (uid=7d57716318ee0dddbac5a7f451fb7753)

### ROW: CPU
  - **CPU Usage**
  - **Load Average**
### ROW: Memory
  - **Memory Usage**
  - **Memory Usage**
### ROW: Disk
  - **Disk I/O**
  - **Disk Space Usage**
### ROW: Network
  - **Network Received**
  - **Network Transmitted**

## Prometheus / Overview (uid=eg3wkawqyd43kb)

### ROW: Prometheus Stats
  - **Prometheus Stats**
### ROW: Discovery
  - **Target Sync**
  - **Targets**
### ROW: Retrieval
  - **Average Scrape Interval Duration**
  - **Scrape failures**
  - **Appended Samples**
### ROW: Storage
  - **Head Series**
  - **Head Chunks**
### ROW: Query
  - **Query Rate**
  - **Stage Duration**

## Kubernetes / Networking / Pod (uid=7a18067ce943a40ae25454675c19ff5c)

- **Current Rate of Bytes Received**
- **Current Rate of Bytes Transmitted**
- **Receive Bandwidth**
- **Transmit Bandwidth**
- **Rate of Received Packets**
- **Rate of Transmitted Packets**
- **Rate of Received Packets Dropped**
- **Rate of Transmitted Packets Dropped**

## Kubernetes / Networking / Workload (uid=728bf77cc1166d2f3133bf25846876cc)

- **Current Rate of Bytes Received**
- **Current Rate of Bytes Transmitted**
- **Average Rate of Bytes Received**
- **Average Rate of Bytes Transmitted**
- **Receive Bandwidth**
- **Transmit Bandwidth**
- **Rate of Received Packets**
- **Rate of Transmitted Packets**
- **Rate of Received Packets Dropped**
- **Rate of Transmitted Packets Dropped**

## Kubernetes / Networking / Namespace (Workload) (uid=bbb2a765a623ae38130206c7d94a160f)

- **Current Rate of Bytes Received**
- **Current Rate of Bytes Transmitted**
- **Current Status**
- **Receive Bandwidth**
- **Transmit Bandwidth**
- **Average Container Bandwidth by Workload: Received**
- **Average Container Bandwidth by Workload: Transmitted**
- **Rate of Received Packets**
- **Rate of Transmitted Packets**
- **Rate of Received Packets Dropped**
- **Rate of Transmitted Packets Dropped**

## Node Exporter / USE Method / Node (uid=fac67cfbe174d3ef53eb473d73d9212f)

### ROW: CPU
  - **CPU Utilisation**
  - **CPU Saturation (Load1 per CPU)**
### ROW: Memory
  - **Memory Utilisation**
  - **Memory Saturation (Major Page Faults)**
### ROW: Network
  - **Network Utilisation (Bytes Receive/Transmit)**
  - **Network Saturation (Drops Receive/Transmit)**
### ROW: Disk IO
  - **Disk IO Utilisation**
  - **Disk IO Saturation**
### ROW: Disk Space
  - **Disk Space Utilisation**

## Kubernetes / Proxy (uid=632e265de029684c40b21cb76bca4f94)

- **Up**
- **Rules Sync Rate**
- **Rules Sync Latency 99th Quantile**
- **Network Programming Rate**
- **Network Programming Latency 99th Quantile**
- **Kube API Request Rate**
- **Post Request Latency 99th Quantile**
- **Get Request Latency 99th Quantile**
- **Memory**
- **CPU usage**
- **Goroutines**

