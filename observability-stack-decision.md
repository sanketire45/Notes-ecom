# Observability Stack — Dublin Market Research & Decision Record

> Purpose: pick the observability stack to build into the Ecommerce-Spring project (modelled on a 100+ microservice production platform) so it (1) passes ATS, (2) passes recruiter screening, (3) survives the engineer "explain what you built" round — for the **Dublin / Ireland** market.
> Date: 2026-11-01. Status: **draft for finalisation.**

---

## TL;DR — the decision

**Build this (one instrumentation layer, swappable backends):**

```
OpenTelemetry (SDK + Collector)  ── instrument once, fan out ──┐
   ├─ metrics → Prometheus (kube-prometheus-stack) → Grafana + Alertmanager → Slack
   ├─ logs    → Fluent Bit (DaemonSet) → Loki (S3)            → Grafana
   └─ traces  → Tempo (S3)  [+ Jaeger as a 2nd OTel exporter] → Grafana
   scale story (know it, optionally add Thanos sidecar): Thanos/Mimir = multi-cluster + long-term + HA
```

**Why:** Prometheus + Grafana + **OpenTelemetry** are the only true universals — they appear in essentially every Dublin posting and every survey. The logs/traces *backend* is low-stakes for ATS. OTel makes the backend swappable (and can fan out to **two** trace backends at once), so you build the light/cheap stack and still claim the Dublin-common keywords honestly.

**The Dublin-specific nuance (new vs. earlier):** Dublin skews **enterprise + regulated + US-bigtech-EMEA-HQ** (payments, banking, trading, hyperscalers). Those employers name **commercial APM (Datadog, Dynatrace, Splunk, New Relic)** heavily, and when they name open-source tracing/logging they tend to say **Jaeger/Zipkin** and **Splunk/ELK** — *not* Loki/Tempo. Loki/Tempo are the fast-growing cost-driven trend but are under-named in Dublin postings today. Conclusion: build Loki/Tempo for practicality, **add Jaeger as a second trace exporter for free**, and carry the commercial names (esp. **Datadog — which is real Whirlpool experience**) on the resume.

---

## Methodology & data quality

Three sources, triangulated:
1. **Primary — 19 real Dublin/Ireland DevOps/SRE JDs** (local `Job applications/Job_Descriptions.md`). Strongest signal for *this* market.
2. **Live Dublin postings** found via web (Mastercard SRE/DevOps Dublin, Glassdoor Dublin Feb-2026, Irish Jobs Senior GCP DevOps, Built In Dublin data-platform).
3. **Industry surveys / comparisons** (CNCF 2025, Grafana Observability Survey 2025, Elastic/EMA OTel reports, vendor-neutral tool comparisons).

**Caveat:** survey and market-share numbers vary wildly and many sources are vendor-sponsored (Elastic, Grafana) or SEO blogs. Treat specific percentages as directional, not audited. The JD-frequency counts are small samples. The *direction* is consistent across all three sources, which is what the decision rests on.

---

## Finding 0 — FRESH SCRAPE: 37 distinct Dublin DevOps/SRE/platform JDs (Nov 2026)

