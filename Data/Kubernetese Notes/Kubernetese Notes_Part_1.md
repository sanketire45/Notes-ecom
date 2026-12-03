# Kubernetes — Zero to Hero (Sanket's learning journey)

> **What this is:** my running Kubernetes notes, built as I learn it hands-on (Train with Shubham
> playlist + deep-dives with Claude). Written in plain language, from complete beginner → confident,
> with the *real commands, real outputs*, the "aha" moments, the mistakes I hit and fixed, and the
> interview angle for each concept. Doubles as (1) my revision doc and (2) a masterclass any beginner
> could follow. New chats get appended in one continuous flow.

---

## 📑 Contents — the whole map
*(Revision tip: this doubles as a checklist — if you can explain every line below in plain words, you're
interview-ready. Cmd-F any title to jump to it.)*

**Foundations — the core primitives (first learned on plain nginx):**
- **Part 0** — Why Kubernetes exists (desired-state + self-healing = the soul of K8s)
- **Part 1** — The mental model (cluster / node / control-plane / kind / kubectl)
- **Part 2** — Setup + your first cluster (`kind create cluster`, why a fresh node is `NotReady`)
- **Part 3** — Inside the control-plane (api-server, etcd, scheduler, controller-manager)
- **Part 4** — Namespaces (folders inside the cluster)
- **Part 5** — Pods (the smallest unit) + the `describe`-vs-`logs` triage rule
- **Part 6** — Deployments → ReplicaSets → scaling → self-heal (the reconciliation loop)
- **Part 7** — Rolling updates + `ImagePullBackOff`
- **Part 8** — The image supply chain (`kind load` vs a registry)

**The real ecommerce app, day by day (every concept arrived as a real error first):**
- **Jul 6** — my own image on K8s; the `${PORT}` crash; bare-Pod pain → Deployment; the two-layers model
- **Jul 7** — the whole stack (mysql+PVC, eureka, product, order); Services + the 3 types; CoreDNS + the
  FQDN scheme; a real end-to-end order; move into a namespace
- **Jul 8** — ConfigMap + Secret (base64 ≠ encryption); the FULL networking internals (kube-proxy /
  EndpointSlice / CoreDNS); MySQL Deployment → StatefulSet
- **Deep-dive** — how a CPU is *really* shared (cores / cycles / time-slicing / threads)
- **Jul 9** — probes (liveness / readiness / startup); requests/limits + QoS; the OOMKill lab; init
  containers; Job/CronJob; the local-kind-vs-EKS physical model
- **Jul 10** — exposure (port-forward → NodePort → Ingress); HPA + the death-spiral incident;
  zero-downtime rolling updates; scheduling (taints / affinity); DaemonSet; ResourceQuota/LimitRange
- **Jul 11** — Break-it labs: the **5 classic pod failures** cold + readiness→zero-endpoints + PDB /
  graceful-shutdown + `kubectl debug`

**Revision & reference (jump here before an interview):**
- **🧠 Kubernetes on one page** — every object in a table + the big mental models + a consolidated
  interview Q&A (the whole masterclass, crammable)
- **🎯 Mastery gap-map** — what's still ahead (RBAC, NetworkPolicy, Helm, GitOps, EKS…)

---

## Part 0 — Why Kubernetes even exists (the problem)

I have a Spring Boot **microservices** app (product/category on 8080, order on 7878, a Eureka
discovery server on 8761, MySQL). With Docker + docker-compose I can run all of them on **one
machine** with one command. That's great for my laptop.

But in a real company:
- I have **many** services and **many** copies of each (for load + safety).
- Machines **die**. Containers **crash**. Traffic **spikes**.
- I can't sit there restarting containers by hand at 2am.

**Kubernetes (K8s) is a manager that does this for me.** I tell it *"I want 3 copies of the product
service running, always"* — and it keeps 3 alive, restarts crashed ones, spreads them across
machines, and can scale them up/down. I describe the **desired state**; Kubernetes makes reality
match it, forever. That last idea is the soul of Kubernetes.

**Interview one-liner:** *"docker-compose orchestrates containers on one machine; Kubernetes
orchestrates them across a cluster of machines with self-healing, scaling, and rolling updates."*

---

## Part 1 — The mental model

- **Cluster** = a group of machines working together as one, run by Kubernetes.
- **Node** = one machine in that cluster.
  - **Control-plane node** = the **brain** (makes decisions: what runs where, is everything healthy).
  - **Worker node** = the **muscle** (actually runs my containers).
- **kind** = "**K**ubernetes **in** **D**ocker" — a tool that builds a whole cluster on ONE computer by
  running each "node" as a **Docker container**. Perfect for learning (free, throwaway).
- **kubectl** = the command I type to talk to the cluster ("kube control").

---

## Part 2 — Setup + creating my first cluster

### The tools (checked on my Mac)
```
docker --version   → Docker version 29.0.1   (running ✅)   # runs containers; kind needs it
brew --version     → Homebrew 5.1.15                          # the Mac installer
kind --version     → kind version 0.31.0                      # makes the cluster
kubectl version    → Client Version: v1.35.4                  # talks to the cluster
kind get clusters  → (none)                                   # clean slate
```
(On EC2 Ubuntu I installed the same 3 via an `install_all.sh` script — Docker, kind, kubectl. Same
tools, different OS. EC2 Ubuntu is actually closer to real production than a Mac.)

### Create the cluster — ONE command
```
kind create cluster --name ecom
```
- `kind` = the tool · `create cluster` = make one · `--name ecom` = call it "ecom".

Real output (decoded stage by stage):
```
✓ Ensuring node image (kindest/node:v1.35.0) 🖼   → downloaded a mini-Linux-with-K8s-inside image
✓ Preparing nodes 📦                              → started that image as a DOCKER CONTAINER (= the node)
✓ Writing configuration 📜                        → wrote certs + cluster settings inside it
✓ Starting control-plane 🕹️                       → turned on the K8s brain (api-server, etcd, scheduler, controller-manager)
✓ Installing CNI 🔌                               → installed networking (kindnet) — see NotReady note below
✓ Installing StorageClass 💾                      → set up default storage (so PVCs work later)
Set kubectl context to "kind-ecom"               → pointed my kubectl at this cluster automatically
```

### Check it's alive
```
kubectl get nodes
NAME                 STATUS     ROLES           AGE   VERSION
ecom-control-plane   NotReady   control-plane   6s    v1.35.0     ← NotReady right after creation!
```
**AHA #1 — NotReady is normal at first.** I checked only 6s after creation. A fresh node is
`NotReady` for ~15s while its **networking (CNI)** starts. Wait for it:
```
kubectl wait --for=condition=Ready nodes --all --timeout=90s
kubectl get nodes
NAME                 STATUS   ROLES           AGE   VERSION
ecom-control-plane   Ready    control-plane   21s   v1.35.0     ← now Ready = can run containers
```
> If a node stays NotReady for *minutes*, THEN something's wrong (usually networking/CNI).

**AHA #2 — the node IS a Docker container.**
```
docker ps
→ ecom-control-plane   (kindest/node:v1.35.0)
```
The "machine" is literally a container. This is *why* later my app image needs `kind load` (each
node-container has its own private image store — see Part 8).

### One command vs a config file
- `kind create cluster --name ecom` → **no config file** → kind uses **defaults**: 1 node, default
  K8s version, default network/storage. Simplest.
- To **customize** (multiple nodes, port mappings, versions) I pass a **config file**. That's what I
  did on EC2:
  ```
  kind create cluster --config config.yml --name sanket-kind-cluster
  ```
  `config.yml` asked for **1 control-plane + 3 workers** + host port mappings 80/443.
  → result: `kubectl get nodes` showed 4 Ready nodes (1 brain + 3 muscle).

**Mistake I hit + fixed:** in an early `config.yml` I put `image: kind.x-k8s.io/v1alpha4` on the
worker nodes — but that string is the **apiVersion**, NOT an image! kind tried to `docker pull` it
and failed (`no such host`). Fix: every node's image must be a real node image, e.g.
`kindest/node:v1.35.1`. Also `protocol` must be UPPERCASE `TCP`. **Lesson: read the error — "it's
trying to pull a bogus image" → traced to a wrong value in the manifest → fixed.** That decode-the-
error habit IS the live-troubleshooting interview skill.

**Rule:** no `--config` = default single-node · `--config file` = custom cluster.

---

## Part 3 — Peeking inside the control-plane (deep)

The control-plane node (a Docker container) runs the K8s **brain**. Look at its published port:
```
docker ps --filter name=ecom-control-plane --format '{{.Names}} {{.Ports}}'
→ ecom-control-plane   127.0.0.1:61841->6443/tcp
```

