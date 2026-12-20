# Case notes

Support-style notes for eleven cases in this project: nine failures diagnosed on a local kind cluster, and two on EKS. Each note gives the symptom, the checks in the order I ran them, the cause, the fix, and how I would explain it to the customer. The method and a table for telling the failures apart are in the [README](README.md).

The manifests in `failures/` hold the version after my fix.

## Failure 1: bad image tag

**Symptom.** After an image update on the `web` Deployment, the rollout stopped at 1 of 3 new replicas. One new pod sat in `ErrImagePull` and then `ImagePullBackOff`, and the three original pods stayed Running, so the site kept responding.

**Checks.** `kubectl get pods` showed the new pod at 0/1 with the old pods healthy, and `kubectl rollout status` reported the rollout stalled. `kubectl get replicasets` showed two: the original at 3 of 3 and a new one with nothing ready. The pod was removed by the rollback before I could describe it, so I read the events instead. They showed `Failed to pull image "nginx:1.27.99"` ending in `not found`.

**Cause.** The image tag `nginx:1.27.99` does not exist in the registry. The new pod could never pull it, so it never became Ready. The rolling update allows one surge pod and no unavailable pods by default, so no old pod was removed while the replacement was not Ready. That is why there was no outage.

**Fix.** `kubectl rollout undo deployment/web` restored the previous template with `nginx:1.27`. The original ReplicaSet was back at 3 of 3, and the failed one stayed at 0 as revision history.

**What I'd tell the customer.** The update referenced an image tag that doesn't exist, so the new pod couldn't start. Kubernetes kept your existing pods running, so there was no downtime, and I've rolled back. Before redeploying, check the tag exists in your registry and correct it in your manifest.

## Failure 2: missing environment variable

**Symptom.** A new Deployment's pod never became Ready. Its restart count climbed to 4 in under two minutes, with a `BackOff` warning in the events. Kubernetes reports this pattern as `CrashLoopBackOff`.

**Checks.** `kubectl describe pod` showed the container Terminated with exit code 1, started and finished in the same second. The events showed the image pulling and the container being created and started repeatedly, with no pull errors, so the image was ruled out. `kubectl logs` gave the cause directly: `ERROR: APP_MODE is not set`.

**Cause.** The container's start command exits with code 1 when `APP_MODE` is unset, and the pod spec had no `env` entry for it. Kubernetes restarts failed containers, with a growing delay between attempts, which is the loop.

**Fix.** I added `APP_MODE=production` under `env` in the container spec and applied the manifest. The changed pod template created a new ReplicaSet, and the new pod came up `1/1 Running` and logged `starting in production mode`.

**What I'd tell the customer.** Your container starts but exits straight away because the application needs `APP_MODE`, and it isn't set in the deployment. I've added it and the pod is running. It's worth checking the other environments for the same variable, and if several services share settings, a ConfigMap keeps them in one place.

This is the same class of fault as the missing environment variable I hit on ECS Fargate in abac-ecs-fargate.

## Failure 3: Service selector mismatch

**Symptom.** A Service, `web-broken`, sat in front of the `web` pods but could not serve traffic. Every pod was Running and Ready.

**Checks.** `kubectl describe service web-broken` showed `Selector: app=wbe` and an empty `Endpoints:` line. `kubectl get pods --show-labels` showed the pods carrying `app=web`, and `kubectl get pods -l app=wbe` returned no resources. The working Service `web` listed all three pod IPs for comparison.

**Cause.** The selector contained a typo (`wbe` for `web`), so it matched no pods and the Service had no endpoints. Kubernetes doesn't check a selector against existing pods, so nothing warned of the fault and the pods themselves looked healthy.

**Fix.** I corrected the selector to `app: web` in the manifest and applied it. A request to `http://web-broken` from a temporary pod inside the cluster then returned the nginx welcome page, and `kubectl get endpoints` listed the same three pod IPs for `web-broken` as for `web`.

**What I'd tell the customer.** Your Service's selector doesn't match the labels on your pods, so it has nowhere to send traffic. The pods are healthy, and I've corrected the selector. After creating any Service, `kubectl get endpoints` should list pod IPs, and an empty list means the selector is wrong.

## Failure 4: OOMKilled

**Symptom.** A new Deployment's pod restarted repeatedly, reaching 4 restarts in about 90 seconds, and never became Ready. The events showed a `BackOff` warning.

**Checks.** `kubectl describe pod` showed the container Terminated with reason `OOMKilled` and exit code 137, starting and finishing within the same second. The memory limit was 50Mi. The events showed the image pulling successfully and the container being created and started repeatedly, so the image was ruled out. The reason field named the cause directly, because the container was killed from outside and did not exit on its own.

