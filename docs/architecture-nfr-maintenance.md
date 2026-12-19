# Architecture, NFRs and maintenance

## Kubernetes

Everything runs in the `data-sync` namespace.

- The Deployment runs the FastAPI image on port 8080. In production its pods are spread across availability zones.
- Configuration comes from the `data-sync` ConfigMap. `REDIS_PASSWORD` comes from the `data-sync-redis` Secret.
- A ClusterIP Service exposes `data-sync.data-sync.svc.cluster.local:8080` inside the cluster only. It sends traffic only to pods whose readiness probe passes.
- The HPA scales the Deployment on CPU. The PDB keeps at least one pod running during node drains.
- The ServiceMonitor makes kube-prometheus-stack scrape `/metrics` every 30 seconds. Pods log to stdout, where Loki collects the logs.
- Redis is ElastiCache in staging and production, and an in-cluster `redis-master` for local use.

Deployment path per environment:

- **Local:** `helm upgrade --install` with `values.yaml`.
- **Staging:** `helm upgrade --install` with `values.staging.yaml`. This keeps iterations quick and allows `helm rollback`.
- **Production:** `helm template` with `values.production.yaml` writes `standard/data-sync/production/base`. The overlay adds zone spreading and `SECRET_CHECKSUM`, then `kubectl apply -k` applies it. The rendered manifests are reviewed in the pull request before they reach production.

## VMs

The playbook targets the `service` group, and the `be-data-sync` role skips any host whose `be_role` is not `service`.

- **`install`:** installs python39, python39-pip and git, and creates the `data-sync` system user.
- **`deploy`:**
  - clones or updates the repo in `/srv/data-sync`
  - installs `requirements.txt` into `/srv/data-sync/venv`
  - renders `/etc/systemd/system/data-sync.service`
  - enables and starts the service

systemd runs uvicorn from the virtualenv as `data-sync`. It restarts the process on failure and starts it on boot. `APP_ENV`, `REDIS_HOST` and `LOG_LEVEL` come from `group_vars/service.yml`, which overrides the role defaults.

## Non-functional requirements

**Availability**
- Readiness keeps broken pods out of the Service, and liveness restarts hung ones.
- Rolling updates use `maxUnavailable: 0`, so capacity doesn't drop during a deploy.
- The PDB protects against node drains and cluster upgrades.
- Production pods are spread evenly across zones, so losing one zone leaves the rest serving.
- Guaranteed QoS makes production pods the last to be evicted.
- On VMs, systemd restarts the process on failure.

**Scalability**
- Production scales from 3 to 20 pods at 70% CPU.
- The upper limit is set by node capacity per zone and by Redis connections. At 20 pods with `MAX_CONNECTIONS=100`, the service can open up to 2,000 connections, which the ElastiCache node type must allow.

**Security**
- The Redis password stays out of git, values files and Helm history in staging and production.
- The Service is internal only.
- Pods run as non-root with a read-only root filesystem, no privilege escalation, no Linux capabilities, a seccomp profile and no service account token.
- On VMs the service runs as a non-login user, its code is read-only to it, and the unit sets `NoNewPrivileges`, `PrivateTmp`, `ProtectSystem=full` and `ProtectHome`.

**Observability**
- Metrics are scraped every 30 seconds, and logs go to Loki.
- HPA, PDB and Deployment state are available from kube-state-metrics for alerting.

## Operations

| Task | Staging | Production |
|---|---|---|
| New image | `helm upgrade` with `--set image.tag=` | set `image.tag` in `values.production.yaml`, re-render base, commit, apply |
| Config change | edit `values.staging.yaml`, `helm upgrade` | edit `values.production.yaml`, re-render base, commit, apply |
| Password rotation | update Secret, `kubectl rollout restart deployment/data-sync` | update Secret, set new `SECRET_CHECKSUM`, commit, apply |
| Rollback | `helm rollback` | `git revert` and apply, or `kubectl rollout undo` |
| VM release | `--tags deploy` | `--tags deploy` |

Config changes roll the pods automatically, because the chart puts a checksum of the ConfigMap on the pod template.

## Maintaining the repository

- Never edit `standard/data-sync/production/base/data-sync.yaml` by hand. Change the chart or `values.production.yaml`, re-render, and commit both in the same pull request. CI should re-render and fail if `git diff` is not empty.
- Bump `version` in `Chart.yaml` for any template change, and `appVersion` when the default image changes.
- Put a value in `values.staging.yaml` or `values.production.yaml` only if it differs from `values.yaml`.
- Prefix role variables with `data_sync_`. Environment-specific values go in `group_vars`, not role defaults.
- Keep ansible-core at 2.16 while the VMs run EL8.
- Before a pull request, run the commands in the README's "Validate" section.
- A new environment needs a new `values.<env>.yaml`. If it needs zone spreading or the secret checksum, it also needs a copy of the production overlay pointing at that file.
