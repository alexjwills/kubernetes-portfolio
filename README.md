# Kubernetes Failure Diagnosis Lab - kind, Deployments, Services & kubectl

A hands-on lab on a local Kubernetes cluster (kind). I deployed a simple web workload as a Deployment and a Service, then broke it nine different ways and diagnosed each fault from kubectl output (`get`, `describe`, `logs` and events) before fixing it. For each one I wrote a short support-style case note: what the symptom looked like, what I checked and in what order, the root cause, the fix, and what I would tell the customer.

This project follows my Docker, ECR and ECS Fargate work (Project 12) and my Terraform IAM portfolio. Project 12 listed Kubernetes as a future goal, and this is the start of it. I mapped each Kubernetes concept back to its ECS equivalent as I went, so it builds on that work rather than starting again.

## Why I built this

Most Kubernetes tutorials end when the pod reaches `Running`. The part I wanted practice at starts when it doesn't: someone reports that their pods are failing, and the work is to find out why from what Kubernetes reports, in a sensible order, and explain it clearly.

So the deployment itself is deliberately small (nginx behind a Service), and most of the project is the failures. To understand why each failure looks the way it does, I first learned how the pieces fit together: the control plane components, how a Deployment keeps its pods alive, and how a Service finds them.

## Cluster and architecture

kind builds the cluster from a config file, using Docker containers as nodes. It is a two-node cluster, sized for a 4 GB Docker Desktop allocation on an Apple Silicon Mac.

```
kind cluster "k8s-lab" (Docker Desktop, Apple Silicon, Kubernetes v1.37.0)

  k8s-lab-control-plane                 k8s-lab-worker
  - kube-apiserver, etcd                - kubelet
  - kube-scheduler                      - web pods (3 x nginx:1.27)
  - kube-controller-manager             - the test pod for each failure
  - taint: NoSchedule
        |                                     |
        +------------------+------------------+
                           |
           Service "web" (ClusterIP)
           selector app=web -> the three nginx pods
```

The control-plane node carries the standard `node-role.kubernetes.io/control-plane:NoSchedule` taint, so ordinary workloads land on the worker. The four control-plane components run as static pods: the kubelet starts them from the manifest files in `/etc/kubernetes/manifests` on that node, so the scheduler does not place them.

## What this shows

- How a Deployment, its ReplicaSet and its pods relate, and how a rolling update and `kubectl rollout undo` behave, including why a bad rollout did not cause an outage
- How a Service finds its pods through label selectors, and how to read its endpoints
- A repeatable order for diagnosing pod and Service problems, and how to tell an image failure from a crash failure from a scheduling failure
- The difference between resource requests (used for scheduling) and limits (enforced at runtime), shown by two separate failures
- Readiness probes against liveness probes, shown by two separate failures
- Why a ConfigMap change does not reach a running container when it is used as an environment variable
- Reading a running container from the inside with `kubectl exec` and `/proc`, on an image with no `ps`
- Kubernetes concepts mapped onto the ECS ones I already knew

## ECS to Kubernetes

| ECS | Kubernetes |
|---|---|
| Task definition | Pod template inside the Deployment (image and ports) |
| ECS service (desired count, rolling deploys, replacement) | Deployment with `replicas: 3`, managing a ReplicaSet |
| Task | Pod |
| Target group or load balancer in front of the tasks | Service |
| awsvpc, one IP per task | One IP per pod |
| Environment block | `env` in the container spec, or a ConfigMap |

## Diagnosis method

For a pod problem, in this order: `kubectl get pods` for the status, READY count and restarts; `kubectl describe pod` and the Events at the bottom; `kubectl logs` for what the application printed; and `kubectl get events --sort-by=.lastTimestamp` for a timeline. Events outlive a deleted pod, for about an hour, so they are worth checking early.

For a Service problem: `kubectl get services -o wide`, then `kubectl describe service` (the Selector and Endpoints lines), then `kubectl get pods --show-labels`, then compare the two.

The status and the place the cause was found are closely linked:

| What I saw | Did the container start? | Where the cause was |
|---|---|---|
| `ErrImagePull`, then `ImagePullBackOff` | No | Events, in the pull error |
| `Pending`, no node | No, never scheduled | Events, in `FailedScheduling` |
| `CrashLoopBackOff`, exit code 1 | Yes | The logs |
| Restarting, `OOMKilled`, exit code 137 | Yes, killed by the kernel | `describe`, in the State and Reason |
| `1/1 Running` with restarts climbing | Yes, killed by the liveness probe | Events |
| `0/1 Running`, no restarts | Yes, not Ready | Events for the readiness probe, and the endpoints |
| `1/1 Running`, but the Service does not work | Yes | The Service: selector, endpoints, `targetPort` |

## Failures I diagnosed