**Cause.** The application allocates about 200 MiB and the container's memory limit was 50Mi. When a container exceeds its memory limit, the kernel kills it (exit code 137, which is 128 plus signal 9), and Kubernetes restarts it with a growing delay. Because the kernel killed the process, the application never had the chance to log an error.

**Fix.** I raised the memory limit to 250Mi in the manifest and applied it. The new pod came up `1/1 Running` with no restarts and no warnings in its events.

**What I'd tell the customer.** Your container is being killed for exceeding its 50Mi memory limit, and it needs more than that. I've raised the limit to 250Mi and it's now stable. Before settling on a limit for production, measure the application's real memory use and leave headroom. If usage keeps growing over time, raising the limit only delays the problem, and it suggests a leak.

## Failure 5: failing readiness probe

**Symptom.** Both pods of a new Deployment showed `Running` but `0/1` Ready, with no restarts, and the Service in front of them had no ready endpoints.

**Checks.** `kubectl describe pod` showed the container started and `Ready: False`. The events repeated `Readiness probe failed: HTTP probe failed with statuscode: 404`, and the probe configuration requested `/ready`. `kubectl get endpoints probey -o yaml` listed both pod IPs under `notReadyAddresses` and none under `addresses`.

**Cause.** The readiness probe requested a path, `/ready`, that nginx does not serve, so every check returned 404. Kubernetes therefore never marked the pods Ready and kept them out of the Service's endpoints. The container itself was healthy and was not restarted, which is how a readiness failure differs from a liveness failure.

**Fix.** I changed the probe path to `/` in the manifest and applied it. The rolling update created new pods that passed the probe, and both showed `1/1`.

**What I'd tell the customer.** Your pods are running but failing their own readiness check, because the check requests a path the application doesn't serve. Kubernetes holds them back from receiving traffic until the check passes. Either point the probe at a path the application does serve, or add that endpoint to the application.

## Failure 6: oversized memory request

**Symptom.** A new Deployment's pod stayed in `Pending` with no node and no IP assigned, and it never restarted.

**Checks.** `kubectl get pods -o wide` showed `NODE: <none>`. `kubectl describe pod` showed `PodScheduled: False` and a `FailedScheduling` event: `0/2 nodes are available: 1 Insufficient memory, 1 node(s) had untolerated taint(s)`. The pod requested 64Gi of memory. The worker's allocatable memory was 4010356Ki, about 3.8 GiB, and the control-plane node was excluded by its `NoSchedule` taint. No container was ever created, so there were no logs to read.

**Cause.** The memory request exceeded what any node could provide. The scheduler places pods using their requests, so it could not place this one. Nothing had started, which separates this from `OOMKilled`, where a running container is killed for exceeding its limit.

**Fix.** I lowered the request to 64Mi in the manifest and applied it. The new pod was scheduled to the worker and reached `1/1 Running`.

**What I'd tell the customer.** Your pod asks for 64Gi of memory and no node has that much free, so it can't be scheduled. If that figure is a units mix-up, such as Gi where Mi was meant, correct it. Otherwise, add a larger node or reduce the request.

## Failure 7: wrong targetPort

**Symptom.** Requests to a Service, `web-wrongport`, were refused even though the Service existed, its selector was correct and all three backing pods were Running and Ready.

**Checks.** `kubectl describe service` showed `Selector: app=web` and `TargetPort: 8080/TCP`, and the Endpoints line listed all three pod IPs with port 8080. The pods' container section showed port 80/TCP. A request from a temporary pod inside the cluster returned `Connection refused`. The name resolved to the Service's IP, so DNS was working. Inside a `web` pod, the nginx config has `listen 80;`, and `/proc/net/tcp` showed a single listening socket, on port 80.

**Cause.** The Service forwarded traffic to `targetPort` 8080, but nginx listens on 80. Because the selector matched, endpoints existed and every `get` and `describe` looked healthy. The port after each endpoint IP was the only sign.

**Fix.** I set `targetPort` to 80 in the manifest and applied it, and the endpoints changed to port 80. A test straight after the change still failed, and repeated a few seconds later it succeeded (exit code 0), which is consistent with a short delay while the change propagated.

**What I'd tell the customer.** Your Service is sending traffic to port 8080, but your application listens on 80. I've corrected `targetPort`. When pods are healthy but connections are refused, compare the port in the Service's endpoints with the port the application listens on. After changing a Service, allow a few seconds before retesting.

## Failure 8: ConfigMap change not picked up

**Symptom.** After the `APP_MODE` value in a ConfigMap was changed from `staging` to `production`, the application still behaved as if it were in staging. The pod stayed `1/1 Running` with no restarts.

**Checks.** `kubectl get configmap app-config -o yaml` showed `APP_MODE: production`. `kubectl exec deploy/configy -- printenv APP_MODE` still returned `staging`. The stored object and the running process disagreed.