**Decoding `127.0.0.1:61841->6443/tcp`:**
- host port **61841** → container port **6443**. Anything hitting `61841` on my Mac is forwarded to
  `6443` inside the container. (This is a `docker run -p` / compose `ports: "61841:6443"` mapping —
  NOT a Dockerfile; a Dockerfile only `EXPOSE`s, which just documents, doesn't publish.)
- `6443` = the **api-server's** port. That's the ONLY port published to my Mac.
- `127.0.0.1` = **my Mac only** (loopback). NOT public — public would be `0.0.0.0`/a real IP. So
  it's secure by default.
- It's **HTTPS**: `kubectl cluster-info` → `control plane is running at https://127.0.0.1:61841`.

**The running brain programs (inside the node):**
| Program | Job (plain words) |
|---|---|
| **kube-apiserver** | the ONLY front door. Every request (kubectl, kubelet, scheduler…) goes through it. |
| **etcd** | the database — stores every object (the "source of truth"). |
| **kube-scheduler** | decides WHICH node a new Pod runs on. |
| **kube-controller-manager** | the reconcilers — makes actual state match desired state (recreates dead Pods, etc.). |
| (kube-proxy, kindnet, coredns) | networking helpers (Service routing, pod network, DNS). |

**AHA #3 — records vs processes.** Deployment and Service are **NOT running programs** — they're
**records** (data I create, stored in etcd). The *running programs* are api-server / etcd / scheduler
/ controller-manager. A Deployment is just a record the controllers act on.

**AHA #4 — only the api-server is the door.** etcd (2379), scheduler, controller-manager each have
their own ports and are **not** exposed. **Everyone talks THROUGH the api-server.** kubectl →
api-server. scheduler → api-server. kubelet → api-server. Nobody talks to etcd directly.

**The Tomcat analogy (refined):**
- **api-server = Tomcat + my REST controllers** (the front door taking requests). `kubectl` = Postman.
  Every `kubectl get pods` is an HTTP GET to the api-server.
- **etcd = the MySQL behind my Spring app** (the database of records).
- **scheduler + controller-manager = background worker services** that also call the api-server's API.

> One-line summary: *A Docker container on my Mac runs the whole K8s brain; only the api-server
> (6443) is exposed to me as 127.0.0.1:61841, and everything goes through it. Deployments/Services
> are records in etcd, not programs.*

**Mind-bender:** the node is a container, and INSIDE it the brain parts run as *even more*
containers (managed by **containerd**, not Docker). Peek: `docker exec -it ecom-control-plane crictl ps`.

---

## Part 4 — Namespaces

**Namespace** = a folder/group inside the cluster to isolate resources (so my `nginx` stuff doesn't
mix with `kube-system`).
```
kubectl get ns                          # default, kube-system, kube-public, kube-node-lease, local-path-storage
kubectl create ns nginx                 # imperative way
```
The default namespaces:
- `default` — where my stuff goes if I don't pick one.
- `kube-system` — Kubernetes' own components live here (the brain pods).

Declarative way (a YAML manifest — the industry way):
```yaml
kind: Namespace
apiVersion: v1
metadata:
  name: nginx
```
```
kubectl apply -f namespace.yml
```
**Gotcha:** if I `apply` over something I made with `create`, I get a "missing last-applied-
configuration annotation" warning — because `apply` expects declarative-from-the-start. Harmless, it
patches itself. **Lesson: stick to `apply -f` (declarative) once you go to YAML.**

---

## Part 5 — Pods (the smallest unit)

**Pod** = the smallest thing K8s runs — a wrapper around one (or more) containers that share a
network. I usually don't make bare Pods (see Part 6), but making one teaches the anatomy.

Imperative:
```
kubectl run nginx --image=nginx -n nginx      # -n nginx = in the nginx namespace
kubectl get pods -n nginx
```

Declarative (`pod.yml`):
```yaml
kind: Pod            # ← MUST be capital "Pod"
apiVersion: v1
metadata:
  name: nginx-pod
  namespace: nginx
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```
**Mistake I hit:** I wrote `kind: pod` (lowercase) →
`no kind "pod" is registered for version "v1"`. **K8s kinds are Case-Sensitive** → `Pod`, not `pod`.

Look inside + verify it serves:
```
kubectl exec -it nginx-pod -n nginx -- bash     # get a shell inside the pod
  curl 127.0.0.1                                # → "Welcome to nginx!"  (it's serving)

kubectl describe pod/nginx-pod -n nginx         # the full story of a pod
```
`describe` decoded — the useful bits:
- `Node: sanket-kind-cluster-worker/172.18.0.2` → which machine it landed on.
- `IP: 10.244.1.4` → the pod's own cluster IP.
- `QoS Class: BestEffort` → I set NO resource requests/limits (that's a Day-4 topic).
- `Events:` → the timeline (scheduled → pulled image → started). **First place I look when a pod misbehaves.**

**describe vs logs:** `describe` = the *cluster/kubelet* view (scheduling, events, why it won't
start). `logs` = the *app's own* output (why it crashed inside).

---

## Part 6 — Deployments, ReplicaSets, scaling, self-heal

**Why not bare Pods?** A bare Pod has no one watching it — delete it (or its node dies) and it's just
gone, nothing brings it back. A **Deployment** fixes that: I declare "I want N replicas" and a
**controller** keeps N alive forever.

The chain: **Deployment → ReplicaSet → Pods.**
- Deployment controller creates/updates a **ReplicaSet**.
- ReplicaSet controller keeps exactly N Pods alive.

`deployment.yml`:
```yaml
kind: Deployment
apiVersion: apps/v1
metadata:
  name: nginx-deployment
  namespace: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx          # ← MUST match the template labels below
  template:
    metadata:
      labels:
        app: nginx        # ← the pods get this label; the selector finds them by it
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```
> **Key rule:** `selector.matchLabels` MUST equal `template.metadata.labels`, or the API rejects it.
> Labels+selectors are the glue — this same idea is how Services find Pods (Part 7 / tomorrow).

```
kubectl apply -f deployment.yml
kubectl get deployment -n nginx      # READY 2/2
kubectl get pods -n nginx            # 2 pods named nginx-deployment-<hash>-<hash>
```

**Scaling** (change desired state → controller reconciles):
```
kubectl scale deployment/nginx-deployment -n nginx --replicas=5   # → 5 pods
kubectl get pods -n nginx -o wide                                 # spread across worker/worker2/worker3
kubectl scale deployment/nginx-deployment -n nginx --replicas=1   # → back to 1
```
`-o wide` showed pods on different worker nodes → **the scheduler spreads load across machines.**
(This is the payoff of the multi-node cluster.)

**Self-heal:** delete a pod and the ReplicaSet recreates it to keep the count. That "declare desired
state, controller closes the gap" loop = the **reconciliation loop**, the heart of K8s. It's *why*
scaling, self-healing, and rolling updates all work — they're all just "change desired state."

---

## Part 7 — Rolling updates + troubleshooting (learned organically)

Update the image version:
```
kubectl set image deployment/nginx-deployment -n nginx nginx=nginx:1.27.3
```
**Mistake I hit twice (both great lessons):**
1. `dpeloyment` typo → `the server doesn't have a resource type "dpeloyment"`. (Spelling matters.)
2. `nginx=1.27.3` (no repo) → `ErrImagePull`. Correct: `nginx=nginx:1.27.3` (image name needs the
   real repo). This is **ImagePullBackOff** — one of the classic pod failures.

**AHA #5 — rolling update = zero downtime.** While the new (wrong) image failed to pull, the OLD
pods **kept running and serving**. K8s only kills old pods once new ones are Ready. So a bad deploy
never takes the service down:
```
kubectl get pods -n nginx
nginx-deployment-764bdd5cbc-7wxll   0/1   ErrImagePull   ← new pods failing
nginx-deployment-c8f7b948f-7w7tl    1/1   Running        ← OLD pods still up & serving
```
Once I fixed the image → new pods went Running, old ones retired → all 5 on the new version.
That's `maxSurge`/`maxUnavailable` in action — **a top Dublin answer for "how do you deploy without
downtime?"**

---

## Part 8 — Getting MY OWN image into the cluster (the image supply chain)

nginx "just worked" because it's public (pulled from Docker Hub). My custom `product-service:1.0`
image WON'T, and this is the key kind concept.

An image's journey (4 stops):
```
1. docker build  → lands in my HOST Docker daemon
2. a REGISTRY     → Docker Hub / ECR (public/shared warehouse)
3. the NODE's image store → each node has its OWN containerd store
4. kubelet+containerd → runs it
```
**The kind gotcha:** a kind node is a Docker container with its OWN private containerd store — it
**can't see** images in my host Docker daemon. So a locally-built image is invisible; a Pod
referencing it gets `ErrImagePull`.

**Two bridges (stop 1 → stop 3):**
- **Registry way (production/EKS):** `docker push` to **ECR**; nodes pull from ECR.
- **kind shortcut (local):** `kind load docker-image product-service:1.0 --name ecom` → copies the
  image straight into every node's store.

And set **`imagePullPolicy: IfNotPresent`** on the Pod so the kubelet uses the local copy instead of
trying to pull (`Always` would break for a local-only tag).

Verify it actually landed in a node (don't trust — check):
```
docker exec -it ecom-control-plane crictl images | grep product-service
```
**Interview line:** *"kind nodes have isolated image stores, so a locally-built image is invisible —
you either push to a registry or `kind load` it in, and set imagePullPolicy: IfNotPresent. On EKS the
same problem is solved by ECR."*

---

## Quick command cheat-sheet (so far)
```
kind create cluster --name ecom                 # default single-node cluster
kind get clusters                               # list clusters
kubectl get nodes                               # nodes + Ready status
kubectl cluster-info                            # api-server address
kubectl get ns                                  # namespaces
kubectl create ns X   /   kubectl apply -f ns.yml
kubectl apply -f file.yml                        # create/update from YAML (declarative)
kubectl get pods -n NS [-o wide]                 # list pods (wide = node + IP)
kubectl describe pod/NAME -n NS                   # full pod story (events!)
kubectl logs POD -n NS [--previous]              # app output (previous = last crash)
kubectl exec -it POD -n NS -- bash               # shell into a pod
kubectl get deployment -n NS
kubectl scale deployment/NAME -n NS --replicas=N
kubectl set image deployment/NAME -n NS c=img:tag # rolling update
kind load docker-image img:tag --name ecom       # local image → cluster
docker ps                                        # see nodes as containers
docker exec -it NODE crictl ps / crictl images   # look inside a node
```

## Where I am on the roadmap
- ✅ Phase 1 (Docker Compose) done. · 🔄 Phase 2 (Kubernetes) in progress — cluster + Pods +
  Deployments + scaling + rolling updates + troubleshooting understood on nginx.
- **Next:** Services + K8s DNS (so services find each other by name), then ConfigMaps/Secrets, PV/PVC,
  probes — then apply ALL of it to my real ecommerce services (product/order/eureka/mysql) with
  `kind load`.

---
<!-- APPEND-POINT: new chats' learning gets added below this line, in the same continuous story style. -->

# Day — Jul 6: running MY OWN ecommerce app on K8s (the error-driven way)

Okay so until now I was just playing with nginx. Today was the real deal — I took my actual
`product-category` Spring Boot service and tried to run it on my `ecom` kind cluster. And honestly
this was the BEST way to learn, because I didn't fix anything up front — I let every error hit me
first, read it, understood it, and only then fixed it. Every error taught me *why* the next K8s
concept even exists. Let me write the whole journey.

## Step 1 — get my own image onto the cluster

First thing: K8s can't run my app unless the image exists. So I built it like normal Docker:
```
docker build -t product-category:v1 ./ProductAndCategoryMicroservice
```
`docker images | grep product-category` → there it is, `product-category:v1`, ~870MB (chunky, I'll
slim it with multi-stage builds later, not now).

But here's the thing I already learned earlier — my kind node is its OWN isolated Docker container,
it can't see my Mac's docker images. So I loaded it in:
```
kind load docker-image product-category:v1 --name ecom
```
And I verified it actually landed inside the node (don't trust — check):
```
docker exec ecom-control-plane crictl images | grep product-category
# docker.io/library/product-category   v1   cbaf6f170277c   286MB
```
Funny thing — docker said 870MB, crictl says 286MB. That's just uncompressed vs compressed layer
size, same image, different measuring stick. Don't care.

**Do I HAVE to use `kind load`?** No — I could push to DockerHub and the node would pull it over the
internet (that's global, anyone can pull). `kind load` is just the fast, offline, private, local-dev
way. In the CI/CD phase I'll push to a real registry (ECR at Whirlpool) because real EKS in AWS has
zero access to my laptop — it MUST pull from a registry. So I'm learning both, in the right order.

## Step 2 — my first Pod, and my first crash (the `${PORT}` one)

I wrote a bare `pod.yml` by hand. Key line: `imagePullPolicy: IfNotPresent` — "if the image is
already on the node, use it, don't go pull from the internet." Without this, K8s tries to pull
`product-category:v1` from DockerHub, fails → `ErrImagePull`. Critical for kind-loaded images.

`kubectl apply -f pod.yml` → `kubectl get pods` → **STATUS: Error, RESTARTS climbing**. CrashLoopBackOff.

So I read the Events with `kubectl describe pod product-category`. And this is where I learned the
BIGGEST triage lesson:
- The **Events** said: `Scheduled` ✅ → `Pulled: image already present on machine` ✅ → `Created` ✅ →
  `Started` ✅ → then `BackOff`. So the *infrastructure* was flawless. Image found, container started.
- That means the crash is an **APP** problem, not an infra problem. Totally different class.

> **Triage rule I'll never forget:** `describe` (Events) tells you if it's an INFRA problem
> (ErrImagePull, Pending, can't schedule). `logs` tells you if it's an APP problem (crash, bad config).
> Figure out which class first, THEN dig.

So `kubectl logs product-category` and boom:
```
APPLICATION FAILED TO START
Failed to bind properties under 'server.port' to java.lang.Integer:
    Value: "${PORT}"
    NumberFormatException: For input string: "${PORT}"
```
I actually figured this out myself. In `application.properties` I have `server.port=${PORT}`. That
`${PORT}` is a placeholder Spring fills from an ENV VARIABLE at startup. In Docker Compose I fed it
via `env_file: ./.env`, so PORT existed → resolved to 8080. But **a bare Pod does NOT read my .env
file** — that was a Compose feature. I passed no env, so `${PORT}` stayed literally the string
"${PORT}" → can't convert to Integer → boot dies.

**Aha:** the Pod's only job is to run the container. It knows nothing about `.env`. In K8s you supply
env EXPLICITLY. This is literally the bridge into ConfigMaps/Secrets.

## Step 3 — a Pod is (almost) immutable

So I tried to just add the env to the running Pod and re-apply. Nope:
```
Forbidden: pod updates may not change fields other than spec.containers[*].image ...
```
A live Pod lets you change almost NOTHING — only the image, basically. Can't add env, ports, volumes.
Fix = delete and recreate:
```
kubectl delete -f pod.yml && kubectl apply -f pod.yml
```
> **Interview gold:** this is exactly *why nobody runs bare Pods in prod.* To change config you must
> destroy + recreate by hand — no rollout, no safety, service just goes down. A **Deployment** does
> that delete-and-recreate FOR you, gracefully, one pod at a time, with rollback. This annoying error
> IS the argument for Deployments.

## Step 4 — fixed PORT, hit the NEXT layer (MySQL)

Added the env:
```yaml
env:
  - name: PORT
    value: "8080"
```
Re-applied. The app booted PAST the port error into a new error. This peel-one-error-at-a-time thing
is so satisfying. New crash — and I learned how to read a Java stack trace properly: it's a chain of
`Caused by:` blocks, and the **BOTTOM-most `Caused by:` is the true root cause.** Ignore the 50 lines
above it. Mine:
```
Caused by: java.net.UnknownHostException: mysql: Name or service not known
```
(quick trick: `kubectl logs POD | grep "Caused by"` → last line is the root.)

`UnknownHostException: mysql` = my app tried to connect to a host literally named `mysql`, and DNS
said "I don't know anyone called mysql." Where'd that name come from? My config
`jdbc:mysql://mysql:3306/...`. In Compose, `mysql` was a service on my network and Docker's DNS
resolved it. **In K8s there is no `mysql` — I never created it.** The Pod is alone.

**The whole week in one chain of reasoning:**
1. To resolve a name like `mysql`, something must OWN that name → in K8s a **Service** owns a DNS name.
2. For a Service to point at something, a **MySQL Pod** must be running.
3. MySQL needs its data to survive restarts → a **PersistentVolume**.
4. Stateful thing with stable identity → a **StatefulSet**.

That's my Jul 8 task, and the crash literally PROVED why each piece exists. I didn't take anyone's
word for it.

## Step 5 — Pod → Deployment (and two YAML errors on the way)

Time to fix the "bare pod = no self-healing" problem. First I proved the gap: deleted a bare pod →
it's gone FOREVER, nothing brings it back (no controller watching it). That's the whole argument.

Wrote `deployment.yml`. Hit two classic YAML errors:
- `found a tab character that violates indentation` → **YAML forbids tabs, spaces only.** Fixed in vim
  with `:%s/\t/  /g`, and set `:set expandtab shiftwidth=2 tabstop=2` so it never happens again. Every
  YAML on earth (K8s, Actions, compose, Ansible) is tabs-forbidden.
- `unknown field "spec.template.spec.value"` → this error is a MAP of where my indentation broke. It
  said `value` ended up at `spec.template.spec`, but `value:` should sit under the env list item,
  aligned directly under `name:`. Keys of the same map must line up at the same column:
  ```yaml
  env:
    - name: PORT
      value: "8080"   # value lines up UNDER name, not under the dash
  ```

Applied it → `deployment.apps/product-category created`. And now the magic:
```
kubectl get pods
product-category-6b6894bd4b-f4m65   ...
product-category-6b6894bd4b-wqbnz   ...
```

## Step 6 — the Deployment → ReplicaSet → Pod hierarchy

I wrote ONE Deployment but `kubectl get rs` shows a ReplicaSet I never created, and it made 2 pods.
So the chain is:
```
Deployment (product-category)              ← I wrote this
   └── ReplicaSet (product-category-6b6894bd4b)   ← auto-created
          ├── Pod ...-6b6894bd4b-f4m65     ← RS created these
          └── Pod ...-6b6894bd4b-wqbnz
```
And the pod NAME decodes the whole family: `deployment-name` **-** `replicaset-hash` **-** `random`.
I can read a pod's parentage right off its name.

- **Deployment** = the manager I talk to (rollouts, rollback, scaling).
- **ReplicaSet** = the counter it delegates to ("keep exactly 2 alive"). I rarely touch it directly.
- **Pods** = the actual running things.

**The subtle bit (`kubectl get pods --show-labels`):** my new pods have `app=product-category` AND
`pod-template-hash=6b6894bd4b`. The old bare pod had only `app=product-category`. The ReplicaSet
selects on app + pod-template-hash, so it only ever adopts ITS OWN pods, never a stray pod that
happens to share `app=`. That hash is how a Deployment knows which pods are its own — great answer to
that exact interview question.

## Step 7 — self-healing, PROVEN

Deleted one managed pod:
```
kubectl delete pod product-category-6b6894bd4b-f4m65
kubectl get pods   # → product-category-6b6894bd4b-gcbb9  (brand-new suffix, 14s old!)
```
A new pod appeared INSTANTLY to hold the count at 2. The controller saw desired(2) ≠ actual(1) and
reconciled. Same experiment as the bare pod, opposite outcome: **bare pod → gone forever; Deployment
pod → resurrected in seconds.** THAT is the entire reason Deployments exist.

> Note: all these pods are still CrashLoopBackOff because MySQL doesn't exist yet. Doesn't matter —
> self-healing works regardless of whether the app inside is healthy. Different concern.

## Step 8 — wait, everything's on `ecom-control-plane`? (single node + taints)

I noticed in `-o wide` that every pod is on `ecom-control-plane`. There are no worker nodes! Checked:
```
kubectl get nodes           # ONE node, role control-plane
kubectl describe node ecom-control-plane | grep Taints   # Taints: <none>
```
So my `kind create cluster` with no config gave me a **single node that is BOTH brain and muscle** —
control-plane AND worker combined. Every pod has only one place to go.

**The taint bit (interview-critical):** in a REAL cluster, control-plane nodes carry a taint
`node-role.kubernetes.io/control-plane:NoSchedule`. A **taint** = a "keep out" sign on a node;
`NoSchedule` = no regular pod allowed here. That protects the control-plane so my app doesn't fight
etcd/api-server for CPU. But kind REMOVES that taint on a single-node cluster (`Taints: <none>`) —
because if it kept it and there are no workers, nothing could EVER schedule (everything stuck
Pending). So kind strips it so my one node accepts workloads.

> **The chain:** Taint = node repels pods. Toleration = a pod's permission slip to ignore a specific
> taint. Control-plane is tainted → system pods have tolerations → that's how api-server/etcd run
> there but my app doesn't. Classic Q: *"Pod stuck Pending, resources free — why?"* → a taint with no
> matching toleration.

## The two-layers mental model (this one unlocked a lot)

I asked: to get worker nodes do I need a kind config file, and can't `deployment.yaml` do it? And in
prod is that config even in the codebase? The answer is there are **two totally separate layers:**

- **Layer 1 — build the cluster (nodes/machines).** Tool = **kind** locally, **Terraform/eksctl** in
  prod. A kind config or `.tf` file. NOT a Kubernetes object — the API server doesn't even know it
  exists. Owned by the platform/infra team, in a SEPARATE infra repo.
- **Layer 2 — run apps on an existing cluster.** Tool = **kubectl/Helm**. `deployment.yaml`, services,
  etc. Given to an already-running cluster's API server. Owned by app/DevOps team, in the app repo.

A Deployment can NEVER create nodes — it only exists AFTER a cluster exists to receive it. Can't ask a
guest inside the house to build the house. And in prod there's no *kind* config in the app codebase
(kind is local-dev only) — but the cluster is still built from code, just Terraform in a different
repo.

**And the payoff:** my `deployment.yaml` does NOT change when I add worker nodes. It says WHAT ("2
replicas"), never WHERE. The **scheduler** decides placement. Same manifest runs unchanged on my
1-node laptop, a 3-node kind, or a 50-node EKS. That decoupling is why "works on my machine"
disappears. I only touch placement (nodeSelector/affinity/tolerations/topology spread) when I have a
specific reason — 90% of the time I let the scheduler decide.

**Why I'm staying single-node for now:** node count is irrelevant to Pods/Deployments/Services/
ConfigMaps/StatefulSets — they behave identically on 1 node or 100. Multi-node only EARNS its keep on
scheduling day (taints/affinity/spread), so I'll spin up a 3-node cluster THAT day, when the extra
nodes finally have a job. Single-node local is a totally standard industry dev setup anyway (engineers
run 1-node kind/minikube locally, deploy to real multi-node EKS). Rule I'm keeping: **add complexity
only when it unlocks a concept I can't see otherwise.**

## Jul 6 — done ✅
Cluster + my own image loaded + bare Pod + full describe/logs triage + Deployment + self-healing +
single-node/taint reality + the two-layers model. Every concept arrived through a real error I hit
first. Next: **Jul 7 — Services + K8s DNS**, which is exactly what fixes my `UnknownHostException:
mysql`.

---

# Day — Jul 7: my WHOLE app on K8s (MySQL + Eureka + product + order) + the Services/DNS story

Okay so today was huge. Yesterday I only had a lonely product pod crash-looping because it had no
MySQL, no Eureka, nothing to talk to. Today I put the ENTIRE stack on Kubernetes — mysql, eureka,
product, order — got them talking to each other, placed a REAL order end-to-end, and then moved the
whole thing into its own namespace. And like always, every concept showed up as a real error first.

## Step 1 — MySQL, my first STATEFUL thing (Deployment + PVC + Service)

Everything on Jul 6 was **stateless** — my Spring app holds no important data inside itself, so if a
pod dies the Deployment makes a fresh one and nobody cares. A **database is the opposite** — its whole
job is to REMEMBER. And here's the trap I learned: **a container's filesystem is ephemeral.** When a
pod dies, everything written inside it VANISHES. Fine for my app, catastrophic for MySQL (every order
gone on the first restart).

So the whole challenge of a DB on K8s = **how do I give a mortal pod immortal storage?** Answer = the
**PVC/StorageClass/PV chain**:
```
PVC ("I want 2Gi")  →  StorageClass ("here's HOW to make it")  →  PV (the actual disk)
```
- **PVC (PersistentVolumeClaim)** = my order slip. It's NOT a container, NOT a process — it's just a
  record in etcd, a claim ticket. This confused me at first: the PVC is a *contract/pointer* to
  storage, the data actually lives on the **PV**.
- **StorageClass** = the recipe. My cluster's default is `standard` → provisioner `rancher.io/local-path`
  (I checked with `kubectl get storageclass`). On kind that carves the volume out of the NODE's own
  disk. On EKS the default would be `gp3` → a network EBS volume. **Same PVC YAML, the default
  StorageClass decides where the disk comes from.**
- **PV** = the real chunk, **auto-created** by the provisioner. I never wrote a PV — `kubectl get pv`
  showed `pvc-04a3...` appear on its own to satisfy my claim. That's **dynamic provisioning**.

Two things I saw on the StorageClass that matter: `VOLUMEBINDINGMODE: WaitForFirstConsumer` (the PV
isn't created until a pod actually uses the PVC — so my PVC sat `Pending` until the pod scheduled,
that's NORMAL not a bug) and `RECLAIMPOLICY: Delete` (delete the PVC → the PV + data get deleted too;
prod DBs use `Retain`).

The wiring in `mysql-deployment.yml`: `volumes[].persistentVolumeClaim.claimName: mysql-pvc` points at
the PVC, and `volumeMounts[].mountPath: /var/lib/mysql` puts MySQL's data ON the PVC instead of the
throwaway container fs (exact same idea as my Docker Compose `mysql-data:/var/lib/mysql`).

**Errors I hit writing the manifest (all typos, decoded fast):**
- `apiVersoin` → typo, must be `apiVersion`.
- `found a tab character that violates indentation` → YAML forbids tabs (fixed in vim with
  `:set expandtab` + `:%s/\t/  /g`).
- `unknown field "spec.template.spec.value"` → the error path told me exactly where indentation broke;
  `value:` had floated to the wrong level (must align under `name:`).
- `MY_SQL_ROOT_PASSWORD` → wrong env name! The mysql image wants `MYSQL_ROOT_PASSWORD` (no underscore
  between MY and SQL). Sneaky — passes `apply`, then crashes the pod.

**And a great `kind load` lesson:** `kind load docker-image mysql:8.0` FAILED with
`ctr: content digest ... not found` (Docker Desktop's containerd image store vs kind). But the fix
wasn't to fight it — **mysql:8.0 is a PUBLIC image, so I don't need kind load at all.** The kind node
pulled it straight from DockerHub itself. **Rule locked in:** local-only images (my custom builds) →
`kind load`; registry images (mysql, nginx) → the node just pulls them. `crictl images` on the node
proved it — mysql:8.0 was there even though the load failed.

End state: `kubectl get pvc` → `mysql-pvc Bound`, pod `1/1 Running`, and after
`CREATE DATABASE ecommerce_db; CREATE DATABASE order_db;` both DBs existed. **Interview line:** a
single-replica Deployment + PVC is fine for a demo, but you can never scale it (2 pods → both mount the
same RWO PVC → corruption); real DBs use a **StatefulSet** (stable identity + per-replica PVC via
`volumeClaimTemplates`) or offload to **managed RDS**.

## Step 2 — Eureka, and "do I even need it on K8s?"

Deployed eureka-server (this one IS my custom image → `kind load` needed, unlike mysql). It came up and
the logs just showed `Running the evict task` every 60s — that's Eureka's registry eviction timer,
which PROVES the server is alive, just with an empty registry (nothing registered yet).

But the big realization: **Kubernetes already does service discovery natively (Services + CoreDNS), so
Eureka is redundant on K8s.** Eureka = client-side discovery (apps register, clients query Eureka,
client load-balances). K8s = server-side (you just call the Service name, kube-proxy load-balances).
Running both is an anti-pattern — in a real migration you'd RIP Eureka out. I kept it only because my
app code depends on it (`@EnableEurekaClient`).

## Step 3 — order-service, and the payoff of naming Services right

I checked order's `application.properties` and got a pleasant surprise: it needs only ONE env var,
`PORT`. Everything else is hardcoded — `jdbc:mysql://mysql:3306/order_db` and
`http://eureka-server:8761/eureka` — and those hostnames are the EXACT Service names I created
(`mysql`, `eureka-server`). That's why naming Services deliberately matters: the app's baked-in
hostnames just resolve. Order booted, Flyway ran against `order_db`, and it registered:
`registration status: 204` (204 = Eureka accepted it). No code change needed.

(Noted a smell for later: the DB password is hardcoded in `application.properties` — Jul 8 I externalize
it to a Secret.)

## Step 4 — product-category, and reading the LAST "Caused by"

My old Jul 6 product deployment was STILL crash-looping. I assumed MySQL, but the last `Caused by` said
something totally different: `Could not resolve placeholder 'FAKESTORE_BASE_URL'`. So product needs a
SECOND env var (`FAKESTORE_BASE_URL=https://fakestoreapi.in/api/`) that Jul 6's deploy never passed.
**Lesson: trust the actual error, not your assumption.** Also found TWO `application.properties` — a
stale one in `build/resources/main/` (old `127.0.0.1` config) and the real one in `src/main/resources/`
(correct `mysql`/`eureka-server`). A fresh build uses `src/`, so the image was fine — the fix was just
supplying the missing env, **no rebuild**. Added both env vars, 2 replicas, both registered.

## Step 5 — what a Service ACTUALLY is (I had to rebuild this from the base)

I kept using Services without really getting them, so I rebuilt it from two facts I'd seen:
1. **Pod IPs keep changing** — they're all `10.244.0.x`, and every restart gives a new one (I watched
   `.6 → .9 → .12`). So I can NEVER hardcode a pod IP.
2. But order must reach mysql/product. **That's the whole problem a Service solves.**

A Service is a **permanent front desk** in front of mortal pods. Compare:
- mysql POD ip `10.244.0.12` (changes every restart)
- mysql SERVICE ip `10.96.109.133` (**never** changes)

Two different ranges: **pods live in `10.244.x.x`, Services in `10.96.x.x`.** A Service does 3 jobs:
(1) **stable IP**, (2) **stable NAME** (its name becomes a DNS name — THIS is what fixed
`UnknownHostException: mysql`), (3) **load-balances** across matching pods (my product has 2, and
`kubectl get endpoints product-category` showed BOTH pod IPs `10.244.0.15` + `.16`). It finds its pods
via the `selector: app: mysql`, and keeps a live list called **Endpoints** that auto-updates as pods
die/appear.

**The type** is just one setting = "who can reach this front desk?":
- **ClusterIP** (default, all mine) → internal only.
- **NodePort** → also opens a port (30000–32767) on every node.
- **LoadBalancer** → also gets a cloud LB with a public IP.
They STACK: LoadBalancer ⊃ NodePort ⊃ ClusterIP. And the prod reality: you don't give every service a
LoadBalancer (one cloud LB each = expensive) — you use **ONE LoadBalancer + Ingress** to route by
host/path to many ClusterIP services (that's my Whirlpool NGINX-ingress + NLB + Route53 setup). Key
correction I needed: **a Service is NOT a container** — no process, no pod. That `10.96.x.x` is a
*virtual IP* that kube-proxy programs into every node as iptables rules. You'll never see a
"mysql-service container" in `crictl`.

## Step 6 — Kubernetes DNS + the FQDN scheme (how `mysql` becomes an IP)

Something has to turn the word `mysql` into `10.96.109.133`. That's **CoreDNS** — the cluster's phone
book, a real pod in `kube-system`. **Every time I create a Service, K8s auto-creates a DNS record for
it.** The full name follows a pattern:
```
mysql . default . svc . cluster.local
 name   namespace  "svc"  cluster domain
```
So mysql's true FQDN is `mysql.default.svc.cluster.local`. The short name `mysql` works because inside
every pod, `/etc/resolv.conf` has:
```
nameserver 10.96.0.10                     ← CoreDNS
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```
When my app asks for `mysql`, the resolver appends the search domains and tries
`mysql.default.svc.cluster.local` first → found. **The first search domain is my OWN namespace**, which
is why short names ONLY work within the same namespace — from another namespace I'd need
`mysql.<namespace>` or the full FQDN. (`ndots:5` = if the name has <5 dots, try the search list first —
a real DNS-latency gotcha for external calls.)

**I proved it (Task 7):** `kubectl exec -it deploy/order-service -- sh`, then
```
cat /etc/resolv.conf                → nameserver 10.96.0.10 + the search line
getent hosts mysql                  → 10.96.109.133  mysql.default.svc.cluster.local
getent hosts eureka-server          → 10.96.108.41   ...
getent hosts product-category       → 10.96.32.46    ...
```
and those IPs matched `kubectl get svc` exactly. Two-step mechanism I finally nailed: **Step 1 DNS**
(CoreDNS turns name → Service IP), **Step 2 routing** (kube-proxy turns Service IP → a live pod).
`resolv.conf` does NOT contain the IPs — it only points at CoreDNS, which knows them.

And the mind-bender: **CoreDNS is itself fronted by a Service.** `nameserver 10.96.0.10` = the
`kube-dns` Service, whose endpoints are the 2 coredns pods (`10.244.0.2/.3`). It's the same pattern all
the way down — even the DNS system uses a stable Service IP so `resolv.conf` can hardcode it forever.
Two coredns pods = HA (DNS down = everything breaks).

`deploy/order-service` in that exec, by the way, is `kind/name` syntax — kubectl resolves the
Deployment → picks one of its pods → execs there, so I don't have to copy the ugly random pod name.

## Step 7 — port-forward (how my Mac reaches an internal Service)

To hit my ClusterIP services from my laptop I used `kubectl port-forward svc/product-category 8080:8080`.
It builds a temporary tunnel `localhost:8080 → api-server → a pod`. `LOCAL:REMOTE` — left = my Mac's
port, right = the port inside. It BLOCKS (holds the tunnel open) until Ctrl+C, so two services = two
terminals. It's **dev/debug only** — real external traffic uses NodePort/LoadBalancer/Ingress. (Same
thing I used to see the Eureka dashboard.)

## Step 8 — the END-TO-END order, and the Eureka-on-K8s bug I set myself up for

Placed a real order: created a category + product on 8080, then `POST /api/orders` on 7878 with
`{userId, items:[{productId, quantity}]}`. Got a **500**. Read the logs and the root cause was GOLD:
```
java.net.UnknownHostException: product-category-6bb7666fd5-955bl
```
The Feign call order→product went through Eureka, and Eureka handed back the product **pod's hostname**
(`product-category-...`) — and **K8s DNS can't resolve a bare pod name** → connection fails. This is
EXACTLY the `eureka.instance.prefer-ip-address=true` I deliberately skipped weeks ago "to see what
breaks." In Docker Compose it worked (Docker DNS resolved container hostnames); in K8s it doesn't.
**#1 gotcha of Eureka on Kubernetes.**

Fix: make Eureka register the pod **IP** (which IS routable on the flat pod network) instead of the
hostname. And I did it **without a rebuild** — added an env var
`EUREKA_INSTANCE_PREFERIPADDRESS=true` to the product Deployment (Spring relaxed-binding maps the env
var to the `eureka.instance.prefer-ip-address` property). Rolled out, product re-registered with its
IP, re-fired the order → `{orderId, status:PENDING}`, and the DB proved it:
```
order_item: product_id=1, quantity=2, price_per_unit=7999, total_price=15998
```
`price_per_unit=7999` could ONLY have come from the product service via Feign → the whole chain worked.
**Two discovery mechanisms running side by side:** K8s DNS for `mysql`/`eureka-server`, Eureka
client-side for the `ECOMMERCESPRING` Feign call. Interview punchline: on K8s you'd drop Eureka and just
point Feign at `http://product-category:8080` (the Service) — then CoreDNS + kube-proxy handle it, no
hostname problem.

## Step 9 — move the whole app into its own `ecommerce` namespace

Never run apps in `default` in real life. So: `kubectl create namespace ecommerce`, then
`kubectl apply -n ecommerce -f ...` all 9 manifests (NOT the stale `pod.yml`), then delete the old set
from `default`. Three lessons fell out:
- **The MySQL data did NOT move.** A PVC is namespaced → the ecommerce mysql got a fresh EMPTY PVC → I
  had to re-run `CREATE DATABASE ecommerce_db; order_db;`. Stateful workloads don't migrate namespaces
  for free.
- **`Access denied` right after apply was just timing** — the fresh mysql ran a full first-time init
  (~3.5 min on this laptop) during which root auth isn't ready. Once init finished, root worked.
- **Graceful termination** — after deleting the default deployments, `get pods` still showed them as
  `Terminating`, not gone. kubelet sends SIGTERM → waits `terminationGracePeriodSeconds` (default 30s)
  → SIGKILL. Pods don't vanish instantly.
- **Short DNS names still worked** because all four services moved together into the SAME namespace —
  same-namespace short-name resolution. If I'd split them, the split ones would've needed
  `<svc>.<namespace>` FQDNs.

Set `kubectl config set-context --current --namespace=ecommerce` so I stop typing `-n`, re-ran the
order smoke test → `price_per_unit=7999` in the ecommerce `order_db`. **Namespaced vs cluster-scoped**
recap: Pods/Deployments/Services/ConfigMaps/Secrets/PVCs are namespaced; **Nodes/PVs/StorageClasses/
Namespaces themselves are cluster-scoped.**

## Jul 7 — done ✅
Whole stack on K8s (mysql+PVC, eureka, product×2, order), Services + the 3 types, CoreDNS + the FQDN
scheme proven live, port-forward, the Eureka pod-hostname bug fixed with prefer-ip, a real order
transacting end-to-end, and the app relocated into its own namespace. Two discovery systems, one
working system. Next: **Jul 8 — ConfigMaps & Secrets** (externalize that hardcoded MySQL password —
the smell I flagged in Step 3).

---

# Day — Jul 8: get config OUT of the image (ConfigMap + Secret) + get the DB storage RIGHT (StatefulSet)

Two themes today. Theme A = stop baking config into my images (non-secret → ConfigMap, password →
Secret). Theme B = give the database proper storage identity (prove the PVC persists, then upgrade
MySQL from a Deployment to a StatefulSet). And on the way I finally connected ALL the networking
internals — how a request actually reaches a pod, who builds what. Big day.

## Theme A — config out of the image

### Task 1 — Secret + the base64 proof (encoding, NOT encryption)
Made a secret the quick way:
```
kubectl create secret generic mysql-secret --from-literal=password='Sanket@123'
```
`create` = imperative (make it now). `generic` = the type → produces an `Opaque` secret. `--from-literal`
= key=value inline. Then I looked at how K8s stored it:
```
kubectl get secret mysql-secret -o yaml
   data:
     password: U2Fua2V0QDEyMw==          ← base64
   type: Opaque
```
And decoded it in one line:
```
kubectl get secret mysql-secret -o jsonpath='{.data.password}' | base64 -d   → Sanket@123
```
**The whole lesson: base64 is ENCODING, not ENCRYPTION.** No key, fully reversible — anyone with
`get secret` reads it instantly (and it sits in etcd base64, basically plaintext). So a Secret keeps the
password out of the image + git, but the REAL protection is **RBAC** (who can read secrets),
**encryption-at-rest** (KMS in etcd), and **external managers** (AWS Secrets Manager = my Whirlpool
setup). Corrected my own words: it's "decode" not "decrypt" (nothing was ever encrypted), and it's
readable from the API anytime, not just "while the pod runs" — a Secret is a cluster object, and if you
mount it into a pod it also shows up as plaintext files inside that pod.

### Task 2 — the `ecom-config` ConfigMap + `envFrom`
The problem: `application.properties` bakes config into the image → to change the Eureka URL/DB host
for another environment I'd rebuild the image. Bad. So I moved the non-secret bits into a ConfigMap:
```
kind: ConfigMap
data:
  PORT: "8080"
  FAKESTORE_BASE_URL: "https://fakestoreapi.in/api/"
  EUREKA_INSTANCE_PREFERIPADDRESS: "true"
```
(ConfigMap values must be strings — note the quotes on `"8080"`/`"true"`.) Then wired ALL its keys
into the product Deployment with `envFrom` (bulk inject):
```
envFrom:
  - configMapRef:
      name: ecom-config
```
Two real errors here that taught me the YAML structure:
- I wrote `- ConfigMapRef:` (capital C) → `strict decoding error: unknown field ...`. It's `configMapRef`
  (lowercase), case-sensitive.
- Then `name: ecom-config` was at the wrong indent → `unknown field "...envFrom[0].name"`. The `name`
  must be nested UNDER `configMapRef:`, not a sibling. Fixed:
  ```
  - configMapRef:
      name: ecom-config
  ```
`kubectl exec deploy/product-category -- printenv` then showed `PORT=8080`,
`FAKESTORE_BASE_URL=...`, `EUREKA_INSTANCE_PREFERIPADDRESS=true` — all injected FROM the ConfigMap,
image never touched. `envFrom` = pour ALL keys in; `env[].valueFrom.configMapKeyRef` = pick one key.
Volume-mounted config hot-updates; env-injected needs a pod restart.

### Task 3 — inject the password from the Secret via `secretKeyRef`
Added to BOTH product and order Deployments (alongside `envFrom`):
```
env:
  - name: SPRING_DATASOURCE_PASSWORD
    valueFrom:
      secretKeyRef:
        name: mysql-secret
        key: password
```
`env` + `envFrom` coexist. Spring **relaxed binding** maps the env var `SPRING_DATASOURCE_PASSWORD` onto
the property `spring.datasource.password`, so it OVERRIDES the hardcoded value with NO rebuild.
`printenv | grep SPRING_DATASOURCE_PASSWORD` → `Sanket@123`, and `grep -c "Sanket@123" deployment.yml`
= 0 → **the password is out of the manifests entirely, only a reference remains.** Both apps still
`Started` (connected to MySQL). Theme A done: nothing hardcoded, same image everywhere.

## The networking internals I finally connected (the big "aha")

I kept getting confused about kube-proxy, so I traced the WHOLE thing, two cases:

**Normal ClusterIP Service (kube-proxy in the path):** DNS turns the name into a FAKE Service IP
(`10.96.x.x` — no pod actually has it). The app connects to it, and **kube-proxy on the node** catches
that packet (its iptables rules) and REWRITES the destination (DNAT) to a RANDOM real pod IP. So
kube-proxy is the **switchboard** that makes the fake number reach a real phone. Why a fake IP at all?
Because pod IPs change on every restart — the Service IP is STABLE, and kube-proxy keeps the "which pods
are alive" mapping fresh, so the app always dials one stable number.

**Headless Service (StatefulSet, no kube-proxy):** `clusterIP: None` → DNS returns ALL the real pod IPs,
and the APP picks one and connects DIRECTLY. No switchboard. Used when I need a SPECIFIC pod.

**Who builds all this (the control plane side):**
- **controller-manager** runs the endpoints controller: watches Pods+Services, matches pods to a Service
  by its `selector` label, and writes the ready pod IPs into an **EndpointSlice** (the list).
- **kube-proxy** (ONE per node, a DaemonSet — NOT inside every pod) watches Services+EndpointSlices and
  turns them into the node's **iptables DNAT rules**. It's a rule-WRITER; the kernel does the rewrite.
- **CoreDNS** watches the SAME EndpointSlice to answer names. So one source of truth (EndpointSlice)
  feeds TWO consumers (kube-proxy for routing, CoreDNS for naming) — not redundant: the list is the
  PLAN, kube-proxy/CoreDNS are the EXECUTION.
- I asked "why not just DNS → pod IPs directly and skip kube-proxy?" → that IS headless. Normal services
  avoid it because DNS gets CACHED (the JVM caches forever), so a dead pod IP would keep failing; the
  stable Service IP + kube-proxy fixes that live. Trade-off: normal = cluster handles it (dumb client);
  headless = client handles it (smart client, specific pods).

**And the object model that unconfused me:**
- node > pod > container. **A Pod ≈ ONE Docker-compose container** (not the whole compose). Multiple
  compose services = multiple PODS.
- **A pod = ONE IP** — all containers in it share one network (via the hidden `pause` container), told
  apart by PORT (`localhost:port`). Two containers ≠ two IPs.
- **`containerPort` is just documentation** — it does NOT "expose"/open anything (unlike Docker's
  `EXPOSE`). Pods are already reachable cluster-wide. The two-port thing (`port`→`targetPort`) is in the
  SERVICE, not the pod. Outside access = NodePort/LoadBalancer/Ingress.
- **Object vs real:** a Pod object in etcd MIRRORS a real running pod on a node; `status.podIP` is the
  real IP the CNI assigned. A Deployment/Service object is "just a record" controllers act on.
- **api-server** = the guarded front door: auth → RBAC → admission → validate → write etcd → stream
  changes. It NEVER pushes to pods (the kubelet PULLS the pods for its node). **etcd** only STORES +
  rings a doorbell — it never compares. The **controllers** are the ones that compare desired-vs-actual
  and act. Everyone WATCHES the api-server (event-driven, no polling).

The full skeleton I can now recite: *you → api-server → etcd (rings) → controllers build
Deployment→ReplicaSet→Pod → scheduler places → kubelet+containerd+CNI run it → endpoints+kube-proxy+
CoreDNS wire it → user hits Ingress→Service→kube-proxy→pod→CoreDNS→next service→MySQL(PVC).*

## Theme B — storage done right

### Task 6 — prove the PVC actually persists
```
kubectl exec deploy/mysql -- mysql ... -e "SELECT id,title,price FROM product;"   → Nike Air Zoom
kubectl delete pod -l app=mysql          → pod mysql-7b4b96df59-qclg6 deleted; new one -9ng69 born
kubectl exec deploy/mysql -- mysql ... -e "SELECT ...FROM product;"               → Nike Air Zoom STILL there
```
Pod died, brand-new pod (new random suffix), **data survived** because it lives on the PVC/PV, not the
container's throwaway layer. And I learned to read the pod name: `mysql`-`7b4b96df59`-`9ng69` =
Deployment-name - **ReplicaSet hash (pod-template-hash)** - random pod id. The middle part only changes
when the pod TEMPLATE changes (a rolling update); deleting a pod keeps the same ReplicaSet (its AGE was
16h while the new pod was 14s — the RS outlives pods).

`-l app=mysql` selects by LABEL (stamped by `template.metadata.labels`), not by name — because the name
has a random suffix that changes every recreation, but the label stays constant.

### Task 7 — Deployment → StatefulSet (the real payoff)
First the WHY: a Deployment gives pods random names (`mysql-7b4b96df59-9ng69`) and, if scaled, all
replicas fight over ONE shared PVC → corruption. A **StatefulSet** gives **stable ordinal names**
(`mysql-0`), **ordered** startup, and a **PVC per pod** via `volumeClaimTemplates`. Deep question I
worked through: "separate PVC per pod → won't data be inconsistent?" → NO, that's a REQUIREMENT — you
can't share a DB's files between two mysqld (each locks its files, has its own RAM cache). Multiple
replicas each keep their OWN copy, kept in sync by **database replication** (primary streams changes to
replicas), NOT by shared storage. Sharing storage IS the bug; separate storage + replication is the fix.

The storage wiring, Deployment vs StatefulSet (this finally clicked):
- **Deployment:** 3 parts across 2 files — ① the PVC (`mysql-pvc.yml`, separate object) → ② `volumes:`
  in the pod (nickname `mysql-storage`, source = the PVC) → ③ `volumeMounts:` in the container (mounts
  `mysql-storage` at `/var/lib/mysql`). `mysql-storage` is just a NICKNAME I invented to wire volumes ↔
  volumeMounts — not from any file.
- **StatefulSet:** `volumeClaimTemplates` MERGES ①+② — it auto-creates a PVC **per pod** (`data-mysql-0`)
  AND is the volume source, so no separate PVC file and no `volumes:` block. The template's `name: data`
  is both the nickname `volumeMounts` points to AND the PVC prefix.

The build:
```
kubectl delete deploy mysql; kubectl delete svc mysql; kubectl delete pvc mysql-pvc
kubectl apply -f mysql-headless-service.yml      # clusterIP: None (headless)
kubectl apply -f mysql-statefulset.yml           # serviceName: mysql + volumeClaimTemplates
kubectl get pods         → mysql-0  (STABLE name!)  1/1 Running
kubectl get pvc          → data-mysql-0  Bound  1Gi RWO   (volumeClaimTemplates worked)
kubectl exec mysql-0 -- mysql ... CREATE DATABASE ...    # exec by stable name, no random suffix
kubectl rollout restart deploy/product-category deploy/order-service
```
Also switched `MYSQL_ROOT_PASSWORD` to `secretKeyRef` (Theme A + B joined). Verified the headless DNS:
```
kubectl get svc → mysql  ClusterIP  None
getent hosts mysql                                        → 10.244.0.37  (a POD IP, not a 10.96 virtual IP)
getent hosts mysql-0.mysql.ecommerce.svc.cluster.local    → 10.244.0.37  (the stable per-pod name works)
```
Both resolve to mysql-0's real pod IP → headless returns pod IPs directly, and the stable per-pod DNS is
live. StatefulSet payoff proven.

## Industry reality + how this maps to EKS (so I don't over-value the toy)
- **Relational DBs (MySQL/Postgres) in prod → managed service (RDS/Aurora/Cloud SQL), NOT a K8s
  StatefulSet.** App pods on EKS connect to the DB OUTSIDE the cluster. That's the Whirlpool pattern.
- **Stateful middleware (Kafka/Elasticsearch/Redis/Cassandra) → StatefulSet, but via an OPERATOR**
  (Strimzi, ECK, etc.), rarely hand-written.
- **Single-instance apps (Jenkins/Grafana) → a plain Deployment + one PVC** is fine.
- **On EKS the SAME yml files apply** (`kubectl apply -f k8s/`). What changes is the plumbing: image →
  **ECR** (not kind load), StorageClass → **gp3/EBS** (not local-path), external → **LoadBalancer/Ingress
  → ELB/ALB**, DB → **RDS**. And switching my mysql to RDS is just changing `DB_HOST` in the ConfigMap —
  no rebuild. THAT is the whole payoff of Theme A. Terraform builds the cluster (Layer 1); Helm + ArgoCD
  ship the yml (later phases).

## Jul 8 — done ✅
Secret + base64 proof, ConfigMap via envFrom, password via secretKeyRef (out of the image), the full
networking internals (kube-proxy iptables, EndpointSlice, the two flows, api-server/etcd/controllers),
pod=one-IP + object-vs-real, PVC persistence proven, and MySQL upgraded to a StatefulSet with a headless
Service + volumeClaimTemplates + stable `mysql-0` DNS. Next: **Jul 9 — scheduling** (taints/tolerations,
affinity, probes) on a real **multi-node** cluster so pods finally spread.

---

## Deep-dive: how a CPU is REALLY shared (cores, cycles, time-slicing, threads)
*(the foundation under K8s CPU requests/limits — worked out on Jul 9)*

- A **core = a worker**. Apple **M1 = 8 cores** (4 performance + 4 efficiency), **8 hardware threads** —
  Apple Silicon has **no Hyper-Threading/SMT**. `Runtime.getRuntime().availableProcessors()` → `8`.
- A core runs at ~**3 GHz ≈ 3 billion cycles/second**. Each cycle advances whatever thread is running.
- **THE realization (the mental leap):** a core executes **ONE thread at a time**. It does **NOT split its
  cycles among tasks — it splits its TIME.** The OS scheduler switches between runnable threads thousands
  of times/sec, so fast it *feels* parallel. Whichever thread is running owns those cycles until the
  scheduler switches. → **Time is divisible between tasks; cycles are not.** (Teacher analogy: one teacher
  helps students one at a time but switches every few nanoseconds → every student feels continuously
  helped. That's the CPU scheduler.)
- **CPU utilization = work-needed ÷ capacity.** In 1 sec a core does ~3B cycles. Runnable threads need 1B
  → ~33% used. Need 10B → core is 100% and the extra 7B of work **waits in the queue** (that waiting =
  load / throttling).
- **K8s millicores = your slice of CPU-TIME.** `1000m` = one core's full time; `500m` = half a core's time
  (≈half the slices, wait the rest). It's NOT a dedicated physical chip — the node shares all 8 cores; the
  limit just caps your total CPU-time (kernel cgroup CFS quota).
- **A request is NOT one continuous CPU burst.** It alternates: CPU (parse JSON) → **WAIT for MySQL (no
  CPU)** → CPU (serialize) → WAIT for network → done. **During the waits the CPU is free for other
  threads.** That's why an 8-core box handles **hundreds/thousands of concurrent requests** — most
  requests spend most of their life WAITING on I/O, using ~0 CPU.
- **CPU time ≠ wall-clock time.** A request might take 1 s wall-clock but only ~20 ms of real CPU (980 ms
  waiting). Raw math: each request ~1B cycles, M1 does 8×3B = 24B cycles/s → ~24 *CPU-bound* requests/s of
  pure compute — but real APIs are I/O-bound, so far more fit.
- **Tomcat threads:** Spring Boot's embedded Tomcat defaults to **200 max request threads**
  (`server.tomcat.threads.max`), created as needed — independent of core count. At any instant only ~8
  threads (on 8 cores) actually EXECUTE; the other ~192 wait for CPU or are blocked on I/O.
- **@Async:** define your own executor (core=8, max=16–32 for I/O-heavy) instead of the default.
- **Java 21+ virtual threads:** `spring.threads.virtual.enabled=true` → thousands of cheap virtual threads
  multiplexed over a small pool of platform threads; ideal for I/O-heavy services.
- **Why it matters for K8s:** a CPU `limit` caps your share of that time-sliced core → over-limit =
  **throttled** (wait longer for your slices), never killed. Memory over-limit = **OOMKilled** — because
  memory is SPACE (physically finite), not TIME (shareable by waiting).

---

# Day — Jul 9: keeping pods healthy & well-behaved (probes, resources, lifecycle, batch)

Today was all about making the app **production-behaved**: teach K8s to check the app's real health
(probes), tell it how much CPU/RAM each pod gets (resources + QoS), then break things on purpose to
learn the failure modes, and finally add startup ordering (init containers) and a scheduled backup
(Job/CronJob). Plus I finally untangled the whole local-vs-EKS physical picture.

## Task 1 — give the app real health URLs (Spring Boot Actuator)
K8s checks health by **calling a URL** every few seconds (a "probe"). My Spring app had no such URL →
`/actuator/health` was 404. Fix = add `spring-boot-starter-actuator` to both product + order
`build.gradle`, and in `application.properties`:
`management.endpoints.web.exposure.include=health,info`,
`management.endpoint.health.probes.enabled=true` (this switches ON the separate liveness/readiness
groups), `show-details=always`, and `livenessState.enabled=true` / `readinessState.enabled=true`.
Rebuilt as `:v2`, kind-loaded, deployed. **Gotcha:** `curl localhost:8080/actuator/health` FAILED
locally — because the DB host is `mysql` (only exists inside the cluster) and my app runs Flyway at
boot, so with no DB it **crashes before starting** → connection refused. Verified the right way, INSIDE
the cluster: `kubectl exec deploy/product-category -- curl -s localhost:8080/actuator/health/liveness`
→ `{"status":"UP"}` (works because mysql is reachable there).

## Tasks 2 & 3 — the 3 probes and wiring them in
Three probes, each with a DIFFERENT reaction when it fails:
- **Startup** — "done booting yet?" (for slow Spring boot). While it runs, liveness/readiness are HELD
  OFF; only after it passes do they start. Protects a slow app from being killed before it boots.
  `failureThreshold × periodSeconds` = the boot budget.
- **Liveness** — "alive?" → **FAIL = restart the container** (for deadlocks/frozen).
- **Readiness** — "ready for traffic?" → **FAIL = remove from Service Endpoints (no traffic), NO restart**
  (for temp not-ready: DB blip, warm-up).
**The classic mistake:** never make liveness check the DB — if the DB blips, liveness fails → restart →
the DB is still down → restart loop. DB is a READINESS concern. (Spring's liveness group is app-only;
readiness group can include deps — that's why it separates them.)
Wired all four: product/order → `httpGet` on the actuator URLs; eureka → `httpGet /` on 8761 (no
actuator); mysql → `exec mysqladmin ping` (readiness/startup) + `tcpSocket 3306` (liveness), because
MySQL isn't HTTP. Probe methods: **httpGet** (web apps), **tcpSocket** (is the port open?), **exec**
(run a command, exit 0 = pass). YAML errors I hit and decoded: `secretKeyRef` block with `name`/`key`
at the wrong indent (must be nested UNDER secretKeyRef), and a stray duplicate `startupProbe:` line in
eureka → `mapping values are not allowed in this context` (a key sitting where YAML can't accept one).
Proof it works: `kubectl get pods` shows `1/1 Ready` — and that `1` only turns green when the
**readiness** probe passes.

## Tasks 4 & 5 — resources (requests/limits) + QoS
- **request** = reserved amount, used by the **scheduler** to place the pod ("Pending" often = no node
  has enough free requests).
- **limit** = the max. **CPU over limit → THROTTLED (slowed, never killed); memory over limit →
  OOMKilled (137)** — because CPU is time (shareable by waiting), memory is space (finite). (Full
  cores/cycles/time-slicing deep-dive is the section just above.)
- Units: CPU in millicores (`1000m` = 1 core's TIME); memory in Mi/Gi (RAM, not disk).
- **3 QoS classes** (decides who's evicted first when the NODE runs low on memory):
  **Guaranteed** (requests == limits both) → evicted LAST; **Burstable** (has requests, requests < limits)
  → middle; **BestEffort** (nothing set) → evicted FIRST.
Set mysql = **Guaranteed** (`250m/512Mi` req==lim → protect the DB), apps = **Burstable**
(`250m/300Mi` req, `500m/512Mi` lim → baseline + burst room). Verified with
`kubectl get pod -o custom-columns='NAME:.metadata.name,QOS:.status.qosClass'`. **Gotcha:** eureka
first showed `BestEffort` — because I forgot to add the block to `eureka-deployment.yml` / apply it.
Added it → `Burstable`.

## Task 6 — deliberately OOMKill product + right-sizing
Set product `limits.memory: 64Mi` (way below what a JVM needs) → `apply` → the JVM blew past 64Mi →
kernel **OOMKilled** it (`Last State: Terminated, Reason: OOMKilled, Exit Code: 137`) → restart → again
→ `CrashLoopBackOff`. **137 = 128 + 9 = killed by SIGKILL** (the OOM killer). Beautiful side-lesson: my
OLD healthy pods kept `1/1 Running` and serving — the broken new pod never passed readiness, so the
rolling update stayed stuck and never promoted it. **Readiness + rolling update = zero-downtime
protection from a bad config.**
Then answered "how much RAM does Spring actually need?": from the cgroup
`cat /sys/fs/cgroup/memory.current` → **~383Mi used / 512Mi limit** (~75%). That's WHY 64Mi killed it
and 512Mi is comfy. Installed **metrics-server** (kind needs the `--kubelet-insecure-tls` patch) → then
`kubectl top pod` / `kubectl top nodes` show live usage. Real numbers: apps ~340–410Mi RAM and only
**12–35m CPU idle** (way below the 250m request — because idle apps use ~0 CPU; the request reserves for
PEAK). Node at 70% memory. **Right-sizing = measure with `top`, set request ≈ typical usage, limit ≈
peak + headroom.** metrics-server is also what the HPA autoscaler reads.

## Task 7 — readiness gating (break it, watch it drop from Endpoints)
Pointed product's **readiness** probe at a 404 path. Result: the new pod went **`0/1 Running` with
`RESTARTS 0`** — NOT restarted (that's liveness) — and its IP **never joined**
`kubectl get endpoints product-category` (the old ready pods `10.244.0.50/.51` stayed, kept serving).
Reverted → back to `1/1`, re-added to Endpoints. **Readiness fail = pulled from traffic, no restart.
Liveness fail = restart.** Same "unhealthy" feeling, opposite reaction.

## Deep clarification I nailed: what actually restarts a pod
Resource limits are **NOT probes** — they're the **kernel (cgroups)**. `restartPolicy` (default Always)
is the ONLY thing that restarts a container; everything else just KILLS it, then restartPolicy restarts
the dead one. Killers: liveness-fail (kubelet kills), memory-over-limit (kernel OOMKills), app crash
(self-exit). NOT killers: CPU-over-limit (throttled), readiness-fail (pulled from Endpoints).

## Task 8 — init container (wait for MySQL) + sidecar pattern
**Init container** = runs BEFORE the app, to completion, in order; the app starts only after all init
containers exit 0. Added one to product + order (`initContainers:` — sibling of `containers:`):
`busybox:1.36` running `until nc -z mysql 3306; do sleep 2; done` → the app won't boot until MySQL's port
is reachable (no more crash-on-missing-DB). Saw the new `Init:0/1` pod phase → `PodInitializing` →
`Running`. **Sidecar** = a 2nd container running ALONGSIDE the app for its whole life (log shipper,
metrics exporter, service-mesh Envoy proxy) — shares the pod's network+volumes. Init = one-time setup;
sidecar = ongoing helper. Native sidecars (1.28+) = init containers with `restartPolicy: Always`.

## Task 9 — Job + CronJob to back up MySQL (Claude ran this one — I was tired)
**Job** = runs a pod to COMPLETION then stops (batch/one-off), `restartPolicy: OnFailure`, `backoffLimit`
for retries — vs a Deployment which runs forever. **CronJob** = a Job on a cron `schedule` (`0 2 * * *`
= 2 AM daily) via `jobTemplate`. Built a backup PVC + a Job running `mysqldump -h mysql -u root
--databases ecommerce_db order_db > /backup/dump-<ts>.sql` (password via `MYSQL_PWD` from the Secret),
and the same as a nightly CronJob. Job hit `COMPLETIONS 1/1`, pod `Completed`, logs showed
`dump-2026-07-17-011148.sql` (8.2K) written. In prod you'd push the dump to S3.

## The big-picture unblock: local kind vs real EKS
- **Pod ≠ EC2.** **EC2 = a NODE = one whole machine** (e.g. m5.2xlarge 8vCPU/32GB). **A pod = a small
  slice**; ~30 pods bin-pack onto one such node. Guaranteed QoS ≠ owning the whole machine — just your
  small slice reserved.
- **Local kind:** Mac → Docker → ONE node-container (fake node) → all pods share the Mac's 8 cores. So
  horizontal scaling here is just practice (more crowding, not more hardware).
- **EKS:** the **control plane (api-server/etcd/scheduler/controllers) is RUN BY AWS, invisibly** — you
  just get a URL. Your **worker nodes = real separate EC2 machines**. More pods → spread across EC2s =
  real capacity; **Cluster Autoscaler / Karpenter** adds EC2s when pods are Pending.
- **How does a node join?** Nobody hands the control plane node URLs — **each node's kubelet PHONES
  HOME** and registers itself. It needs the api-server URL + a credential; on kind that's injected
  automatically, on EKS a **bootstrap script (EC2 user-data)** fetches the endpoint + authenticates via
  the EC2's **IAM role**, starts kubelet → it registers. Nodes are added/removed by an **Auto Scaling
  Group**. Control plane never pushes to pods — kubelet pulls.
- **Same `k8s/*.yml` runs on both** — only the plumbing changes (ECR for images, EBS for storage, ELB
  for LoadBalancer, RDS for the DB). And RAM is a mostly-fixed floor (~400Mi Spring) while CPU scales
  with req/s — so you handle more traffic by adding pods (HPA), not bigger pods.

## Jul 9 — done ✅
Actuator health URLs, the 3 probes (liveness=restart, readiness=drop-from-traffic, startup=boot-grace),
requests/limits + QoS (Guaranteed/Burstable/BestEffort), the OOMKill lab (137) + right-sizing with
metrics-server, readiness-gating proven, restartPolicy-vs-probes clarified, init container (wait-for-
mysql) + sidecar pattern, and a Job+CronJob MySQL backup. Plus the full local-vs-EKS physical model.
Next: **Jul 10** (multi-node scheduling — taints/tolerations, affinity — so pods finally spread across
real worker nodes).

---

# Day — Jul 10: exposing, autoscaling, rolling out & controlling WHERE pods run

Today's arc: **expose the app to the outside world** (port-forward → NodePort → Ingress) → **autoscale it**
(HPA + a load test that turned into a real incident) → **zero-downtime rolling updates** → **control
placement** (taints/tolerations, affinity, DaemonSet) → **namespace budgets** (ResourceQuota/LimitRange).

## Task 1 — port-forward, and the "it's just a tunnel" lesson
`kubectl port-forward svc/product-category 8080:8080` → `curl localhost:8080/actuator/health` = UP.
Then **Ctrl-C the port-forward and curl again → `Connection refused`.** The whole point: `localhost:8080`
only worked *while the tunnel command ran*. A **ClusterIP Service is internal-only** — my Mac can't reach
it on its own. port-forward is a **temporary, one-person debug tunnel**, never how real users connect.

## Task 2 — NodePort (a real external door)
Service types STACK: `LoadBalancer ⊃ NodePort ⊃ ClusterIP`. A **NodePort** opens a **fixed port
(30000–32767)** on **every node's IP** → `<node-ip>:<nodePort>` routes to the Service → a pod. Three
ports now: **nodePort** (on the node) → **port** (the Service) → **targetPort** (the pod). Made a
`product-category-nodeport` (nodePort 30080). **kind-Mac wrinkle:** the node is a Docker container in
Docker's VM, so I can't `curl 172.19.0.2:30080` from the Mac — I reach it *through the node*:
`docker exec ecom-control-plane curl -s localhost:30080/actuator/health` → UP. On real EKS the node
IP:nodePort is directly reachable (open the security group); the clean kind way is `extraPortMappings`.
NodePort works but is ugly (high ports, need a node IP) → prod fronts it with LoadBalancer/Ingress.

## Task 3 — Ingress vs Service (L4 vs L7) — the concept that ties exposure together
The problem: 20 microservices each needing external access = 20 LoadBalancers ($$$). You want **ONE
smart front door** that routes by URL. That's **Ingress**, and it hinges on **L4 vs L7**:
- **L4** (transport) = IPs + ports. Like reading the **envelope address** — forwards by IP:port, blind to
  content. **A Service is L4** — routes by port, can't see URLs.
- **L7** (application) = HTTP. **Opens the envelope and reads the letter** — the host + path + headers.
  **An Ingress is L7** — routes by URL: `shop.com/products → product Service`, `/orders → order Service`.
**Twist:** an Ingress object is just RULES — it does nothing without an **Ingress Controller** (NGINX,
Traefik, AWS ALB controller) — the actual proxy that reads the rules and routes (same Deployment→
controller pattern; classic gotcha "my Ingress does nothing" = no controller installed). The payoff:
**ONE LoadBalancer → the Ingress Controller → routes by host/path to many internal ClusterIP Services**,
plus **TLS termination** in one place. That's my Whirlpool NGINX-ingress + NLB + Route53. Advanced: the
**Gateway API** (GatewayClass/Gateway/HTTPRoute) is Ingress's role-oriented successor with traffic
splitting. Interview line: *"Service = L4 (port); Ingress = L7 (URL); Ingress needs a controller; one
entry for many services + TLS."*

## Tasks 4 & 5 — Postman end-to-end + metrics-server (review)
Hit the REST stack via port-forward (create category → product → read back → actuator health).
metrics-server already installed Jul 9 → `kubectl top pod` / `kubectl top nodes` show live usage.

## Tasks 6–8 — HPA + the load test that became a REAL INCIDENT (the best lab yet)
The **HPA (HorizontalPodAutoscaler)** reads CPU/mem from **metrics-server** and adjusts a Deployment's
**replicas** to hit a target. The math: `desiredReplicas = ceil(currentReplicas × currentUtil / target)`.
Added an `autoscaling/v2` HPA to product: target **50% CPU**, min 2, max 10. Then load-tested with a
busybox pod firing 30 parallel `wget` loops. What I watched:
```
cpu 99%/50%   → 2 → 4     ceil(2 × 99/50) = 4   ✅ exact math
cpu 192%/50%  → 4 → 8     (HPA's built-in scale-up rate limit: it DOUBLES rather than jumping to 16)
```
The thermostat worked perfectly — **then it hit a wall and everything cascaded:**
```
Pending pod: "0/1 nodes are available: 1 Insufficient memory"
node: memory 3702Mi (94%) requested,  limits 5510Mi (140% — overcommitted!)
```
**Four real lessons fell out of this one incident:**
1. **HPA adds pods; it CANNOT add machines.** The 8th pod couldn't schedule → `Pending`. On EKS this is
   exactly where the **Cluster Autoscaler / Karpenter** launches another EC2 node. On my one Mac node,
   nowhere to go → hard ceiling. *(HPA ↔ Cluster Autoscaler boundary, felt for real.)*
2. **My node is NOT my Mac.** `kubectl top nodes` / `docker stats` showed the node had only **3.83 GiB**,
   not 8 GB — because **Docker Desktop runs a Linux VM (~4GB) and the kind node is a container inside it**;
   the rest of the Mac's RAM is for macOS/browser/IDE. (CPU it *did* see all 8 cores — so CPU was never
   the problem, memory was.)
3. **The scheduler counts RESERVATIONS (requests), not usage.** Actual RAM in use was 3.0GiB but *requested*
   was 3.7GiB (94%) — a booked hotel room counts as full even if the guest is out. `3702 + 300 > ~3920`
   allocatable → the 8th 300Mi pod didn't fit → `Insufficient memory`.
4. **A cascading failure + aggressive probe timeouts.** Node starved of CPU → 6 JVMs booting at once each
   got a sliver → boots took minutes → the **`timeoutSeconds: 1`** liveness/readiness probes (hitting
   eureka's *heavy* `/` dashboard) timed out → kubelet **killed healthy-but-slow pods** → they restarted →
   even more CPU demand → HPA saw 200% and wanted MORE pods → **death spiral.** Even my two original
   healthy pods went `0/1`. So: **`Running` ≠ Ready** (process up, app not booted), and **a too-tight probe
   timeout on a heavy endpoint is a self-inflicted outage** — probes fire hardest exactly when the system
   is already stressed. Fixes: **`timeoutSeconds: 5`** + more CPU headroom (eureka new pod: 0 restarts),
   and **`maxReplicas` is a SAFETY guardrail, not just a cost cap** — I re-added the HPA at **max 4**
   (fits the node). Recovery = delete HPA + scale to 2 → CPU freed → pods finished booting → healthy.
**Interview story:** *"I load-tested an HPA, watched it scale 2→4→8 (ceil math, doubling rate-limit), then
hit `Insufficient memory` — pods went Pending, exactly where a Cluster Autoscaler would add a node. The
starvation caused liveness timeouts that killed healthy pods, so I raised probe `timeoutSeconds` and set
`maxReplicas` to the node's real capacity."* That's a senior-level answer, learned the hard way.

## Task 9 — zero-downtime rolling updates (maxSurge / maxUnavailable)
A **RollingUpdate** replaces pods gradually so healthy ones always serve. Two knobs:
**`maxUnavailable`** = how many pods may be DOWN (below desired); **`maxSurge`** = how many EXTRA above
desired. **Zero-downtime = `maxUnavailable: 0` + `maxSurge: 1`** (boot a new pod, wait for its READINESS,
then kill an old one → capacity never dips). Key realizations:
- The **default** (no `strategy` written) is `RollingUpdate 25%/25%` — I'd been using it all along; at
  `replicas: 2` that rounds to surge 1 / unavailable 0 (already zero-downtime). You only write `strategy`
  to OVERRIDE (guarantee it at any size, go faster, or switch to **`Recreate`** = kill-all-then-start =
  deliberate downtime when two versions can't coexist).
- A Deployment rolls whenever its **pod TEMPLATE changes** — either change image/env/resources + `apply`
  (new pods = new version), or `kubectl rollout restart` (new pods = same version). Changing `replicas`
  or `strategy` alone does NOT roll pods.
- The **readiness probe is the safety net** — a broken build never becomes Ready, so it never replaces the
  running version (the rollout just stalls; old pods keep serving). Saw this in the OOMKill lab.
- `kubectl rollout status / history / undo` = watch, review, and **instant rollback** (undo = roll to the
  previous ReplicaSet, also zero-downtime — that's why old RSes are kept at 0/0).

## Task 10 — controlling WHERE pods run (taints, node affinity, anti-affinity) — all demoed live
Two directions: **taint = the NODE repels pods**; **affinity = the POD chooses.**
- **Taints & tolerations** (node's "keep out" sign): `kubectl taint nodes ecom-control-plane
  demo=true:NoSchedule` → a plain pod went `Pending` ("untolerated taint"); a pod with a matching
  `tolerations` block (the pass) went `Running`. Effects: `NoSchedule` / `PreferNoSchedule` /
  `NoExecute` (evicts). A toleration ALLOWS but doesn't FORCE. Remove with trailing `-`. (Control-plane
  nodes are tainted by default; kind strips it on single-node.)
- **Node affinity** (pod → node by LABEL): labeled the node `disktype=ssd`; a pod requiring `ssd`
  (`requiredDuringSchedulingIgnoredDuringExecution`, operator `In`) → `Running`; a pod requiring `nvme`
  → `Pending` ("didn't match Pod's node affinity"). required = hard; preferred = soft. nodeSelector = the
  simple version.
- **Pod anti-affinity** (spread relative to OTHER pods): a 2-replica Deployment with
  `podAntiAffinity` + `topologyKey: kubernetes.io/hostname` ("don't share a node with my siblings") → 1
  Running, 1 **Pending** ("didn't match pod anti-affinity rules") — because on ONE node it can't spread.
  On a real multi-node cluster the replicas land on DIFFERENT nodes = high availability.
  (`topologyKey: ...zone` spreads across zones; `topologySpreadConstraints` is the modern even-spread.)
Interview: *"Taint = node repels (toleration = pass, allows not forces); node affinity = pod picks a node
by label; anti-affinity = spread replicas across nodes for HA. Pending with free resources? → a taint
with no toleration, an unsatisfiable required affinity, or anti-affinity with nowhere to spread."*

## Task 11 — DaemonSet (one pod on EVERY node)
A **DaemonSet** runs **exactly one pod per node** (no `replicas` — it's automatic; add a node → it gets a
pod). For **node-level agents**: log collectors (Fluent Bit), metrics agents (node-exporter), and — I'd
been running them all along — **`kube-proxy` and `kindnet` ARE DaemonSets** (`DESIRED = node count`; on my
1 node = 1; on 3 nodes = 3). Made a `demo-agent` DaemonSet (pause) → 1 pod. Real DaemonSets carry
**tolerations** so they run on tainted control-plane nodes too. Deployment = N replicas anywhere;
DaemonSet = one per machine.

## Task 12 — ResourceQuota + LimitRange (namespace budgets = multi-tenancy)
- **ResourceQuota** = the namespace's TOTAL ceiling (sum of all requests/limits + object counts). Applied
  one → `kubectl describe resourcequota` showed the killer **Used vs Hard** table
  (`requests.memory 1712Mi / 6Gi`, `pods 5 / 20`). Side effect: once a quota exists, every new pod MUST
  declare requests/limits or it's rejected.
- **LimitRange** = per-container **defaults** (auto-fill missing requests/limits) + **min/max** bounds.
  Proof: a `pause` pod with NO resources got defaults auto-injected (annotation "LimitRanger plugin set:
  cpu, memory request/limit for container"); a pod asking `memory: 2Gi` (over the `max: 1Gi`) was
  **rejected** — "maximum memory usage per Container is 1Gi, but limit is 2Gi".
Together they stop any one namespace from starving a shared cluster and keep containers sanely sized —
the foundation of multi-tenancy.

## Jul 10 — done ✅ (all 12)
port-forward tunnel lesson · NodePort (+ kind docker-exec wrinkle) · Ingress vs Service (L4/L7, single
entry, controller, TLS, Gateway API) · Postman e2e · metrics-server · **HPA + the death-spiral incident
(ceil math, node ceiling, requests-not-usage, cascading failure, probe-timeout outage, HPA↔Cluster
Autoscaler, maxReplicas guardrail)** · zero-downtime rolling updates (maxSurge/maxUnavailable, default
25%, Recreate, readiness gating, undo) · taints/tolerations + node affinity + pod anti-affinity (all
demoed) · DaemonSet · ResourceQuota + LimitRange. **This closes Phase 2 (core Kubernetes).** Next phases:
**Helm → CI/CD → GitOps (ArgoCD) → Terraform/EKS → monitoring (Prometheus/Grafana) → security
(RBAC/NetworkPolicy/external-secrets) → capstone.**

---

# Day — Jul 11: Break-it labs — diagnosing the 5 classic pod failures (the Dublin troubleshooting muscle)

Today was different from every other day. Every day so far I **built** something; today I learned to
**fix** things. The reason: a Dublin interview almost always has a **live-troubleshooting round** — they
hand you a broken cluster, share their screen, and *watch how you think*. The skill isn't memorising
fixes — it's a calm, repeatable **LOOP** that finds the **WHY** for *any* failure. So I deliberately broke
my own app **four different ways** and diagnosed each one like it was production.

## The universal diagnostic LOOP (works for every failure)
1. **`kubectl get pods`** — read **STATUS** + **RESTARTS** → which of the ~5 failure types is it?
2. **`kubectl describe pod <pod>`** — the **Events** at the bottom + each container's **Last State / Reason
   / Exit Code**. This alone cracks image / schedule / config / OOM failures.
3. **`kubectl logs <pod> --previous`** — for a crash, the death message lives in the **PREVIOUS (dead)**
   container, not the current one.
4. **`kubectl exec -it <healthy-sibling> -- sh`** — live proof (can I reach the DB? is the env var set?).
Exit codes: `0` clean · `1` app error · `137` SIGKILL/OOM · `143` SIGTERM · `139` segfault.

## Lab #1 — CrashLoopBackOff (app starts then dies)
I injected a bad `SPRING_DATASOURCE_URL` (host `wrong-mysql-host`) as an env override. The pod started
flapping `Running → Error → CrashLoopBackOff`, RESTARTS climbing. `describe` showed `Exit Code: 1` (app
error, not OOM) and that the `wait-for-mysql` init had **passed** (mysql was up — so the problem was
downstream, in the app). Then the key skill: **reading the Java "onion".** A Spring stack trace is
layered — outer = vague symptom, each `Caused by:` one layer deeper — so you **read DOWN to the LAST
`Caused by:`**: `BeanCreationException → FlywaySqlException → CommunicationsException → **java.net.
UnknownHostException: wrong-mysql-host: Name or service not known**`. That last line is the **root cause**:
DNS couldn't resolve the host. Everything above it is just the failure rippling up.

**The big aha — why "Crash" + "Loop" + "BackOff":** a container is just **one process** (my JVM). It
**exited** → that's the *crash*. The pod's **`restartPolicy` defaults to `Always`** — a standing promise
*"if this ever stops, start it again"* — so the **kubelet** restarts it. But the app dies again (host
still wrong), so it restarts again → the *loop*. It's a collision: kubelet always restarts, my app always
dies. And to avoid a "hot loop" burning the node, the kubelet **waits longer and longer between tries**
(10s → 20s → 40s → … capped at **5 min**) = exponential *back-off*. The kubelet restarts it **in place**
(same pod, same name, same IP) — that's why RESTARTS climbs but the pod name never changes.

## The DNS deep-revision (live proof of Jul 7's theory)
I proved the whole DNS story from Jul 7 with a real `nslookup`. I ran a throwaway busybox
`nslookup mysql` and watched the **search-domain walk** happen for real. Every pod has an
**`/etc/resolv.conf`** the kubelet wrote:
```
nameserver 10.96.0.10                                             # CoreDNS (the cluster's phone book)
search ecommerce.svc.cluster.local svc.cluster.local cluster.local   # suffixes to try
options ndots:5                                                   # when to use them
```
Because `mysql` has **0 dots** (< 5), `ndots:5` says *"treat it as a short name — append each suffix and
try those first."* So it asked CoreDNS `mysql.ecommerce.svc.cluster.local?`, `mysql.svc.cluster.local?`,
`mysql.cluster.local?` — the wrong ones returned **NXDOMAIN** (*"NoneXistent DOMAIN"*, not an error — just
"no such name"), and the one matching my real Service resolved to `10.244.0.49`. The **bad host** got
NXDOMAIN on *every* suffix and no address = **exactly the app's `UnknownHostException`.** Two clean jobs I
finally separated: **CoreDNS = the phone book (name → IP); kube-proxy = the switchboard (ClusterIP → real
pod).** And a bonus: `mysql` resolved to a **pod IP** (`10.244.x`), not a `10.96.x` virtual IP — proving
it's a **headless** Service (returns the real pod IP, so the client **skips the kube-proxy hop**). The
resolver always uses the **caller's** resolv.conf, never the target's.

## Lab #2 — Init:0/1 hang (a totally different beast)
I scaled mysql to 0 (`kubectl scale statefulset mysql --replicas=0`) and `rollout restart`ed product. A
fresh pod stuck at **`Init:0/1` forever.** The `wait-for-mysql` init container runs
`until nc -z mysql 3306` — a gate that only opens when the DB port answers. With mysql gone it **never
passes**, so the init container **never finishes** → the app container never starts. This is **NOT a
crash** — nothing died, so no restart, no backoff, just a **silent freeze**. `describe` showed
`Initialized: False`, the init container `State: Running`, the app container `Waiting: PodInitializing`
with an **empty Container ID** (never created). `logs -c wait-for-mysql` showed **`nc: bad address
'mysql'`** — and that tied straight back to headless: **mysql at 0 pods → empty EndpointSlice → CoreDNS
has no record → the name doesn't resolve at all.** (A *normal* ClusterIP service would still resolve to
its stable VIP and give "connection refused" instead.) New diagnostic flag: **`-c <container>`** = *which
container* (space) vs Lab #1's **`--previous`** = *which dead instance* (time). I even tried `--previous`
here and got `previous terminated container not found` — because nothing terminated. It **self-healed** the
instant I scaled mysql back to 1: dependency returns → init exits 0 → app boots → `1/1`.

## The rollout-pause bonus (ties back to Jul 10)
Scaling mysql back triggered a *storm* of pods. Turned out my `rollout restart` had been **FROZEN**: with
**`maxUnavailable: 0`**, Kubernetes refused to kill a healthy old pod until the stuck new pod became Ready
— so my 2 old pods **kept serving through the entire outage.** The moment the new pod went Ready, the
paused rollout **resumed** and swapped old → new one at a time (`maxSurge: 1`). That's the zero-downtime
safety net working: **a broken deploy PAUSES instead of causing an outage**, and auto-resumes when pods
can pass readiness. (And `get rs` showed ~12 old ReplicaSets at `0/0` — that's my **rollback history**,
kept for `rollout undo`.)

## Lab #3 — ImagePullBackOff (fails before the app runs)
A throwaway pod with `image: product-category:v99-nope`. It flapped `ErrImagePull → ImagePullBackOff`
(same retry+backoff shape as CrashLoop, applied to *pulling*). Events had the answer — **no logs exist**
because the container was never created:
`Failed to pull image ... "docker.io/library/product-category:v99-nope": pull access denied, repository
does not exist or may require authorization`. **Two lessons:** (1) Kubernetes rewrote my bare
`product-category` into **`docker.io/library/product-category`** — a bare name defaults to **Docker Hub**,
`library/` = its official-images namespace. My image only exists because I **`kind load`ed** it onto the
node, so a *not-loaded* tag falls back to Docker Hub and dies. (2) *"denied OR doesn't exist"* is
**deliberately ambiguous** — registries hide whether a private repo exists, so a **typo** and a **missing
`imagePullSecret`** produce the **same** message → always check both.

## Lab #4 — CreateContainerConfigError (image fine, config missing)
A pod with `envFrom` a ConfigMap that doesn't exist. The image **pulled fine** (`Pulled: busybox already
present`) but the container couldn't be built: **`Error: configmap "does-not-exist-config" not found`.** So
it fails **one step later** than an image error — at **config assembly** (the kubelet builds the env from
ConfigMaps/Secrets *before* creating the container). `describe` even listed
`Environment Variables from: does-not-exist-config ConfigMap Optional: false` — **`Optional: false`** =
*"required, fail if missing"* (`optional: true` skips it silently). No logs again — answer in Events.

## The 5-failure diagnostic map (my cheat card)
| STATUS | what broke | **where the answer is** | root causes |
|---|---|---|---|
| `ImagePullBackOff`/`ErrImagePull` | can't fetch image | **describe → Events** (no logs) | bad tag · not kind-loaded · private no creds · rate limit |
| `CreateContainerConfigError` | can't build env | **describe → Events** (no logs) | missing ConfigMap/Secret/key |
| `CrashLoopBackOff` | app starts then exits | **logs --previous** | bad DB URL · missing env · migration fail · port taken |
| `Init:0/1` (init hang) | init never completes | **logs -c \<init\>** | dependency (DB) down |
| `Pending` | can't schedule (or can't create) | **describe → Events** | insufficient cpu/mem · taint · affinity · no PVC · (image/config) |
| `OOMKilled` (137) | exceeded `limits.memory` | **describe → Last State** + logs | limit too low · leak |

## Ticket 3 — readiness fails → Service drops to ZERO (routable) endpoints ("deployed but unreachable")
The sneaky one — the pod is `Running`, `describe` looks fine, the deploy "succeeded"… but no traffic
reaches it. I broke it with an nginx demo whose `readinessProbe` pointed at port **9999** (nothing there):
the pod went `0/1` (Running but NOT Ready). The chain: readiness fails → the pod's Ready condition = False
→ the **EndpointSlice controller** flips that endpoint to `ready: false` → **kube-proxy stops routing to
it** → the Service is a front door to an empty room. (No restart — readiness never restarts, unlike
liveness.)

**Big correction I hit the hard way:** an **EndpointSlice does NOT remove the not-ready pod** — it KEEPS
the IP but tags it `conditions.ready: false`. So `kubectl get endpointslices` still *lists* the address
(the column doesn't show the flag!); the truth is in `-o yaml` (`ready: false`) or in the OLD
`kubectl get endpoints <svc>`, which shows only ready ones → **`<none>`**. Also: EndpointSlices are named
`<service>-<random>` (e.g. `readiness-demo-service-xj9nz`) because a Service can have MANY slices — they
**shard** the endpoint list (~100 per slice) so a 5000-pod service doesn't rewrite one giant object on
every tiny change. That sharding is the whole reason EndpointSlice replaced the old single `Endpoints`
object.

Two concepts finally clicked here:
- **Why a Service needs its OWN selector even though the Deployment has one:** a label (`app: x`) is a
  **TAG** on the pods — NOT the pod's name (the name is auto-generated `-hash-random`; many pods share
  one label). `template.labels` STAMPS the tag; the **Deployment selector** uses it to know which pods to
  MANAGE (scale/self-heal); the **Service selector** uses the SAME tag to know which pods to ROUTE to.
  Two different bosses, one shared badge — Kubernetes' loose coupling is all via labels.
- **The clean division of labour:** the **Service** holds the selector + gets a ClusterIP (stored in
  etcd); the **EndpointSlice controller** (in controller-manager) WATCHES ready pods and WRITES the
  endpoint list; **kube-proxy** READS that list and writes the node's iptables (ClusterIP→pod); **CoreDNS**
  maps the name→ClusterIP. So: **CoreDNS = phone book (name→IP); kube-proxy = switchboard (ClusterIP→pod);
  the EndpointSlice controller BUILDS the list** — NOT kube-proxy (which only consumes it).

Interview: *"Running but 0/1 and the Service returns nothing = readiness failure → the endpoint is flagged
`ready:false` → kube-proxy skips it. Quick tell: `kubectl get endpoints <svc>` shows `<none>`."*

## Ticket 4 — a `Pending` pod that can NEVER schedule
Made a pod requesting `cpu: 64` + `memory: 200Gi`. Stuck `Pending` forever: `Node: <none>`,
`PodScheduled: False`, and the event `FailedScheduling: 0/1 nodes are available: Insufficient cpu,
Insufficient memory. preemption: not helpful`. Totally different from a container failure — the container
never reached a node, so **NO logs**; the answer is the **scheduler's decision** (`describe` Events, from
`default-scheduler`) + **node capacity** (`describe node`).

The real math, straight from my node: `Allocatable cpu: 8, memory ≈ 3919Mi`; already-requested
`2400m / 2458Mi`; so free ≈ `5850m / 1717Mi`. My request (64 cores / 200Gi) exceeds even the node's
**TOTAL** — so it can't fit even on an *empty* node, which is exactly why "preemption is not helpful"
(evicting everything still leaves only 8 cores). Fix = right-size the requests (`250m/256Mi` → schedules
instantly). Two gems: **Capacity vs Allocatable** — equal on kind, but on a real node
`Allocatable = Capacity − system/kube-reserved`, so a "16Gi" node offers ~14.5Gi; the scheduler always
uses **Allocatable**. And the node's pod list shows the **whole control plane as pods** (etcd, apiserver,
scheduler, controller-manager, coredns×2, kube-proxy, kindnet, metrics-server) — the single-node model,
proven on screen.

## Ticket 5 — OOMKilled on order, and the JVM-vs-container trap
Capped order's `limits.memory` at 128/140Mi → OOMKilled, `Exit 137`, restarts climbing. The deep part
(interview gold): **`-XX:MaxRAMPercentage` sizes only the HEAP, not the JVM's TOTAL.** Total = heap +
non-heap (metaspace + ~200 Tomcat thread stacks + code cache + native), and for Spring Boot the non-heap
**floor alone** is ~200Mi+. So even with `MaxRAMPercentage=75` (heap = 96Mi of 128Mi), total ≈ 300Mi >>
128Mi → OOM. **No percentage fits a Spring Boot app into 128Mi** — the limit must be ≥ the app's real
footprint (~383Mi, measured Jul 9). The fix that worked: `512Mi` limit + `JAVA_TOOL_OPTIONS=
-XX:MaxRAMPercentage=75.0` → healthy (heap ≤ 384Mi + ~128Mi non-heap fits).

Two more lessons banked:
- **`describe` showed `State: Waiting/CrashLoopBackOff` + `Last State: Terminated/OOMKilled/137`.** So
  **CrashLoopBackOff is just the LOOP WRAPPER — it never tells you *why*.** Read **Last State → Reason**:
  `Error/1` = app error (dies LOUD, logged stack trace); `OOMKilled/137` = memory kill (dies SILENT — the
  `logs --previous` ended at `HikariPool-1 - Starting...` then *nothing*, because SIGKILL is instant and
  gives the JVM no chance to log).
- **`apply` vs `rollout restart`:** `apply` pushes your FILE (and rolls if the template changed);
  `rollout restart` IGNORES your file and cycles pods from the LIVE template + a timestamp. And
  `configured` doesn't always mean a rollout — it can just be the `last-applied-configuration` annotation
  updating (I got fooled: adding `terminationGracePeriodSeconds: 30` = the default = no effective change =
  no roll). To verify a field actually landed, grep the live `kubectl get … -o yaml`.

## Ticket 9 — PodDisruptionBudget + graceful shutdown (and: MEASURE before you cargo-cult)
**PDB** guards **voluntary** disruptions (drain / upgrade / evict — deliberate), NOT involuntary
(crash/OOM). `kubectl get pdb` → **`ALLOWED DISRUPTIONS = currentHealthy − minAvailable`** (2 pods,
minAvailable 2 → 0; minAvailable 1 → 1). That number is what a `drain` obeys pod-by-pod. Didn't run a real
`drain` (single node → it'd evict the whole app with nowhere to reschedule).

**Graceful shutdown:** when a pod is deleted it gets `SIGTERM`; there's a race (endpoint-removal vs
SIGTERM) that a `preStop: sleep 10` closes by delaying SIGTERM so kube-proxy de-routes first.
**`terminationGracePeriodSeconds` is a MAX / deadline, not a fixed wait** — `SIGTERM → wait UP TO 30s →
SIGKILL only if still alive`. And it applies ONLY to graceful termination — **an OOMKill bypasses it
entirely** (instant kernel SIGKILL, no SIGTERM, no grace; two different doors of death).

The senior move I learned: **measure first.** `time kubectl delete pod <product>` = **~6.3s** — the app
already shuts down cleanly on SIGTERM, well inside the 30s grace, no SIGKILL needed (30s is the ceiling,
not a wait). On my single node with no live traffic, `preStop` would just add 10 idle seconds for zero
benefit → I **deliberately did NOT add it.** (In busy multi-node prod it's cheap insurance.) Concept
banked; measurement said "not needed here."

## Ticket 10 — `kubectl debug` / ephemeral containers (debug slim images)
Prod images are often **slim/distroless** (no shell, no curl) → you can't exec-and-debug. `kubectl debug
-it <pod> --image=nicolaka/netshoot --target=<container> --profile=general` injects a **temporary,
tool-packed container INTO the running pod**, sharing its namespaces, and **does NOT restart the pod**
(safe on live prod). *(My own image happened to HAVE curl, so `exec` worked — but the tool is essential
for the many images that don't.)*

Proof it truly shares the pod: from the netshoot shell, `curl localhost:8080/actuator/health` hit **the
app** (shared NETWORK namespace → `localhost` = the app); `nslookup mysql` → `10.244.0.92`; `nc -zv mysql
3306` → **succeeded**; and `ps aux` showed **`PID 1  java -jar app.jar`** next to the netshoot `zsh` —
because `--target` shares the app container's PROCESS namespace. `kubectl get pods` after = same pod,
RESTARTS unchanged. Interview: *"distroless pod, can't exec → `kubectl debug` with an ephemeral netshoot
container; shares network+process namespaces; no restart, no rebuild."*

## Ticket 7 — my troubleshooting decision-tree (the live-round algorithm)
The whole point of the break-it labs, distilled into one repeatable flow I can run under pressure:
**ALWAYS start:** `get pods` (STATUS · READY · RESTARTS) → `describe pod` (Events + Last State + Exit Code).
Then branch:
- `Pending` / `PodScheduled: False` → **scheduler** → `describe` Events (Insufficient / taint / affinity / PVC). *No logs.*
- `ImagePullBackOff` → `describe` Events (bad tag / not `kind load`ed / no creds). *No logs.*
- `CreateContainerConfigError` → `describe` Events (missing ConfigMap/Secret/key). *No logs.*
- `Running` but `0/1` → **readiness** → `get endpoints <svc>` = `<none>`.
- `Init:0/1` → `logs -c <initContainer>` (a dependency it waits on is down).
- `CrashLoopBackOff` → `logs --previous` + Last State: `Exit 1` = app error (loud) / `Exit 137` = OOMKilled (silent → raise memory).
**Shortcuts:** RESTARTS *climbing* → it ran & died → `logs --previous`; RESTARTS *0* + not running → never ran → `describe` Events. Exit codes: `0` clean · `1` app error · `137` OOM/SIGKILL · `143` SIGTERM · `139` segfault.

## Jul 11 — DONE ✅ (Week-1 milestone banked)
All **10 tracker tickets** done: the **5 classic pod failures diagnosed cold** (CrashLoop, ImagePull,
CreateContainerConfigError, Pending, OOMKilled) via one repeatable loop, PLUS the readiness→zero-endpoints
outage, the PodDisruptionBudget + graceful-shutdown-but-measure-first insight, and `kubectl debug`
ephemeral containers. Bonus depth: a live DNS/`resolv.conf`/EndpointSlice revision, the
`restartPolicy`+exponential-backoff mechanism, the `maxUnavailable:0` rollout-pause safety net (seen ~4×),
the JVM heap-vs-total / `MaxRAMPercentage` trap, `apply` vs `rollout restart`, `terminationGracePeriodSeconds`
as a deadline (and OOM bypassing it), and the CoreDNS=phonebook / kube-proxy=switchboard / EndpointSlice-
controller=list-builder division of labour. **This is exactly the Dublin live-troubleshooting-round skill.**
Next: **Jul 12 = rest; Jul 13 = Phase 3 begins — Helm** (why Helm/templating/values/releases beats raw
`kubectl`, then the umbrella chart `ecom`).

---

# 🧠 Kubernetes on one page (the crammable revision sheet)

Everything above, distilled. If I can explain this page in plain words, I can pass the K8s round.

## Every object at a glance
| Object | What it is (plain words) | When I reach for it |
|---|---|---|
| **Pod** | smallest unit — 1+ containers sharing **one IP** + storage | almost never alone; the thing everything else creates |
| **ReplicaSet** | keeps exactly **N identical pods** alive | auto-made by a Deployment; I rarely touch it |
| **Deployment** | manages ReplicaSets for a **stateless** app (rollout / rollback / scale) | ~90% of my workloads (product, order, eureka) |
| **StatefulSet** | **stable names** (`mysql-0`), ordered start, **a PVC per pod** | databases, Kafka — anything with identity/state |
| **DaemonSet** | **exactly one pod per node** (no `replicas`) | node agents: logs, metrics, `kube-proxy`, CNI |
| **Job** | run pod(s) **to completion** then stop | one-off batch (migration, a backup) |
| **CronJob** | a Job on a **schedule** (`0 2 * * *`) | nightly backups / reports |
| **Service** | **stable IP + name** in front of mortal pods; load-balances | every app other apps or users must reach |
| ↳ ClusterIP / NodePort / LoadBalancer / **headless** | internal-only / node-port / cloud-LB / **direct pod IPs** | "who can reach it" (they stack; headless = no kube-proxy) |
| **Ingress** | **L7 URL router** → many Services + TLS (needs a **controller**) | one entry point for many services |
| **ConfigMap** | non-secret config **out of the image** | env/files that differ per environment |
| **Secret** | base64 config (**encoding, not encryption**) | passwords/tokens (+ RBAC / KMS / external mgr for real safety) |
| **PVC → StorageClass → PV** | claim → recipe → real disk (**dynamic provisioning**) | any pod that must keep data |
| **HPA** | **auto-scales replicas** on CPU/mem (reads metrics-server) | traffic-driven scaling (adds pods, not nodes) |
| **PodDisruptionBudget** | keep ≥ N pods during **voluntary** disruptions (drains) | protect availability during node maintenance |
| **ResourceQuota / LimitRange** | namespace-total cap / per-container defaults+min/max | multi-tenant fairness |
| **Namespace** | a **folder** isolating resources | separate teams / environments |

## The big mental models (the "why it all works")
1. **Desired state + reconciliation** — I declare *WHAT* I want; **controllers loop forever** to make
   reality match. This ONE idea powers scaling, self-healing, and rolling updates — they're all just
   "change the desired state and let the controller close the gap."
2. **Everything goes through the api-server.** kubectl / kubelet / scheduler / controllers all talk to
   it. **etcd** only STORES + rings a doorbell (never compares); **controllers** compare desired-vs-actual
   and act; the **kubelet PULLS** its node's pods (the control plane never pushes). Event-driven, no polling.
3. **Name → IP → pod (two hops).** **CoreDNS = phone book** (name → the Service's stable ClusterIP);
   **kube-proxy = switchboard** (ClusterIP → a live pod IP, via iptables DNAT). The **EndpointSlice
   controller** builds the list of ready pod IPs that both read. **Headless** skips kube-proxy (DNS hands
   back the real pod IPs).
4. **requests vs limits.** `request` = **reserved** (the scheduler's booking math); `limit` = the **cap**.
   **CPU over-limit → THROTTLED** (time is shareable by waiting); **memory over-limit → OOMKilled (137)**
   (space is finite). QoS: Guaranteed (req==lim) evicted last → BestEffort (nothing set) evicted first.
5. **The diagnostic loop (any failure).** `get pods` (classify) → `describe` (Events + Last State + Exit
   Code) → `logs --previous` (crash) / `logs -c <init>` (init) → `exec` (live proof). No-logs failures
   (ImagePull / ConfigError / Pending) live entirely in `describe → Events`.

## Top interview Q&A (consolidated — the night-before cram)
- **docker-compose vs Kubernetes?** Compose orchestrates containers on **one machine**; K8s orchestrates
  them **across a cluster** with self-healing, scaling, and rolling updates, all driven by desired-state.
- **Why not run bare Pods?** No controller watches a bare Pod → no self-heal, no rollout, no rollback. A
  **Deployment** keeps N alive and replaces/rolls them gracefully.
- **How does a Service find its pods?** By **label selector** → the endpoints controller writes the ready
  pod IPs into an **EndpointSlice** → kube-proxy routes to them; pods die/appear and the list auto-updates.
- **Deployment vs StatefulSet?** Deployment = interchangeable **stateless** pods (random names, shared
  nothing); StatefulSet = **stable identity** (`mysql-0`) + **a PVC per pod** for state.
- **How does `mysql` become an IP?** The pod's `/etc/resolv.conf` points at CoreDNS → returns the Service
  **ClusterIP** → kube-proxy DNATs it to a real pod. (`ndots:5` + search domains explain the short name.)
- **Zero-downtime deploy?** `RollingUpdate` with **`maxUnavailable: 0` + `maxSurge: 1`** + a **readiness
  gate** — a bad build never becomes Ready, so the rollout **stalls** instead of dropping traffic.
- **Liveness vs readiness?** Liveness fail → **restart**; readiness fail → **removed from the Service** (no
  restart). **Never DB-check liveness** (a DB blip would restart-loop a healthy app).
- **CPU vs memory over-limit?** CPU → **throttled** (never killed); memory → **OOMKilled (137 = SIGKILL)**.
- **Pod stuck `Pending` with free resources?** A **taint** with no toleration, an unsatisfiable
  **affinity**, or an **unbound PVC** — read `describe → Events`.
- **Diagnose the 5 classic failures?** `ImagePullBackOff` (bad image → Events) · `CreateContainerConfigError`
  (missing ConfigMap/Secret → Events) · `Pending` (scheduler → Events) · `CrashLoopBackOff` (app dies →
  `logs --previous`, read the last `Caused by:`; Exit 1 = app, Exit 137 = OOM) · `OOMKilled` (raise memory).
- **HPA vs Cluster Autoscaler?** HPA adds **pods**; when pods go `Pending` for lack of capacity, the
  **Cluster Autoscaler / Karpenter** adds **nodes**.
- **Is a Secret secure?** base64 = encoding, fully reversible. Real protection = **RBAC** (who can read) +
  **encryption-at-rest** (KMS in etcd) + **external managers** (AWS Secrets Manager).
- **Local kind vs EKS?** **Same YAML**; only the plumbing changes — images → **ECR**, storage → **EBS/gp3**,
  external → **ELB/ALB**, DB → **RDS**, and the **control plane is AWS-managed** (invisible).

---

# 🖥️➡️☁️ Node reality — kind (container) vs EKS (EC2 VM): the full internal picture

> Added Sep 2026 while learning Argo CD on a local `kind` cluster. The whole point: the **mechanics are
> identical** local vs cloud — only *what a node physically is* changes. Nail this and `kind` practice = EKS prep.

## 1. What a "node" physically IS (the core difference)
- **`kind` node = a Docker CONTAINER** on my Mac. `kind create cluster` with 3 nodes → 3 containers
  (`argocd-cluster-control-plane`, `-worker`, `-worker2`). Prove it: `docker ps` shows them as containers.
  → So a **pod is a container running *inside* a node-container** (container-in-container — a kind quirk,
  because kind has no real VMs to hand out).
- **EKS node = a real EC2 VIRTUAL MACHINE.** No outer container wrapper. Pods are containers running
  **directly on the VM** via containerd. The container-in-container thing does NOT exist on EKS.
- The node **name** is auto-generated either way — I never name nodes:
  - kind → `<cluster>-worker`, `<cluster>-worker2` (kind appends the number).
  - EKS → `ip-10-0-1-42.eu-west-1.compute.internal` (from the instance's private IP).

## 2. The inner flow when I deploy (exact hand-offs — who does what)
When a Deployment is applied, FIVE components act in order. Two things I first got wrong are ✅-corrected:

1. **kube-apiserver** — the ONLY component that talks to **etcd**. Everything goes through it. It validates
   the object and writes it to etcd.
2. **etcd** — the database. Stores every object (Deployment, ReplicaSet, Pod, …) — the source of truth.
3. **kube-controller-manager** — ~30 control loops in ONE binary. The **Deployment controller** makes a
   **ReplicaSet**; the **ReplicaSet controller** makes the **Pod objects** — but with **NO node yet**.
   ✅ *Correction: the controller-manager does NOT pick the node.*
4. **kube-scheduler** — watches for node-less pods, scores the nodes (free resources, taints, affinity), and
   **writes `nodeName` into the pod object**. "Scheduling" = just filling in that one field. It does NOT
   start any container.
5. **kubelet** (a process on each node) — ✅ *watches the **api-server** (NOT etcd directly — only the
   api-server touches etcd)* for "any pod whose `nodeName` = me?". When yes → it reads the pod spec, tells
   **containerd** to **pull the image and start the container(s)**, and reports status back to the api-server.

> One-liner: **api-server writes to etcd → controller-manager makes ReplicaSet+Pods → scheduler stamps a
> node onto each pod → kubelet on that node starts the container via containerd.**

## 3. What runs as a POD vs a NODE PROCESS (not everything is a pod!)
| Component | kind | EKS | Pod or process? |
|---|---|---|---|
| apiserver / etcd / scheduler / controller-manager | static pods on control-plane node (visible) | AWS-managed, hidden | **pods** (static) |
| **kubelet** | process inside the node-container | process on the EC2 (from the EKS AMI) | **process, NOT a pod** |
| **containerd** (runtime) | process | process | **process, NOT a pod** |
| **kube-proxy** | DaemonSet (1 per node) | DaemonSet | **pod** |
| **CNI** | `kindnet` DaemonSet | `aws-node` (VPC CNI) DaemonSet | **pod** |
| CoreDNS | Deployment | Deployment | **pod** |
| my app | pod | pod | **pod** |

- `kubectl get pods -n control-plane` returns nothing → **`control-plane` is a node ROLE, not a namespace.**
  The control-plane pods live in **`kube-system`**.
- Those control-plane pods are **static pods** — the kubelet starts them from manifest files on disk
  (`/etc/kubernetes/manifests`), which is why their names end in the node name and they have no ReplicaSet.
- Per-node DaemonSets (`kube-proxy`, `kindnet`/`aws-node`) → that's why a 3-node cluster shows **3 of each**.

## 4. Reaching the cluster — the `apiServerAddress` concept, local vs cloud
`kubectl` is a **CLIENT on my laptop** (not part of the cluster). It only needs two things from
`~/.kube/config`: the **API-server address** + **credentials**. WHERE that address comes from differs.

**kind (local) — I set the address myself:**
```yaml
# kind-config.yaml
networking:
  apiServerAddress: "127.0.0.1"   # local Mac; an EC2 host would use its private IP
```
```bash
kind create cluster --name argocd-cluster --config kind-config.yaml
kubectl cluster-info    # kubectl → 127.0.0.1:<port> → published into the container → apiserver
```
> `127.0.0.1` = "this same machine, from the inside." Works locally because kubectl + cluster are on one Mac.
> From INSIDE a pod, `127.0.0.1` means the pod itself — that's why `argocd cluster add` with a 127.0.0.1
> kubeconfig fails ("connection refused"); the in-cluster address `https://kubernetes.default.svc` works there.

**EKS (cloud) — AWS creates the cluster and GIVES me the endpoint; I just wire it in:**
```bash
aws configure                                                   # log in with IAM creds
aws eks update-kubeconfig --region eu-west-1 --name my-cluster  # writes endpoint + IAM auth into ~/.kube/config
kubectl get nodes                                               # from my laptop, straight to EKS
```
- ✅ *Correction: I do NOT ssh into an EC2 to run kubectl.* kubectl runs on my laptop and talks to the EKS
  endpoint (a URL like `https://XXXX.eu-west-1.eks.amazonaws.com`) **over the internet**, authenticating with
  my **IAM identity** (mapped to K8s RBAC via the `aws-auth` ConfigMap / EKS access entries).
- SSH-to-a-bastion is only needed for a **private-only** EKS endpoint (advanced case).

## 5. Creating worker NODES — NOT with `kubectl apply`
Nodes are **infrastructure**, not Kubernetes objects. `kubectl` never makes EC2s.

**kind — nodes are just a list in the config:**
```yaml
nodes:
  - role: control-plane
  - role: worker
  - role: worker      # → kind spins up 3 containers
```

**EKS — a Managed Node Group (instance type + min/desired/max count) via eksctl / Terraform / console:**
```bash
# eksctl — AWS provisions the EC2s (inside an Auto Scaling Group) that JOIN the cluster
eksctl create nodegroup \
  --cluster my-cluster --name app-nodes \
  --node-type m6i.large \
  --nodes 2 --nodes-min 2 --nodes-max 5 \
  --region eu-west-1
```
```hcl
# Terraform equivalent (managed node group)
resource "aws_eks_node_group" "app" {
  cluster_name    = aws_eks_cluster.this.name
  node_group_name = "app-nodes"
  instance_types  = ["m6i.large"]
  scaling_config { min_size = 2  desired_size = 2  max_size = 5 }
  # ...subnet_ids, node_role_arn...
}
```
→ I set a **count**, not names. Scaling 2→3 just raises the count; AWS launches a new EC2, **auto-names it by
IP**, and it joins. Nothing to "override" in a YAML.

## 6. Autoscaling — TWO levels ("inner boss / outer boss")
- **HPA (Horizontal Pod Autoscaler) = inner boss** → when pods are busy, add **more pods** on the
  **existing** nodes. Works on kind AND EKS.
  ```bash
  kubectl autoscale deployment online-shop --cpu-percent=50 --min=2 --max=10
  ```
  ```yaml
  apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata: { name: online-shop }
  spec:
    scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: online-shop }
    minReplicas: 2
    maxReplicas: 10
    metrics:
      - type: Resource
        resource: { name: cpu, target: { type: Utilization, averageUtilization: 50 } }
  ```
  (Needs **metrics-server** installed to read pod CPU/mem.)
- **Cluster Autoscaler / Karpenter = outer boss** → when new pods can't fit and go **`Pending`** for lack of
  capacity, it provisions a **whole new EC2 node**. Cluster Autoscaler bumps the ASG desired count; Karpenter
  launches right-sized instances directly. EKS-only (kind can't grow real machines).
  ```
  pods Pending (no room) ──> Cluster Autoscaler ──> +1 EC2 node ──> pods schedule
  ```

## 7. Fargate — no nodes at all (the serverless option)
Instead of managing EC2 nodes, an **EKS Fargate profile** runs **each pod in its own AWS-managed micro-VM**.
No node group, no autoscaler, no patching — but pricier per-pod and no DaemonSets. Nodes show as `fargate-ip-…`.

## 8. Side-by-side
| | LOCAL (`kind`) | CLOUD (EKS) |
|---|---|---|
| Control plane | static pods on a container I can see | AWS-managed, hidden, $0.10/hr |
| Worker node | a Docker container | a real EC2 VM (or Fargate micro-VM) |
| Pod runs as | container inside the node-container | container directly on the VM |
| Reach with kubectl | address I set (`127.0.0.1`) | `aws eks update-kubeconfig` (endpoint + IAM) |
| Make nodes | list in `kind-config.yaml` | node-group count via eksctl/Terraform → EC2s |
| Scale pods | HPA | HPA (inner boss) |
| Scale nodes | fixed | Cluster Autoscaler / Karpenter (outer boss) |
| kubelet / containerd | processes in the container | processes on the EC2 |

## 9. The picture (text)
```
                 ┌───────────────── kubectl (my laptop) ─────────────────┐
                 │        needs: API-server address + credentials         │
                 └───────────────┬───────────────────────┬───────────────┘
                                 │                        │
        LOCAL — kind (my Mac)    ▼                        ▼   CLOUD — EKS (AWS)
   ┌──────────────────────────────────┐   ┌────────────────────────────────────────┐
   │ Docker VM (~3.8 GB)              │   │ EKS control plane  (AWS-managed, HIDDEN) │
   │  ┌────────────────────────────┐  │   │  apiserver · etcd · scheduler · c-mgr    │
   │  │ control-plane · CONTAINER  │  │   └────────────────────────────────────────┘
   │  │ apiserver etcd sched c-mgr │  │      worker  · EC2 VM   → kubelet + pods
   │  └────────────────────────────┘  │      worker2 · EC2 VM   → kubelet + pods
   │   worker  · CONTAINER  → pods    │      worker3 · EC2 (added by autoscaler)
   │   worker2 · CONTAINER  → pods    │
   └──────────────────────────────────┘   HPA = +pods (inner) · CA/Karpenter = +EC2 (outer)
        node = a Docker container                node = a real EC2 VM
```

**Interview one-liner:** *"The apiserver → controller-manager → scheduler → kubelet → containerd flow is
identical everywhere. `kind` fakes nodes as Docker containers on my laptop; EKS gives each node a real EC2 VM
and hides the control plane. Scaling has two levels — HPA adds pods, Cluster Autoscaler/Karpenter adds nodes."*

---

# 🎯 Mastery gap-map — what's still ahead (my living roadmap)

I tested my notes against a real Dublin senior-DevOps K8s bar. The DEPTH on everything I've touched is
strong (control-plane internals, networking internals, the HPA incident = senior-level). The gap to full
mastery isn't depth — it's **breadth**: security, delivery, and real cloud. These are the boxes I still
tick off. Ordered roughly by when I hit them; I'll check each `[ ]` → `[x]` as I go.

**NOW — finish Week 1 (troubleshooting muscle)**
- [x] **Pod-failure diagnosis (Break-it labs)** — ✅ **DONE Jul 11.** The **5 classic failures** and the universal loop.
  Failures: `ImagePullBackOff/ErrImagePull` (Jul 6), `CrashLoopBackOff` (app dies on boot),
  `Pending` (Jul 10), `OOMKilled` (Jul 9, 137), `CreateContainerConfigError` (missing ConfigMap/Secret
  key). Loop: **`get pods` → `describe` (Events + Last State + Exit Code) → `logs --previous` → `exec`.**
  *Why: THE Dublin live-troubleshooting round — they watch HOW I diagnose, not whether I memorised a fix.*

**Security phase (my #1 breadth gap for interviews)**
- [ ] **RBAC** — `ServiceAccount` → `Role`/`ClusterRole` → `RoleBinding`/`ClusterRoleBinding`; least
  privilege; how a pod authenticates to the API server. *Why: asked in nearly every interview.*
- [ ] **NetworkPolicy** — pod-to-pod firewall; default is allow-all → move to deny-by-default; needs an
  enforcing CNI (Calico/Cilium — kindnet won't enforce it). *Why: "how do you isolate namespaces?"*
- [ ] **Secrets management** — External Secrets Operator / Sealed Secrets / Vault + encryption-at-rest;
  the REAL answer to my Jul 8 "base64 ≠ encryption" note.
- [x] **PodDisruptionBudget** — ✅ **DONE Jul 11** (+ graceful shutdown: `preStop`/`terminationGracePeriodSeconds`, measure-first). `minAvailable` during drains/upgrades; pairs with my anti-affinity HA story.

**Delivery phase (Week 2)**
- [ ] **Ingress HANDS-ON** — install an NGINX ingress controller + real host/path routing + TLS
  (concept nailed Jul 10, not yet deployed).
- [ ] **Helm** — chart / values / templating / releases; one umbrella chart for the whole stack;
  install / upgrade / **rollback** atomically instead of 15 `kubectl apply`s.
- [ ] **CI** — GitHub Actions + Jenkins: commit → build → test → **scan** → push image to a registry (ECR).
- [ ] **GitOps / ArgoCD** — declarative CD; ArgoCD auto-syncs the cluster to the desired state in git.

**Platform / cloud phase**
- [ ] **Observability** — Prometheus (scrape `/actuator/prometheus`) + Grafana dashboards + Loki logs +
  alerting rules.
- [ ] **Terraform + real EKS** — provision the cluster as code; managed node groups; **IRSA** (pod-level
  IAM); managed add-ons; the ECR/EBS/ELB/RDS mapping made real.

**Optional — only if I chase the CKA cert**
- [ ] **Cluster-ops** — etcd backup/restore, `kubeadm` cluster upgrade, static pods, kubeconfig contexts,
  fixing a broken control plane.
