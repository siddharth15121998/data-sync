# Options considered and trade-offs

## Cloud

The assignment allows AWS instead of GCP, so I used AWS (EKS, ECR, ElastiCache). Nothing in the chart is cloud-specific apart from the image registry. Zone spreading uses the standard `topology.kubernetes.io/zone` label, so the overlay works on GKE unchanged.

## Redis

For local use I considered bundling the Bitnami Redis sub-chart. I left it out and kept the chart pointing at a Redis that is deployed separately:

- The default `REDIS_HOST` from the assignment, `redis-master.data-sync.svc.cluster.local`, is the name a separate release called `redis` gets. A sub-chart would be `data-sync-redis-master`.
- Redis is stateful and data-sync is not. Keeping them in separate releases means an app rollback or uninstall never touches the cache.
- Bitnami moved its free versioned images out of `docker.io/bitnami` in 2025, so the sub-chart no longer works without image overrides.

Staging and production use a managed Redis (ElastiCache). The hosts are placeholders.

## Redis password

The chart can either create the Secret from a value (`secret.create: true`) or read an existing one (`secret.existingSecret`). Defaults use the first, for local clusters. Staging and production use the second, with a Secret named `data-sync-redis` synced from AWS Secrets Manager.

A password passed to Helm with `--set` is stored in Helm's release history. With an existing Secret it never goes through Helm, git or CI. If `secret.create` is false and no name is set, rendering fails with a clear error instead of pods failing later.

## Kustomize base

Three ways to use the Helm output as the base:

1. Commit the `helm template` output and let the overlay patch it.
2. Use Kustomize's `helmCharts` field, which runs Helm during the build.
3. Use `helm upgrade --post-renderer` to pass Helm's output through Kustomize.

I chose option 1. Pull requests show the exact production manifests, not just a values change, and `kubectl apply -k` works anywhere. Option 2 needs a Helm binary and `--enable-helm` wherever the overlay is built, and `kubectl apply -k` cannot pass that flag.

The cost is that production is not a Helm release, so there is no `helm rollback`. Rollback is a git revert plus apply, or `kubectl rollout undo`. `kubectl apply` also does not delete objects that are removed from the manifests. If the chart changes and nobody re-renders the base, they drift; a CI step that re-renders and fails on `git diff` covers that. Option 3 keeps Helm history and is the one I'd use if that mattered more than reviewing rendered manifests.

## SECRET_CHECKSUM

Pods read environment variables only at start, so updating a Secret does not reach running pods. Changing an annotation on the pod template forces a rolling restart.

Helm can't produce this value in production, because there the Secret is not rendered by the chart. Helm's `lookup` also returns nothing under `helm template`. The value is therefore the sha256 of the live Secret's data, computed at deploy time and set in `kustomization.yaml` (command in the chart README). A controller such as Stakater Reloader would automate this, but a cluster-wide component is too much for one service.

The hash is committed, which is fine for a long random password but would not be for a weak one.

## Zone spreading

`whenUnsatisfiable: DoNotSchedule` with `maxSkew: 1` makes the spread a hard rule. A soft rule (`ScheduleAnyway`) can still put every pod in one zone, which defeats the purpose.

The risk with a hard rule is a zone outage: the dead zone still counts with zero pods and can block new pods elsewhere. `nodeTaintsPolicy: Honor` leaves out nodes carrying the `unreachable` taint, so replacement pods schedule in the healthy zones.

## Scaling and resources

The HPA scales on CPU at 70% of the request; production runs 3-20 pods. With the HPA enabled the Deployment has no `replicas` field, otherwise every deploy would reset what the HPA set. CPU is a weak signal if the service mostly waits on Redis; request rate or latency would be better once real traffic is known.

Production requests equal limits (1 CPU, 1Gi), which gives Guaranteed QoS. That is how I read "strict resource limits". The cost is no CPU bursting. The sizes are starting points for 4 uvicorn workers per pod and should be tuned after load testing.

## PodDisruptionBudget

`minAvailable: 1` as asked. The chart skips the PDB when only one replica runs (the default values), because a PDB needing one available pod on a single-pod Deployment blocks every node drain. Staging and production always have it.

## Probes

Both probes use `/health`, the only health endpoint the app has. Readiness takes a pod out of the Service; liveness restarts it after three failures. Ideally readiness would also check Redis and liveness wouldn't, so a Redis outage doesn't restart every pod. That needs a change in the app.

## ServiceMonitor

Off in `values.yaml`, on in staging and production. Without the Prometheus Operator CRDs the whole install fails, so it can't be on by default. The `release: kube-prometheus-stack` label is a value, so a differently named stack only needs a values change.

## Pod security

The pods run as non-root with no privilege escalation, all capabilities dropped, a read-only root filesystem (with `/tmp` as an emptyDir), the RuntimeDefault seccomp profile, and no service account token. This assumes the image runs as a non-root user; if it doesn't, the security context in `values.yaml` needs changing.

## Ansible

- Packages are installed with the `yum` module, as the assignment asks. On EL8 it runs dnf underneath.
- ansible-core is pinned to 2.16. EL8's yum/dnf Python bindings exist only for its system Python 3.6, and later ansible-core versions don't support Python 3.6 on managed hosts. 2.16 is out of upstream support, so these hosts should move to Rocky 9.
- git is installed alongside Python and pip because the clone step needs it.
- The app runs as an unprivileged `data-sync` system user. Code and virtualenv are owned by root, so the service can't change its own code.
- The `be_role == 'service'` check sits on the task imports inside the role. It still applies with `--tags deploy`, and when the role is used from another playbook.
- `install` (packages, user) and `deploy` (code, dependencies, unit, service) are separate tags, so a routine release runs only `deploy`.
- Code, dependency and unit changes notify a single handler. The service restarts once at the end of the play, and only if something changed.
- ansible-lint passes on the `production` profile with one rule skipped: `role-name`, which forbids the hyphen the `be-{service}` convention needs.
- The repo version is `main`. Deploying a tag or commit instead would make VM releases repeatable; it's one variable.

## Not covered

- The Redis password is not passed to VMs. The assignment lists three variables for the unit. Adding it would be an Ansible Vault variable rendered into an `EnvironmentFile` with mode 0600.
- There is no image build, CI pipeline, NetworkPolicy or Ingress. None was asked for, and the Service is internal.