**Cause.** The container receives `APP_MODE` as an environment variable through `envFrom`, and environment variables are read once, when the container starts. Editing the ConfigMap changes the object but not the environment of a process that is already running.

**Fix.** I ran `kubectl rollout restart deployment/configy`, which replaced the pod, and `printenv` in the new pod returned `production`. I also updated the manifest file to `production`, because `patch` had changed only the live object, and applying the old file would have reverted it.

**What I'd tell the customer.** ConfigMap values used as environment variables are only read when a container starts, so your running pods still hold the old value. Restart the deployment to pick up the change, and update the manifest in source control so it matches the cluster.

## Failure 9: liveness probe killing a healthy container

**Symptom.** A pod running a healthy but slow-starting application restarted repeatedly, with 2 restarts in about 70 seconds, while `get pods` showed `1/1 Running`. The logs held only `booting`, with no errors.

**Checks.** `kubectl describe pod` showed the events `Liveness probe failed: cat: can't open '/tmp/ready'` followed by `Container livey failed liveness probe, will be restarted`. The container's last state was Terminated with exit code 137, so it was killed from outside. The probe was configured with an initial delay of 2 seconds, a 2-second period and a failure threshold of 2, and the application needs about 20 seconds before it creates the file the probe reads.

**Cause.** The liveness probe began checking before the application had finished starting, gave up after two failures, and the kubelet killed the container. Each restart reset the boot clock, so the loop repeated. The application never crashed, and the probe kept killing it.

**Fix.** I raised `initialDelaySeconds` to 30 in the manifest and applied it. The new pod ran for over two minutes with no restarts, and its logs showed `booting` then `ready`.

**What I'd tell the customer.** Your liveness probe starts checking before the application is ready, so Kubernetes keeps killing a container that is healthy. I've delayed the first check. For a slow-starting service, a `startupProbe` is the sturdier design, because it holds the liveness check back until startup completes and needs no guessed delay. I haven't built that one.

## Failure 10: IRSA trust policy mismatch (EKS)

**Symptom.** A Job on EKS ended in `Error`. The log finished with `AccessDenied` on `AssumeRoleWithWebIdentity`: `Not authorized to perform sts:AssumeRoleWithWebIdentity`.

**Checks.** The failing call was the exchange of the pod's token for AWS credentials, so S3 was not involved. On the Kubernetes side, the ServiceAccount carried the `eks.amazonaws.com/role-arn` annotation, the pod had `AWS_ROLE_ARN` set, and `describe pod` showed it running as ServiceAccount `abac-demo`. That ruled out the annotation and the token injection. I then read the role's trust policy with `aws iam get-role`. Its `sub` condition was `system:serviceaccount:default:abac-demos`, and the pod's ServiceAccount is `abac-demo`.

**Cause.** The trust policy's `sub` condition had an extra `s`. `StringEquals` needs an exact match, so AWS's token service found no matching ServiceAccount and refused to issue credentials. The error message does not say which condition failed.

**Fix.** I corrected `sub` to `system:serviceaccount:default:abac-demo`, updated the trust policy and re-ran the Job. It completed, with the finance denial and `Access granted` for `engineering/`.

**What I'd tell the customer.** Your pod is set up correctly, but the IAM role's trust policy names a different ServiceAccount from the one the pod runs as, so AWS will not hand out credentials. The `sub` value must be `system:serviceaccount:<namespace>:<name>` and match exactly. Compare it with the pod's ServiceAccount, and correct the trust policy.

## Failure 11: managed node group stuck in CREATING (EKS)

**Symptom.** After 20 minutes, `eksctl` was still waiting on a managed node group. `aws eks describe-nodegroup` showed `CREATING` with no health issues, and the node never joined the cluster.

**Checks.** `aws ec2 describe-instances`, filtered by the cluster tag, returned no instance, so nothing was failing to start. The node group's auto scaling group existed, so I read its log with `aws autoscaling describe-scaling-activities`. Each attempt had failed with `Could not launch On-Demand Instances. InvalidParameterCombination - The specified instance type is not eligible for Free Tier`. EKS only reports a failure once the auto scaling group gives up, which is why the node group's own status showed no issue.

**Cause.** The account only allows Free Tier eligible instance types, and `t4g.medium` is not one of them.

**Fix.** `aws ec2 describe-instance-types --filters Name=free-tier-eligible,Values=true` listed the permitted types. I chose `t4g.small`, which is arm64 like the container image and has 2 GiB of memory. I added it as a new node group on the existing control plane, and the node was Ready in about two and a half minutes.

**What I'd tell the customer.** Your node group cannot launch instances because your account only permits certain instance types, and the one in your configuration is not on that list. Choose an eligible type, or change your account plan if you need a larger one. For any node group stuck in `CREATING`, the auto scaling group's activity log gives the real reason.
