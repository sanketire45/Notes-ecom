# Kubernetes → DevOps — Part 2 (Sanket's learning journey, continued)

> **What this is:** the continuation of `Kubernetese Notes.md` (Part 1 = **core Kubernetes**, Jul 6–11).
> **Part 2 = the DevOps stack built ON TOP of Kubernetes** — Helm, CI/CD, GitOps (ArgoCD), Terraform/EKS,
> monitoring, security. Same style as Part 1: plain language carrying the real mechanism, actual
> commands + outputs, the mistakes I hit and fixed, and the interview angle for each concept. Each day's
> story is written up at the **end** of that day's tasks, in one continuous flow.
>
> **Part 1 recap (where I'm starting from):** the whole ecommerce stack (product/order/eureka/mysql) runs
> on a local **kind** cluster in the `ecommerce` namespace, hand-written as ~15 raw K8s manifests in
> `k8s/`. I can diagnose the 5 classic pod failures cold. Now I package and ship it like a real team.

---

## 📑 Contents — Part 2 roadmap (fills in as I go)
- **Phase 3 — Helm** (Jul 13–14): why Helm beats raw manifests · `helm create` · Go-templating · convert
  the real product Deployment+Service into a templated chart · `values.yaml` as the single source of
  truth · `helm install`/`upgrade`/`rollback` · lint + render + dry-run workflow · umbrella chart `ecom`
- **Phase 4 — CI + GitOps** (Jul 15+): GitHub Actions (build → test → scan → push to registry) · Jenkins ·
  ArgoCD (declarative auto-sync from git)
- **Phase 5 — Terraform + real EKS**: provision the cluster as code · node groups · IRSA · ECR/EBS/ELB/RDS
- **Monitoring & security**: Prometheus + Grafana + Loki · RBAC · NetworkPolicy · external-secrets
- **🧠 Part 2 on one page** — a crammable revision sheet (added as the phases complete)

---
<!-- APPEND-POINT: each day's write-up goes below this line, same continuous story style as Part 1. -->

# Day — Jul 13: Helm (packaging my app so it stops being 15 loose files)

Today I learned **Helm** — basically the "app installer" for Kubernetes (like `apt` for Ubuntu or `npm`
for Node, but for K8s apps). The whole day was about turning my hand-written manifests into ONE tidy,
reusable package. Let me tell the story simply.

## Why Helm even exists (the pain it removes)
I have ~15 raw YAML files in `k8s/`. They work — on my ONE cluster. But imagine my boss says *"deploy
this same stack to staging, then production."* Each environment is different: different image tags
(dev `v2`, prod `v2.3.1`), different replica counts (dev 2, prod 6), different DB host (dev = the `mysql`
Service, prod = an RDS endpoint). With raw kubectl I'd have to **copy all 15 files three times and
hand-edit every one.** That's the pain: copy-paste hell, no versioning of the whole app, not atomic
(if file #8 fails you're half-deployed), and tons of duplication.

**Helm fixes all of that with three words:**
- **Chart** = the package = my manifests turned into *templates* (YAML with blanks `{{ }}`) + a bit of
  metadata. One versioned, reusable unit.
- **Values** = the knobs = a `values.yaml` file holding everything that changes per environment
  (image, replicas, DB host). Templates read from values. **One chart + a different values file = a
  different environment.** That single idea kills the copy-paste hell.
- **Release** = a versioned *install* of a chart, that Helm tracks inside the cluster. `helm upgrade` →
  revision 2, 3… `helm rollback` → revert the WHOLE app in one command. `helm uninstall` → remove it all
  at once. Raw kubectl has no idea of "the whole app as one versioned thing." Helm does.

Interview line I'd say: *"Raw manifests don't scale across environments or versions. Helm packages the
stack as a versioned CHART (templated manifests) with a VALUES file as the single source of env-specific
config, installed as a tracked RELEASE I can upgrade and roll back atomically."*

## `helm create ecom-chart` — the scaffold
`helm create <name>` doesn't make an empty folder — it scaffolds a **complete, already-working example
chart** (a templated nginx) in the **standard layout every team uses**. I start from it and swap my app
in. What it made (I'm on Helm **v4**, so I even got a `httproute.yaml` = the newer Gateway API version of
Ingress, alongside the classic `ingress.yaml`):
- **`Chart.yaml`** = the chart's ID card: `name`, `version` (the *chart's* own version) vs `appVersion`
  (the *app's* version — two different things that move independently).
- **`values.yaml`** = all the default knobs (image, replicas, service, probes…). This is the control panel.
- **`templates/`** = the manifests, but with `{{ }}` blanks. Files starting with `_` (like `_helpers.tpl`)
  are **partials** — NOT manifests, just reusable snippets other templates pull in for names/labels.
- **`charts/`** = where sub-charts go (this is what makes an umbrella chart possible later).
- **`NOTES.txt`** = the friendly message printed after install.

## The templating, the SIMPLE way (a template = a fill-in-the-blanks form)
A template is just YAML with **blanks**; Helm fills them from `values.yaml`. The magic command
`helm template ecom .` = "fill the blanks and SHOW me the result, but don't touch the cluster." The blank
types I learned by rendering each one and watching it change:
- **`{{ .Values.x }}`** = put value x here. `--set replicaCount=5` → `replicas: 5`. (Change the knob →
  output changes. That's the whole point.)
- **`{{ .Release.Name }}`** = put the install name here. Installing as `ecom` → everything named `ecom-…`;
  as `shop` → `shop-…`. That's how you install the same app twice without a name clash.
- **`{{ x | default y }}`** = use x, or fall back to y if x is empty. (My `tag: ""` fell back to appVersion.)
- **`{{ if ... }} … {{ end }}`** = only include this line IF a condition is true. The scaffold only sets
  `replicas` when autoscaling is OFF — because if the HPA is on, IT owns the replica count (my Jul-10
  lesson, baked into the template!).
- **`{{ with ... }} … {{ end }}`** = only add this whole block if you filled it in (keeps empty sections
  out of the output).
- **`{{- ... }}`** = the little dash is a **whitespace cleaner** — it trims the leftover blank line so the
  YAML doesn't break. The #1 beginner gotcha; that's why every control line has a `-`.
- **Trap:** a typo'd value name doesn't error — it renders **empty** and can quietly break the YAML. So the
  golden habit: always `helm template` first and eyeball it.

## Converting my product into the chart
The scaffold's `deployment.yaml` is already a templated web app (image, replicas, port, probes are all
blanks). So "making it product" was mostly two small jobs:
1. **Added product's env** to the container: `envFrom` my `ecom-config` ConfigMap + `SPRING_DATASOURCE_
   PASSWORD` from my `mysql-secret` Secret (same wiring as my raw deployment, moved into the template).
2. **Added the `wait-for-mysql` init container** (product must wait for the DB).
The Service template was already generic (uses `.Values.service.port`), so it needed nothing.

## Pointing the knobs at product (values.yaml)
Then I just flipped 4 knobs in `values.yaml` — no template changes at all:
`replicaCount: 2`, `image.repository: product-category`, `image.tag: "v2"`, `service.port: 8080`, and the
two probe paths → `/actuator/health/liveness` + `/actuator/health/readiness`. Rendered it →
`image: "product-category:v2"`, `replicas: 2`, `containerPort: 8080`, actuator paths. **This was the
lightbulb moment: the templates never changed — I only changed the values, and the chart now renders my
real product service. A different values file would render a different environment.**

## Installing it for real
`helm install ecom . -n ecommerce` → `STATUS: deployed, REVISION: 1`, and both `ecom-ecom-chart` pods came
up `1/1 Running` (init container waited for mysql, product-category:v2 booted, read the ConfigMap+Secret,
connected to the DB, passed the actuator readiness probe). Then the three "inspect a release" commands:
- `helm list -n ecommerce` → the release, `REVISION 1`, `deployed` (the whole app tracked as one unit).
- `helm status ecom -n ecommerce` → all its resources + the NOTES.
- `helm get manifest ecom -n ecommerce` → the exact live YAML Helm applied.

## Never install blind (the safety workflow) + release lifecycle
Real teams don't `helm install` blind. The checks, cheapest first:
- **`helm lint .`** = spell-check the chart (bad YAML, missing values) without rendering.
- **`helm template ecom .`** = render locally, eyeball the final YAML.
- **`helm install test . --dry-run`** = a *pretend* install — renders AND asks the real API server "would
  you accept this?" but creates nothing. Stronger than `template` because it catches cluster-side
  validation errors too.
Workflow: **lint → template → dry-run → install.** I also wrote a friendly product-specific `NOTES.txt`,
saw it via **`helm upgrade ecom .`** (→ REVISION 2, prints new NOTES), and finally **`helm uninstall
ecom`** — one command wiped the whole release (Deployment + Service + ServiceAccount). The full lifecycle:
**install → upgrade → rollback → uninstall**, all as one tracked unit. That's the payoff over raw kubectl.

## Jul 13 — done ✅
Why Helm (chart/values/release), `helm create` + the scaffold files, the templating blanks (proven live),
converting my real product Deployment+Service into a chart, values.yaml as the single source of truth,
`helm install` + list/status/get-manifest, and the lint→template→dry-run→install safety workflow + the
full release lifecycle. **One chart replaced my 15 loose product files.** Next: **Jul 14 — the umbrella
chart `ecom`** (package eureka + order + mysql as sub-charts too, so the WHOLE stack installs as one).

---

# Day — Jul 14: the umbrella chart (my WHOLE stack as one Helm release)

Yesterday one chart = one service (product). Today one chart = the **whole app** — mysql + eureka + order
+ product — so `helm install` brings the entire system up at once. That's an **umbrella chart**.

## How I built it (the simple way)
Instead of the fancy "subcharts" way, I used the simple way: **one chart, with one Deployment+Service
file per service**, and `values.yaml` split into a **section per service** (`mysql:`, `eureka:`,
`product:`, `order:`). Each template reads its own section, e.g. the product template reads
`.Values.product.image`.

**The one big rule for an umbrella chart:** the Service names must stay **FIXED** (`mysql`,
`eureka-server`, `product-category`, `order-service`) — NOT release-prefixed like yesterday — because the
apps talk to each other by those exact hostnames (`http://eureka-server:8761`, `mysql:3306`). Prefix them
and the DNS breaks. (Trade-off: fixed names mean you can't install the same chart twice in one namespace —
fine, each environment gets its own namespace.)

## Making it self-contained (so it works in ANY namespace)
The chart brings its OWN config, so a fresh namespace has everything:
- a **ConfigMap** (`ecom-config`) from values,
- a **Secret** (`mysql-secret`) from a value — with the honest caveat that a real password never belongs
  in values/git; that's what AWS Secrets Manager / Sealed Secrets are for,
- and MySQL as a **StatefulSet** + **headless Service** + a clever **init-SQL ConfigMap**: I mount an
  `init.sql` (`CREATE DATABASE ecommerce_db; order_db;`) into `/docker-entrypoint-initdb.d/`, which MySQL
  runs on its **first boot on an empty disk**. So a brand-new namespace gets working databases
  automatically — no more manual `CREATE DATABASE` (my Jul-7 empty-PVC pain, solved).

**The `volumes` trick I finally got:** a ConfigMap is just stored text. To get it INTO a container as a
file you do two steps — **`volumes:`** turns the ConfigMap into a little folder of files (each key = a
file), and **`volumeMounts:`** slides that folder into the container at a path. It's the **same two-step
pattern as mounting a disk (PVC)** — just a different *source* (ConfigMap vs disk vs Secret).

## The payoff — whole stack from ONE command
`helm install ecom ./ecom -n dev --create-namespace` → my **entire app** came up in a fresh `dev`
namespace: `mysql-0` (created the DBs), then eureka/order/product waited for mysql, booted, connected, all
`1/1`. Self-contained, one command. `helm list` showed it as ONE tracked release.

## One chart, many environments
`values.yaml` = the base defaults. For each environment I write a **tiny override file** with only what's
different, and Helm **deep-merges** it on top:
- `values-dev.yaml` (everything 1 replica) → `-f ./ecom/values-dev.yaml` → the small dev version.
- `values-prod.yaml` (product 4, order 2) → the big prod version.
Rendered each (`helm template … -f …`) to see product go **1 vs 4** — same chart, different file. Then
`helm upgrade ecom ./ecom -n dev -f ./ecom/values-dev.yaml` actually applied dev (REVISION 2, product
scaled 2→1). **`helm template` = look; `helm upgrade` = change.** (The `-f` path is relative to where I
run the command, so from `helm/` it's `./ecom/values-dev.yaml`. And `-n dev` is the *namespace*; `ecom` is
the *release name* — mixing them up gave an empty `helm list -n ecom`.)

## The headline — rollback
I broke it on purpose: set product's image to `product-category:v99-nope` and upgraded → **REVISION 3**,
and a new product pod stuck in **`ImagePullBackOff`** (Helm still said "deployed" because it doesn't
health-check by default). `helm history ecom -n dev` showed **every** revision (1, 2, 3 — Helm keeps them
all). Then **`helm rollback ecom 2`** → the whole app reverted to revision 2's exact state in one command
→ the broken pod vanished, product healthy again, and history showed a new **revision 4: "Rollback to
2"**. (Rollback makes a NEW revision that copies the old good one, so history stays honest.)

That's the CD headline: with raw kubectl I'd revert every changed object by hand; with Helm it's **ONE
atomic command that restores the entire app to a known-good version**, because Helm stored every revision.

## Helm vs Kustomize (the interview question)
- **Helm** = templating (`{{ }}` blanks) + packaging + a **release lifecycle** (install/upgrade/rollback/
  history). Powerful; templating can get fiddly.
- **Kustomize** = **base + overlays (patches)**, NO templating language, built into kubectl
  (`kubectl apply -k`). Simpler, but **no packaging, no release lifecycle, no rollback**.
- **My answer:** *"I used Helm because I wanted the release lifecycle — versioned installs and one-command
  atomic rollback — which Kustomize doesn't have. Kustomize is nice for simple per-env patches of your own
  manifests without a templating language. Many teams use both: Helm for third-party charts, Kustomize (or
  Helm) for their own apps."*

## Still to polish (deferred, all values-driven)
The templates don't yet have TCP-socket probes, shared `_helpers.tpl` labels, or `resources` pulled into
values — I'll fold those in properly (from `.Values`, not hardcoded).

## Jul 14 — done ✅ (the core)
Built the umbrella chart (all 4 services + config + auto-created DBs), installed the WHOLE stack into a
fresh namespace with one command, did values-per-environment (dev vs prod), a real upgrade, and the
headline rollback (broke it → `helm history` → `helm rollback` → atomic revert). Plus the Helm-vs-Kustomize
answer. **My hand-written 15-file stack is now one installable, versioned, rollback-able chart.** Next:
**Phase 4 — CI/CD** (commit → build → test → scan → push image) with GitHub Actions.