Scraped Built In Dublin directly (fetched + parsed each posting's description, deduped reposts, cut the "Similar Jobs" cross-contamination, filtered to genuine DevOps/SRE/platform/infra roles). **N = 37 distinct JDs.** Full text of all 37 saved in `Job applications/Dublin JD samples/` for resume testing.

| Tool | JDs | % of 37 |
|---|---|---|
| **Grafana** | 12 | 32% |
| **Prometheus** | 10 | 27% |
| **ELK / Elasticsearch** | 8 | 22% |
| **Loki** | 4 | 11% |
| OpenTelemetry | 3 | 8% |
| Datadog | 3 | 8% |
| Splunk | 3 | 8% |
| Tempo | 2 | 5% |
| OpenSearch | 2 | 5% |
| VictoriaMetrics | 2 | 5% |
| Mimir / New Relic / Honeycomb / Azure Monitor / Dynatrace / Zabbix / Graylog | 1 each | 3% |
| **Jaeger / Zipkin / CloudWatch / Nagios** | **0** | 0% |

**Concept terms (matter more than any single tool):** observability **65%**, monitoring **51%**, SLO/SLI **14%**, distributed tracing 8%, error budget 5%.

**What this actually shows:**
1. **Most DevOps JDs name the *concept*, not a tool.** Observability/monitoring appear in 51–65% of JDs; the leading *tool* (Grafana) only 32%. So ATS is matched mainly by "observability/monitoring" + Prometheus/Grafana — the specific log/trace backend is low-stakes.
2. **Grafana + Prometheus are the clear leaders** (32% / 27%). Confirmed: build these.
3. **ELK/Elasticsearch (22%) outranks Loki (11%) ~2:1** as the named logging tool — but Loki is *not* absent (it showed up 4×, higher than the 0 in the earlier enterprise-only view). Logs are genuinely split.
4. **Jaeger = 0, Tempo = 2** in this sample — the opposite of the enterprise postings (Mastercard/Glassdoor named Jaeger). Traces are rarely named either way; OpenTelemetry (8%) is the thing to lead with.
5. **Commercial (Datadog/Splunk/Dynatrace) is muted here (8%/8%/3%)** — because Built In skews scale-up/tech. The enterprise/banking slice (where Dynatrace/Splunk cluster) is under-sampled (see bias note).

**Sampling bias (stated honestly):** Built In Dublin is tech/scale-up heavy (Ripple, Twilio, CAST AI, Canonical, MongoDB, Supabase…). jobs.ie (403 bot-block after burst) and IrishJobs (Access Denied) could not be scraped, and those carry more of Dublin's banking/payments/consultancy roles that lean commercial APM. Balancing data point: the earlier **19 local JDs** (more enterprise — SIG, NetApp, Pontoon, PGIM, Cisco, TikTok) counted Splunk 3, Dynatrace 3, ELK 3, Datadog 2, OTel 1 — i.e., commercial tools rank higher in that enterprise-leaning set. **Combined picture across both samples (~56 JDs): Prometheus + Grafana universal; ELK ≈ the lead logging name; Datadog/Splunk/Dynatrace strong specifically in enterprise; Loki/Tempo present in cloud-native shops; Jaeger enterprise-only; OpenTelemetry the rising cross-cutting skill.**

---

## Finding 1 — the universal baseline (build these, no debate)

| Tool | Local 19 JDs | Live Dublin postings | Surveys |
|---|---|---|---|
| **Grafana** | 8 | named in all 4 | top open-source standard |
| **Prometheus** | 6 | named in all 4 | Grafana survey: ~71% use Prometheus + OTel |
| **OpenTelemetry** | 1 (rising) | named in 3 of 4 (Mastercard, GCP role, Glassdoor) | CNCF 2nd-highest-velocity project; EMA: ~48% using, +25% planning |

**Takeaway:** Prometheus + Grafana + OpenTelemetry is non-negotiable. OTel is the single most important *trend* signal — Dublin enterprise postings now explicitly ask for it, and it's the thing that makes every other choice swappable. Make OTel the centre of the build and the interview story.

---

## Finding 2 — commercial APM is big in Dublin (bigger than the open-source-only crowd assumes)

Dublin's employer base = payments/banking/trading (Mastercard, SIG, banks, fintech) + US big-tech EMEA HQs. These buy managed observability.

- **Datadog** — most common commercial name; dominant where teams pay for managed. *(You have real Whirlpool Datadog experience — lead with it on Datadog JDs.)*
- **Dynatrace** — 3/19 locally; strong in enterprise/regulated (German-HQ strength carries into EMEA finance).
- **Splunk** — 3/19 locally; dominant for security/compliance/SIEM logging — very relevant to Dublin's regulated sector.
- **New Relic** — appears in enterprise postings (Mastercard).

**Takeaway:** carry Datadog/Dynatrace/Splunk on the resume skills line. Datadog = honest-strong (Whirlpool). Dynatrace/Splunk = "exposure/familiar" unless you actually touch them. Don't fake depth on a commercial APM — enterprises that run it will catch it.

---

## Finding 3 — logs: ELK/Splunk are named more in Dublin; Loki is cheaper and rising

- **Named in Dublin postings:** Splunk, Elastic/ELK. **Loki: barely named.**
- **Industry trend:** Loki growing fast (one unsourced figure: ~80% YoY); migrations ELK→Loki report large savings — "Loki can cost 10–20% of an equivalent Elasticsearch cluster" because it indexes only labels + stores chunks in S3, vs ELK's full-text index.
- **Tradeoff:** ELK wins for deep ad-hoc full-text search, SIEM, compliance analytics, or existing ELK investment. Loki wins for cost + Grafana-native correlation in cloud-native/K8s.

**Build decision:** **Loki + Fluent Bit** (light enough to run beside ArgoCD/Prometheus/KEDA/Tempo on a small cluster; Fluent Bit matches real Whirlpool usage). Keep ELK/Splunk as resume keywords positioned as "familiar / would choose for SIEM & deep search." Optionally Fluent Bit can dual-output to Loki **and** Elasticsearch if you want to demo both.

---

## Finding 4 — traces: Jaeger/Zipkin are the named keyword in Dublin; Tempo is Grafana-native & cheaper

- **Named in Dublin postings:** Jaeger, Zipkin (Mastercard & Glassdoor both list Jaeger/Zipkin). **Tempo: not named.**
- **Industry:** Tempo = lower overhead, S3 object storage, Grafana-native correlation (metric exemplar → trace → logs). Jaeger = older, CNCF-graduated, more established, preferred as a *standalone* tracer with its own UI.
- **Key lever:** both consume **OpenTelemetry**, so the instrumentation is identical. An OTel Collector can export traces to **Tempo and Jaeger simultaneously.**

**Build decision:** instrument with OTel → **Tempo** (for the Grafana single-pane correlation story) **and add Jaeger as a second exporter** (near-zero extra effort, gives you the Dublin-named keyword honestly). Say "Tempo for cost + Grafana-native correlation; Jaeger when a standalone tracing platform is wanted."

---

## Finding 5 — SRE practice is asked for alongside tools

Dublin postings consistently ask for: **SLIs/SLOs, error budgets, postmortems/RCA, incident response, DORA.** Several pair observability with GitOps (ArgoCD) + IaC (Terraform).

**Takeaway:** don't present the stack as "tools installed." Present it as **SLO-driven**: golden-signal dashboards → SLI/SLO → burn-rate alerts → error budget → runbooks/postmortems. That framing is what makes the stack read as senior and ties straight into the "MTTR −40%" resume line.

---

## The OpenTelemetry strategy (this is the whole trick)

Instrument the app **once** with OTel SDKs + run an OTel Collector. The Collector's exporters decide where data goes:

- Today → Prometheus + Loki + Tempo (+ Jaeger).
- A Datadog JD → re-point one exporter to Datadog. **Zero re-instrumentation.**
- A Jaeger/Zipkin/ELK JD → add/point that exporter.

This is why the resume per-JD swap is *honest*: the thing you actually engineered (OTel instrumentation + collector pipeline) is backend-agnostic. Say exactly this in interviews — it signals senior, forward-looking thinking and it's literally true.

---

## Final recommended build + resume mapping

**Build in the project:**
`Prometheus + Grafana + Alertmanager + OpenTelemetry (SDK + Collector) + Fluent Bit → Loki + Tempo (+ Jaeger 2nd exporter)`; know Thanos/Mimir for the 100+-service scale answer (optional Thanos sidecar for a screenshot).

**Resume skills (observability) — honest tiers:**
- **Built / strong:** Prometheus, Grafana, OpenTelemetry, Alertmanager, Loki, Fluent Bit, Tempo, Jaeger.
- **Real prior experience:** Datadog, CloudWatch (Whirlpool).
- **Familiar / would-choose-when:** Dynatrace, Splunk, ELK/Elasticsearch, Zipkin.

**Per-JD lead swap:**
- Datadog JD → lead **Datadog + Fluent Bit → CloudWatch** (real Whirlpool), mention OTel migration path.
- Prometheus/Grafana JD → lead the built LGTM + OTel stack.
- Jaeger/Zipkin JD → lead **Jaeger** (built as 2nd exporter).
- Splunk/ELK/SIEM JD → lead **ELK/Splunk** as familiar; anchor hands-on in Loki + the ELK tradeoff.

---

## Interview defense cheat-sheet (the grilling questions)

- **"100+ services, one Prometheus?"** → No. Prometheus per cluster (kube-prometheus-stack, ServiceMonitors) + **Thanos/Mimir** for global query, long-term S3 retention, HA dedup, downsampling. Watch **cardinality** (no unbounded labels like user-id/request-id; recording rules for expensive queries).
- **"Why Loki not ELK?"** → Cost + correlation: label-index + S3 vs full-text index (~10–20% of ELK cost); same labels as Prometheus; single pane in Grafana. ELK when you need deep ad-hoc search / SIEM / compliance / existing investment.
- **"Why Tempo not Jaeger?"** → Tempo: S3 storage, no index, Grafana-native metric→trace→log correlation via exemplars + trace_id. Jaeger: standalone UI, more established — easy to add since both eat OTel.
- **"What did you actually engineer?"** → OTel instrumentation + Collector pipeline (backend-agnostic), golden-signal dashboards, SLO + burn-rate alerting, runbooks. Backends are swappable by config.
- **"How did metrics→logs→traces correlate during an incident?"** → Grafana: exemplar on a latency panel → trace in Tempo → span → logs in Loki filtered by trace_id. One UI, no context-switch.

---

## Sources
- CNCF Observability Trends 2025 — https://www.cncf.io/blog/2025/03/05/observability-trends-in-2025-whats-driving-change/
- Grafana Observability Survey 2025 — https://grafana.com/observability-survey/2025/
- Elastic / EMA — OpenTelemetry's emerging role — https://www.elastic.co/resources/observability/report/ema-opentelemetry
- Loki vs ELK for Kubernetes (Plural) — https://www.plural.sh/blog/loki-vs-elk-kubernetes/
- ELK Stack vs Loki + Grafana (DevOps Daily) — https://devops-daily.com/comparisons/elk-stack-vs-loki-grafana
- Jaeger vs Tempo (SigNoz) — https://signoz.io/blog/jaeger-vs-tempo/
- LGTM vs ELK architecture (Medium) — https://medium.com/@elammarisoufiane/one-stack-to-rule-them-all-arbitrating-your-observability-architecture-elk-vs-lgtm-one-choice-per-1af7410152fc
- Mastercard SRE/DevOps Dublin (Built In Dublin) — https://builtindublin.ie/job/senior-software-engineer-sre-devops/8589859
- Senior GCP DevOps, Dublin (Irish Jobs) — https://www.irishjobs.ie/job/senior-gcp-devops-engineer/eir-business-talent-job108012141
- DevOps Engineer Dublin listings (Glassdoor) — https://www.glassdoor.com/Job/co-dublin-devops-engineer-dublin-ireland-jobs-SRCH_IL.0,9_IS5053_KO10,40.htm
