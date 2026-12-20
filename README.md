# Kubernetes Failure Diagnosis Lab - kind, EKS, Deployments, Services & kubectl

A hands-on lab on Kubernetes. On a local kind cluster I deployed a simple web workload as a Deployment and a Service, then broke it nine different ways and diagnosed each fault from kubectl output (`get`, `describe`, `logs` and events) before fixing it. I then ran my ABAC container from [abac-ecs-fargate](https://github.com/alexjwills/abac-ecs-fargate) in the cluster, first with credentials in a Secret and then on a single-node EKS cluster using IAM Roles for Service Accounts (IRSA), where I also broke the role's trust policy and diagnosed that. For each case I wrote a short support-style note: what the symptom looked like, what I checked and in what order, the root cause, the fix, and what I would tell the customer.

This project follows my Docker, ECR and ECS Fargate work in abac-ecs-fargate and my [Terraform IAM portfolio](https://github.com/alexjwills/terraform-portfolio). Kubernetes was the next step after Fargate. I mapped each Kubernetes concept back to its ECS equivalent as I went, so it builds on that work rather than starting again.

## Why I built this

Most Kubernetes tutorials end when the pod reaches `Running`. The part I wanted practice at starts when it doesn't: someone reports that their pods are failing, and the work is to find out why from what Kubernetes reports, in a sensible order, and explain it clearly.

So the deployment itself is deliberately small (nginx behind a Service), and most of the project is the failures. To understand why each failure looks the way it does, I first learned how the pieces fit together: the control plane components, how a Deployment keeps its pods alive, and how a Service finds them. The identity work at the end connects it back to my IAM portfolio: the same tag-matching ABAC policy, reached by three different routes.

## Cluster and architecture

kind builds the local cluster from a config file, using Docker containers as nodes. It is a two-node cluster, sized for a 4 GB Docker Desktop allocation on an Apple Silicon Mac.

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

For the identity work I built a single-node EKS cluster, used it for one workload, and deleted it the same day:

```
EKS cluster "k8s-lab-eks" (us-east-1, Kubernetes 1.34, one t4g.small arm64 node,
                           public subnets, no NAT gateway)

  Job abac-demo-irsa, running as ServiceAccount default/abac-demo
  (annotated with eks.amazonaws.com/role-arn)
        |
        |  EKS injects a signed token and AWS_ROLE_ARN into the pod
        v
  AWS STS: AssumeRoleWithWebIdentity
  trust policy: the cluster's OIDC provider, aud = sts.amazonaws.com,
                sub = system:serviceaccount:default:abac-demo
        |
        v
  IAM role ABAC-Engineering-Role-irsa (tag department=engineering)
  shared ABAC policy: GetObject only where the object tag matches the role's tag
        |
        v
  S3 bucket: engineering/ granted, finance/ denied
```

## What this shows

- How a Deployment, its ReplicaSet and its pods relate, and how a rolling update and `kubectl rollout undo` behave, including why a bad rollout did not cause an outage
- How a Service finds its pods through label selectors, and how to read its endpoints
- A repeatable order for diagnosing pod and Service problems, and how to tell an image failure from a crash failure from a scheduling failure
- The difference between resource requests (used for scheduling) and limits (enforced at runtime), shown by two separate failures
- Readiness probes against liveness probes, shown by two separate failures
- Why a ConfigMap change does not reach a running container when it is used as an environment variable
- Reading a running container from the inside with `kubectl exec` and `/proc`, on an image with no `ps`
- A ConfigMap for settings and a Secret for credentials, and why short-lived credentials in a Secret expire while the pod is still running
- ServiceAccounts and RBAC on kind, and IRSA on EKS: a pod obtaining a tag-matched IAM role with no stored credentials
- Three different AWS errors from three layers of the same system, and how to tell them apart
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
| Task role | ServiceAccount linked to an IAM role (IRSA on EKS) |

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
| Node group stuck in `CREATING`, no instance | Nothing to start | The auto scaling group's activity log |
| Pod ran, `AccessDenied` on `AssumeRoleWithWebIdentity` | Yes, the identity was refused | The role's trust policy |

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
| 10 | IRSA trust policy mismatch (EKS) | Job in `Error`, `AccessDenied` on `AssumeRoleWithWebIdentity`, with the ServiceAccount annotation and `AWS_ROLE_ARN` both correct | The trust policy's `sub` said `abac-demos`, and the pod runs as `abac-demo` | Corrected `sub` |
| 11 | Node group stuck in `CREATING` (EKS) | No node joined and no instance existed, with no health issue reported | The account only allows Free Tier eligible instance types, and `t4g.medium` is not one (shown in the auto scaling group's activity log) | Chose `t4g.small`, which is eligible |

The full case note for each one, including the checks in order and the wording I would use with the customer, is in [CASE-NOTES.md](CASE-NOTES.md).

Three things I noticed across them. First, Kubernetes does not check that a Service selector matches anything, so a typo (Failure 3) produces no error and healthy-looking pods. The IRSA trust policy has the same property: a one-character difference in `sub` (Failure 10) produces a refusal that does not say which condition failed. Second, `kubectl set image` and `kubectl patch` change the live object but not my manifest files, so I updated the files to match afterwards. Applying a stale file would have quietly reverted the fix. Third, a node group can sit in `CREATING` without reporting a problem, because the reason lives one layer down, in the auto scaling group.

## Looking inside a running container

I used `kubectl exec` on a `web` pod to see what the application sees. The image is Debian 12, and its nginx config has `listen 80;`. `/etc/resolv.conf` points at the cluster DNS with the search domain `default.svc.cluster.local`, which is why the short name `http://web` resolves. The image has no `ps`, so I read the main process from `/proc/1/cmdline` and the listening sockets from `/proc/net/tcp`, which showed port 80 only. That is the live confirmation behind Failure 7: nothing was ever listening on 8080. The pod's ServiceAccount credentials are mounted as a tmpfs under `/run/secrets/kubernetes.io/serviceaccount`, and the pod has no AWS identity unless one is given to it.

## Workload identity: three ways to get credentials into a pod

The container is the `abac-boto3-demo` image from abac-ecs-fargate. It lists the bucket, then tries to read one finance object, one engineering object and the finance object again. The AWS side is the same in every case: a role tagged `department=engineering` with the shared ABAC policy, which grants `GetObject` only where the object's tag matches the role's tag.

| | Where the pod's credentials come from | At expiry |
|---|---|---|
| ECS task role (abac-ecs-fargate) | ECS injects them | Refreshed automatically |
| kind (`stage3/`) | I fetched them with `aws sts assume-role` and put them in a Secret, created from the terminal so they never touched a file | The pod lost access after 15 minutes (`ExpiredToken`) |
| EKS with IRSA (`eks/`) | The pod exchanges its ServiceAccount token for role credentials | Refreshed automatically, and nothing is stored |

On kind, the Job read `engineering/` and was denied `finance/`, exactly as on Fargate. After the 15 minutes passed, the same Job, role and Secret failed with `ExpiredToken`. A Secret delivers credentials and does not manage them, which is the gap IRSA closes. On EKS, the Job's environment held `AWS_ROLE_ARN` and `AWS_WEB_IDENTITY_TOKEN_FILE`, both injected by EKS, and the run matched the Fargate and kind results with no credentials stored anywhere.

Three different errors came out of this, from three different layers:

- `AccessDenied` on `GetObject`: the identity was issued and S3 refused the request.
- `ExpiredToken`: the credentials were rejected before any permission check.
- `AccessDenied` on `AssumeRoleWithWebIdentity`: the identity was never issued.

`stage3/rbac.yaml` adds a short RBAC example: a ServiceAccount, a Role allowing `get` and `list` on pods, and a RoleBinding. `kubectl auth can-i` shows the default account refused, the new account allowed to list pods, and delete denied. RBAC governs what a pod can do to the Kubernetes API, and IAM governs what it can do to AWS.

## Running it

```
kind create cluster --name k8s-lab --config kind-config.yaml
kubectl apply -f manifests/
kubectl port-forward service/web 8080:80
```

Each file in `failures/` can be applied on its own. They hold the version after my fix, and the case notes describe the broken value in each. Failure 1 has no file, because I caused it with `kubectl set image` and reversed it with `kubectl rollout undo`.

For `stage3/`, load the image with `kind load docker-image abac-boto3-demo:latest --name k8s-lab`, apply the ConfigMap with your bucket name in place of `BUCKET_NAME` (`sed "s/BUCKET_NAME/$BUCKET/" stage3/configmap.yaml | kubectl apply -f -`), create the Secret from the terminal with `kubectl create secret generic aws-session --from-literal=...` using the output of `aws sts assume-role`, then apply the Job. No credential is stored in the repository.

For `eks/`, `eksctl create cluster -f eks/cluster.yaml` builds the cluster, and the ServiceAccount and Job hold `ACCOUNT_ID` as a placeholder, replaced with `sed` at apply time so no account ID is committed. The IAM role and its trust policy are created separately. The cluster costs about $0.10 an hour for the control plane, so I built it, ran the workload, broke it and fixed it, then deleted it with `eksctl delete cluster` and checked for leftovers (clusters, instances, NAT gateways, Elastic IPs, load balancers, volumes, VPCs, OIDC providers, stacks and ECR repositories) on the same day.

## Decisions I made intentionally

- **kind for the failure lab.** kind is free and can be recreated in about a minute, which suits breaking things repeatedly. A managed cluster adds layers of its own (IAM, networking, cost) that would have blurred what I was practising.
- **EKS only for the identity work.** IRSA cannot be shown on kind, so I built one single-node EKS cluster for it, with a budget alert in place first and teardown the same day.
- **One node in public subnets, no NAT gateway.** This keeps the lab cheap and leaves one less thing to leak. A production setup would use private subnets with a NAT gateway or VPC endpoints.
- **IRSA over EKS Pod Identity.** IRSA needs an OIDC provider and a trust policy naming the ServiceAccount, which made the mechanism visible. Pod Identity is the newer route and I have not built it.
- **Prepared failures.** The nine kind failures and the IRSA break are test cases I prepared. I diagnosed and fixed each one myself from the output. The node group case was a real restriction on the account, diagnosed from the auto scaling group's activity log.
- **Plain manifests.** No Helm and no Kustomize, so every field in each manifest is visible and something I chose.
- **A deliberately small workload.** nginx and a few small test containers, because the point was the diagnosis and not the application.

## Scope

The failure diagnosis ran on a local kind cluster. The EKS work was a single-node lab cluster, built and deleted the same day, used to run one workload with IRSA. I have not run production or multi-node managed clusters, and I am not claiming production experience.

## Tech stack

- kind v0.33.0 and kubectl v1.37.0, with Kubernetes v1.37.0 on the kind nodes (containerd runtime)
- Amazon EKS on Kubernetes 1.34, created with eksctl, using a `t4g.small` (arm64) managed node group
- AWS IAM (OIDC provider, role trust policy, ABAC policy), S3, ECR and CloudFormation (through eksctl)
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
  stage3/
    configmap.yaml       (bucket name and region for the ABAC demo)
    job.yaml             (runs abac-boto3-demo, credentials from a Secret)
    rbac.yaml            (ServiceAccount, Role and RoleBinding example)
  eks/
    cluster.yaml         (one arm64 node, public subnets, no NAT gateway)
    serviceaccount.yaml  (annotated with the IAM role, ACCOUNT_ID placeholder)
    job.yaml             (runs as the ServiceAccount, no Secret)
  README.md
  CASE-NOTES.md
  .gitignore
```

## Future work

- A DaemonSet with taints and tolerations, and a Helm chart rendered with `helm template`
- EKS Pod Identity as the newer equivalent of IRSA
- A `startupProbe` for the slow-starting case in Failure 9
- Running the container as a non-root user, and a `runAsNonRoot` failure to go with it

## Author

Alex Wills. Built while moving from IT support into cloud and security focused roles.
