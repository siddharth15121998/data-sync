# data-sync Helm chart

Deployment, ClusterIP Service, ConfigMap, Secret, HPA, PodDisruptionBudget and ServiceMonitor for the data-sync FastAPI service.

## Values files

| File | Used for | Key settings |
|---|---|---|
| `values.yaml` | defaults | 1 replica, `LOG_LEVEL=DEBUG`, in-cluster Redis, chart-managed Secret, ServiceMonitor off |
| `values.staging.yaml` | staging | 2 replicas, `LOG_LEVEL=INFO`, staging Redis, existing Secret |
| `values.production.yaml` | production | HPA 3-20 on CPU, requests = limits, production Redis, existing Secret |

The Redis hosts in the staging and production files are placeholders.

## Validate

```bash
helm lint helm/charts/data-sync -f helm/charts/data-sync/values.staging.yaml
helm lint helm/charts/data-sync -f helm/charts/data-sync/values.production.yaml
helm template data-sync helm/charts/data-sync -n data-sync -f helm/charts/data-sync/values.staging.yaml
helm template data-sync helm/charts/data-sync -n data-sync -f helm/charts/data-sync/values.production.yaml
```

## Prerequisites

```bash
kubectl create namespace data-sync
```

In staging and production the chart reads `REDIS_PASSWORD` from an existing Secret named `data-sync-redis`. It is normally synced from AWS Secrets Manager. To create it by hand:

```bash
read -rs REDIS_PASSWORD
kubectl -n data-sync create secret generic data-sync-redis \
  --from-literal=REDIS_PASSWORD="$REDIS_PASSWORD"
unset REDIS_PASSWORD
```

The ServiceMonitor needs the Prometheus Operator CRDs from kube-prometheus-stack.

## Staging

Install and upgrade:

```bash
helm upgrade --install data-sync helm/charts/data-sync \
  --namespace data-sync \
  -f helm/charts/data-sync/values.staging.yaml \
  --set image.tag=<tag> \
  --wait --timeout 5m
```

Rollback:

```bash
helm history data-sync -n data-sync
helm rollback data-sync <revision> -n data-sync --wait
```

## Production

Production is applied through the Kustomize overlay in `standard/data-sync/production`. It adds zone spreading and the `SECRET_CHECKSUM` pod annotation on top of the Helm output.

Install and upgrade:

```bash
# 1. Render the chart into the overlay base
helm template data-sync helm/charts/data-sync \
  --namespace data-sync \
  -f helm/charts/data-sync/values.production.yaml \
  > standard/data-sync/production/base/data-sync.yaml

# 2. Hash the Redis Secret (use `shasum -a 256` on macOS)
kubectl -n data-sync get secret data-sync-redis -o jsonpath='{.data}' | sha256sum

# 3. Put the hash in SECRET_CHECKSUM in standard/data-sync/production/kustomization.yaml,
#    review the diff and commit

# 4. Apply
kubectl apply -k standard/data-sync/production
kubectl -n data-sync rollout status deployment/data-sync --timeout=5m
```

Image tag changes go in `image.tag` in `values.production.yaml`, followed by the same steps. After a Redis password rotation, steps 2-4 are enough: the new hash changes the pod template, which rolls the pods.

Rollback: revert the commit and apply again. For an immediate fix:

```bash
kubectl -n data-sync rollout undo deployment/data-sync
```
