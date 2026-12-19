# data-sync deployment

Deploys the data-sync FastAPI service to Kubernetes (Helm + Kustomize) and to EL8 VMs (Ansible).

```
helm/charts/data-sync/             Helm chart and per-environment values
standard/data-sync/production/     Kustomize overlay for production (base/ is helm template output)
roles/be-data-sync/                Ansible role
playbooks/playbook-data-sync.yml   playbook for the service group
group_vars/service.yml             variables for the service group
inventory.yml                      example inventory
docs/                              design notes
```

## Tooling

- Helm 3
- kubectl 1.27+ (built-in Kustomize v5)
- ansible-core 2.16.x and ansible-lint

ansible-core is pinned to 2.16 because later versions do not support Python 3.6 on managed hosts, and EL8's `yum`/`dnf` runs on Python 3.6.

```bash
pip install "ansible-core>=2.16,<2.17" ansible-lint
```

## Validate

```bash
helm lint helm/charts/data-sync -f helm/charts/data-sync/values.production.yaml
helm template data-sync helm/charts/data-sync -n data-sync -f helm/charts/data-sync/values.staging.yaml
kubectl kustomize standard/data-sync/production
ansible-lint
ansible-playbook playbooks/playbook-data-sync.yml --syntax-check
```

## Kubernetes

Staging and production install/upgrade commands are in [helm/charts/data-sync/README.md](helm/charts/data-sync/README.md).

## VMs

Run from the repository root so `ansible.cfg` is used.

```bash
ansible-playbook playbooks/playbook-data-sync.yml                 # new host
ansible-playbook playbooks/playbook-data-sync.yml --tags install  # packages and service user
ansible-playbook playbooks/playbook-data-sync.yml --tags deploy   # code release
```

The role only runs on hosts with `be_role: service`.

## Placeholders

| File | Value |
|---|---|
| `helm/charts/data-sync/values.yaml` | `image.repository` |
| `helm/charts/data-sync/values.staging.yaml` | `config.redisHost` |
| `helm/charts/data-sync/values.production.yaml` | `config.redisHost` |
| `standard/data-sync/production/kustomization.yaml` | `SECRET_CHECKSUM` (set at deploy time) |
| `roles/be-data-sync/defaults/main.yml` | `data_sync_repo_url`, `data_sync_app_module` |
| `group_vars/service.yml` | `data_sync_redis_host` |
| `inventory.yml` | host names |

The container image is a placeholder; building it is out of scope.
