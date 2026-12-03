# LinkedIn post copy — CartOps

## How to post

1. **Document post, not image post.** Click *Start a post* → the **document** icon (📄) → upload `CartOps-LinkedIn-Carousel.pdf`.
2. LinkedIn will ask for a **document title** — use: `CartOps — production-grade EKS platform`
3. Paste the body copy below.
4. **Put the GitHub link in the FIRST COMMENT, not the post body.** LinkedIn suppresses reach on posts with external links.
5. Post around **9–11am IST on Tue/Wed/Thu** for best reach.

---

## Main post body

```
My deployment went green.

Users were still getting 502s.

That one bug taught me more about Kubernetes than any
tutorial I'd ever finished.

Here's what was happening: my readiness probe was passing
at 3 seconds — the moment Spring Boot's HTTP server came up.
But the app needed 60 more seconds to finish connecting to
MySQL and SQS.

So Kubernetes added the pod to the Service endpoints,
sent it real user traffic, and the half-initialised app
returned 502 for the next 57 seconds.

"Deployment successful" only ever meant the scheduler
was happy. It never meant the app was ready.

The fix was a startupProbe. The lesson was bigger:
most of what breaks in production isn't in the code.

So I stopped building demos and built the whole thing.

→ CartOps: a Spring Boot e-commerce backend running on
Amazon EKS, with the toolchain an actual platform team
would use.

What's in it:

• Terraform for all infra — EKS, VPC, IRSA, SQS, ECR
• Jenkins CI gated by Trivy, OWASP and SonarQube
• Argo CD GitOps — git is the only source of truth
• KEDA scaling a worker 0 → 5 on SQS queue depth
• OpenTelemetry → Prometheus, Tempo, Elasticsearch
• SLO burn-rate alerts into Slack — not CPU alerts

Four problems I only found by breaking it myself:

1. Green deploy, 502s → startupProbe gates the traffic
2. Idle workers billing 24/7 → KEDA scales to zero
3. terraform destroy orphaning KMS keys → long-lived
   resources live outside tfstate
4. Pods reaching any AWS service → IRSA per workload
   + default-deny NetworkPolicy

It's running at 99.915% availability against a 99.50%
objective, with 83% of the error budget still unspent.

Swipe through for the architecture. Everything is open
source — link in the comments.

If you run this stack in production, I'd genuinely like
to know what I got wrong.

#DevOps #Kubernetes #AWS #SRE #PlatformEngineering
```

---

## First comment (post immediately after)

```
Full source, Terraform modules, Helm charts and the
architecture diagram:

github.com/sanketire45/CartOps

Happy to answer anything about the setup — especially
the KEDA + IRSA wiring, that took the longest to get right.
```

---

## Shorter variant (if you want a tighter post)

```
"Deployment successful" ✅
Users getting 502s ❌

Both were true at the same time.

My readiness probe passed at 3 seconds. My app needed 60.
Kubernetes started routing traffic to a pod that wasn't
actually ready yet.

That gap — between "the scheduler is happy" and "the app
works" — is where most production incidents live.

So I built the whole thing properly instead of stopping
at the code:

• Terraform for EKS, VPC, IRSA, SQS, ECR
• Jenkins CI with Trivy + OWASP + SonarQube gates
• Argo CD GitOps
• KEDA scaling a worker 0 → 5 on queue depth
• OpenTelemetry → Prometheus / Tempo / Elasticsearch
• SLO burn-rate alerting to Slack

99.915% availability. 83% error budget remaining.

Swipe for the architecture 👉
Open source — link in comments.

#DevOps #Kubernetes #AWS #SRE #PlatformEngineering
```

---

## Notes on what I changed from the screenshots

Three screenshots were **not safe to publish as-is**. These same files are
in the public GitHub README — worth re-cropping there too:

| File | Problem |
|---|---|
| `obs-grafana-slo-healthy.png` | Browser tabs show personal YouTube videos + a Google search reading "grafana paswrod" |
| `eks-workloads-running.png` | AWS console header shows full legal name + account ID `656022989575`; URL bar repeats it |
| `cicd-jenkins-build-push.png` | Builds #41–#45 all show **failed**; also exposes Jenkins at `13.58.87.221:8080` over plain HTTP ("Not Secure") |
| `cd-argocd-synced.png` | Shows **"App Health: Degraded"** in red |
| `obs-grafana-golden-signals.png` | Shows **"No data"** panel and a 22-second p99 |

Cropped, de-identified versions used in the carousel are in `linkedin/assets/`.

**Separate action worth taking:** that Jenkins controller is on a public IP over
HTTP with no TLS. Anyone who reads the README screenshot has the address.