| # | Failure | What I saw | Cause | Fix |
|---|---|---|---|---|
| 1 | Bad image tag | Rollout stalled at 1 of 3 new replicas. New pod in `ErrImagePull` then `ImagePullBackOff`. The three old pods kept serving | Tag `nginx:1.27.99` does not exist (`not found` in the events) | `kubectl rollout undo` |
| 2 | Missing environment variable | `CrashLoopBackOff`, exit code 1, 4 restarts in under two minutes | The start command exits when `APP_MODE` is unset (shown in the logs) | Added `APP_MODE` under `env` |
| 3 | Service selector mismatch | Pods `1/1 Ready`, but the Service had no endpoints | Selector `app=wbe` matched no pod labelled `app=web` | Corrected the selector |
| 4 | OOMKilled | Repeated restarts, exit code 137 | Container allocated about 200 MiB against a 50Mi limit | Raised the limit to 250Mi |
| 5 | Failing readiness probe | `0/1 Running`, no restarts, pods listed under `notReadyAddresses` | Probe requested `/ready`, which nginx answers with 404 | Set the probe path to `/` |
| 6 | Pending pod | `Pending` with no node, and a `FailedScheduling` event | A 64Gi request against about 3.8 GiB allocatable on the worker | Set the request to 64Mi |
| 7 | Wrong targetPort | Pods Ready and endpoints listed, but connections refused | Service sent traffic to 8080, and nginx listens on 80 | Set `targetPort` to 80 |
| 8 | ConfigMap change not picked up | ConfigMap said `production`, running container still had `staging` | Environment variables are read once, when the container starts | `kubectl rollout restart` |
| 9 | Liveness probe too strict | `1/1 Running` with restarts climbing, exit code 137 | Probe began checking after 2 seconds, and the app needs about 20 | Raised `initialDelaySeconds` to 30 |

The full case note for each one, including the checks in order and the wording I would use with the customer, is in [CASE-NOTES.md](CASE-NOTES.md).

Two things I noticed across them. First, Kubernetes does not check that a Service selector matches anything, so a typo (Failure 3) produces no error and healthy-looking pods. Second, `kubectl set image` and `kubectl patch` change the live object but not my manifest files, so I updated the files to match afterwards. Applying a stale file would have quietly reverted the fix.

## Looking inside a running container

I used `kubectl exec` on a `web` pod to see what the application sees. The image is Debian 12, and its nginx config has `listen 80;`. `/etc/resolv.conf` points at the cluster DNS with the search domain `default.svc.cluster.local`, which is why the short name `http://web` resolves. The image has no `ps`, so I read the main process from `/proc/1/cmdline` and the listening sockets from `/proc/net/tcp`, which showed port 80 only. That is the live confirmation behind Failure 7: nothing was ever listening on 8080. The pod's ServiceAccount credentials are mounted as a tmpfs under `/run/secrets/kubernetes.io/serviceaccount`, and the pod has no AWS identity at all.

## Running it

```
kind create cluster --name k8s-lab --config kind-config.yaml
kubectl apply -f manifests/
kubectl port-forward service/web 8080:80
```

Each file in `failures/` can be applied on its own. They hold the version after my fix, and the case notes describe the broken value in each. Failure 1 has no file, because I caused it with `kubectl set image` and reversed it with `kubectl rollout undo`.

## Decisions I made intentionally

- **kind over a managed cluster.** kind is free and can be recreated in about a minute, which suits breaking things repeatedly. A managed cluster such as EKS adds layers of its own (IAM, networking, cost) that would have blurred what I was practising.
- **Prepared failures.** The broken manifests are test cases I prepared. I diagnosed and fixed each one myself from the kubectl output.
- **Plain manifests.** No Helm and no Kustomize, so every field in each manifest is visible and something I chose.
- **A deliberately small workload.** nginx and a few small test containers, because the point was the diagnosis and not the application.

## Scope

Everything here ran on a local kind cluster. I have not run this on a managed cluster such as EKS, and I am not claiming production experience.

## Tech stack

- kind v0.33.0 and kubectl v1.37.0, with Kubernetes v1.37.0 on the nodes (containerd runtime)
- Docker Desktop on macOS, Apple Silicon (arm64)
- Plain YAML manifests
- Images: `nginx:1.27`, `busybox:1.36`, `python:3.13-slim`

## Repository structure

```
kubernetes-portfolio/
  kind-config.yaml       (two-node cluster: one control plane, one worker)
  manifests/
    deployment.yaml      (web Deployment, 3 replicas, nginx:1.27)
    service.yaml         (ClusterIP Service selecting app=web)
  failures/
    02-missing-env-var.yaml
    03-service-selector-mismatch.yaml
    04-oomkilled.yaml
    05-readiness-probe.yaml
    06-pending-oversized-request.yaml
    07-wrong-targetport.yaml
    08-configmap-not-reloaded.yaml
    09-liveness-probe.yaml
  README.md
  CASE-NOTES.md
  .gitignore
```

## Future work

- Run the `abac-boto3-demo` image from Project 12 in the cluster, with its configuration in a ConfigMap and short-lived credentials in a Secret, to show the problem that IRSA solves
- The EKS equivalent of the ECS task role, through IRSA or EKS Pod Identity, once a cost and a teardown are agreed
- A DaemonSet with taints and tolerations, and a Helm chart rendered with `helm template`
- A `startupProbe` for the slow-starting case in Failure 9

## Author

Alex Wills. Built while moving from IT support into cloud and security focused roles.
