# Kubernetes → DevOps Commands — Part 2 (cheat-sheet)

> Continues `Kubernetes Commands.md` (Part 1 = core `kubectl`, Jul 6–11). **Part 2 = Helm, CI/CD, GitOps,
> Terraform, monitoring, security** — every command I actually use, with what it does and when to reach
> for it. Story + concepts live in `Kubernetese Notes_Part_2.md`. Added at the end of each day.

### 🔎 Index (fills in as I go)
- **Helm:** (Jul 13+) create · template/render · install/upgrade/rollback · lint · values overrides
- **CI/CD:** (later) GitHub Actions · Jenkins
- **GitOps:** (later) ArgoCD
- **Terraform / EKS:** (later)

---
<!-- Helm section starts here at end of Jul 13. -->

## 1. Helm — create, render, install, lifecycle (Jul 13)

| Command | What it does | When to use |
|---|---|---|
| `helm version` | Show the Helm CLI version | Confirm Helm is installed |
| `helm create <name>` | Scaffold a complete example chart (templated nginx) in the standard layout | Start a new chart — then swap your app in |
| `helm template <release> <chart>` | Render the templates to final YAML **locally** (nothing hits the cluster) | Eyeball the output before installing |
| `helm template <release> <chart> --set key=value` | Render with a value overridden inline | Test what a knob does (e.g. `--set replicaCount=5`) |
| `helm lint <chart>` | Sanity-check the chart (bad YAML, missing values) without rendering | First safety check |
| `helm install <release> <chart> -n <ns>` | Render + apply + track as a **release** (revision 1) | Deploy the chart for real |
| `helm install <release> <chart> --dry-run` | Pretend install: render + API-server validation, creates **nothing** | Final safety check before a real install |
| `helm list -n <ns>` | List releases + revision + status + chart/app version | "What's installed and at what version?" |
| `helm status <release> -n <ns>` | The release's resources + NOTES | Inspect / hand off a deployment |
| `helm get manifest <release> -n <ns>` | The exact YAML Helm applied (what's live) | "What's actually running?" during an incident |
| `helm upgrade <release> <chart> -n <ns>` | Apply a changed chart to an existing release → next revision | Ship a change (bumps REVISION) |
| `helm rollback <release> <revision> -n <ns>` | Revert the WHOLE release to a past revision (atomic) | Undo a bad upgrade in one command |
| `helm uninstall <release> -n <ns>` | Delete everything the release created, at once | Remove the whole app cleanly |

> **The safety workflow (never install blind):** `helm lint` → `helm template` (eyeball) → `helm install --dry-run` (API-server validates, creates nothing) → real `helm install`. **The lifecycle:** `install` (rev 1) → `upgrade` (rev 2) → `rollback` → `uninstall` — the whole app as ONE tracked, versioned unit.

### Chart anatomy (what `helm create` generates)
- `Chart.yaml` = ID card: `version` (chart's own) vs `appVersion` (the app's).
- `values.yaml` = the knobs (image, replicas, service, probes…) — the single source of env config.
- `templates/*.yaml` = manifests with `{{ }}` blanks. `templates/_helpers.tpl` = reusable name/label snippets (leading `_` = a partial, not a manifest). `templates/NOTES.txt` = post-install message. Helm 4 also scaffolds `httproute.yaml` (Gateway API).

### The templating blanks (plain words)
- `{{ .Values.x }}` = put value x here · `{{ .Release.Name }}` = the install name · `{{ x | default y }}` = x, or y if empty · `{{ if … }}…{{ end }}` = include only if true · `{{ with … }}…{{ end }}` = add block only if filled · `{{- … }}` = the dash trims leftover whitespace (or the YAML breaks).

### Day 1 (Jul 13) — gotchas
- **A typo'd value renders EMPTY, not an error** → always `helm template` and eyeball before installing.
- **Missing `{{-` dash** → broken indentation / blank lines in the output. Every control line needs it.
- **`helm install` twice with the same name fails** ("cannot re-use a name") → use `helm upgrade` for an existing release, or a new name for a dry-run.
- **The chart references existing objects** (`ecom-config`, `mysql-secret`, the `mysql` service) → install into the **same namespace** (`-n ecommerce`) or those references won't resolve.

## 2. Helm — umbrella chart, multi-env & rollback (Jul 14)

| Command | What it does | When to use |
|---|---|---|
| `helm install <rel> <chart> -n <ns> --create-namespace` | Install + create the namespace if missing | Stand up a self-contained stack in a fresh namespace |
| `helm template <rel> <chart> -f values-prod.yaml \| grep replicas:` | Render with an env override file | See what an environment WOULD produce (no install) |
| `helm upgrade <rel> <chart> -n <ns> -f values-dev.yaml` | Apply a values-override file to the release → next revision | Promote / re-roll an env (this actually CHANGES it) |
| `helm upgrade <rel> <chart> -n <ns> --set key=value` | Override one value inline on an upgrade | Quick one-off change (e.g. a bad image, for a rollback demo) |
| `helm history <rel> -n <ns>` | Every revision + status + description | See what you can roll back to |
| `helm rollback <rel> <revision> -n <ns>` | Revert the WHOLE release to a past revision (atomic; makes a new revision) | Instantly undo a bad deploy |

> **Umbrella chart pattern:** ONE chart, a Deployment+Service template **per service**, and `values.yaml` split into a **section per service** (`product:`, `order:`, …). Keep **Service names FIXED** (not release-prefixed) so apps find each other by hostname. Make it self-contained: template its own ConfigMap + Secret + a MySQL init-SQL ConfigMap mounted at `/docker-entrypoint-initdb.d/` (auto-creates the DBs on first boot).

> **Multi-env:** `values.yaml` = base defaults; a per-env override file (`values-dev.yaml`) lists only what differs; Helm **deep-merges** it (`-f`). Same chart → dev/staging/prod. **Lifecycle:** `install` → `upgrade -f values-env` → `history` → `rollback` (atomic, whole-app).

> **Volumes recap:** a volume can be sourced from a **PVC** (disk), a **ConfigMap** (text-as-files), or a **Secret**. `volumes:` makes the folder; `volumeMounts:` puts it in the container at a path. Same two-step wiring for all sources.

> **Helm vs Kustomize (interview):** Helm = templating + packaging + **release lifecycle (rollback!)**. Kustomize = base+overlay **patches**, no templating language, kubectl-native (`apply -k`), **no rollback**. Pick Helm when you want versioned releases + atomic rollback.

### Day 2 (Jul 14) — gotchas
- **`-f` path is relative to your current dir** → from `helm/`, the override is `-f ./ecom/values-dev.yaml`, not `-f values-dev.yaml`.
- **`-n <ns>` is the NAMESPACE; the release name is separate** → `helm list -n dev` (namespace `dev`), not `-n ecom` (that's the release name → empty).
- **`helm upgrade` says "deployed" even for a broken release** → Helm doesn't health-check by default (add `--wait` to make it verify). So a bad image shows `deployed` in `helm list` but `ImagePullBackOff` in `kubectl get pods`.
- **Installing a second full stack** on a tight node → free room first (scale the old stack to 0) or it OOMs.
