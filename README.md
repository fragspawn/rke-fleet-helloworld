# Hello World — RKE + Fleet GitOps

A minimal **Hello World** Helm chart delivered to **RKE / RKE2** clusters with **Rancher Fleet** continuous delivery and a **Fleet CI** GitHub Actions pipeline.

```
Git push → Fleet CI (lint / template / schema) → merge to main
                                              ↓
                         Rancher Fleet (GitRepo) reconciles
                                              ↓
                              RKE / RKE2 downstream clusters
```

## Layout

```
.
├── apps/
│   └── hello-world/          # Helm chart + fleet.yaml (Fleet bundle path)
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── fleet.yaml        # namespace, release, targetCustomizations
│       └── templates/
├── gitrepos/
│   └── hello-world.yaml      # GitRepo CR applied on the Rancher manager
├── .github/workflows/
│   └── fleet-ci.yml          # CI: helm lint, template, kubeconform, fleet apply
├── .fleetignore
└── README.md
```

## Prerequisites

- Rancher with Fleet enabled (built-in Continuous Delivery)
- One or more downstream **RKE** or **RKE2** clusters registered in workspace `fleet-default`
- `kubectl` context pointing at the Rancher management cluster
- Optional local tools: [Helm 3](https://helm.sh), [fleet CLI](https://github.com/rancher/fleet)

## Downstream App Bundle mode (no GitRepo CRD required)

If you deploy from **Rancher Fleet Continuous Delivery App Bundle** directly to a downstream RKE/RKE2 cluster, do not apply or include `gitrepos/hello-world.yaml`.

Use only this bundle path:

```text
apps/hello-world
```

This path contains Helm chart resources only (`Deployment`, `Service`, `ConfigMap`, etc.) and does not require Fleet CRDs on the downstream cluster.

Important:

- `gitrepos/hello-world.yaml` is a management-cluster object (`kind: GitRepo`).
- Applying or packaging that file for downstream deployment will fail with: `no matches for kind "GitRepo"`.
- If your App Bundle UI asks for a repo path, select `apps/hello-world` (not repo root).

## 1. Label target clusters

Fleet selects clusters by labels on `clusters.fleet.cattle.io` in `fleet-default`:

```bash
# List clusters known to Fleet
kubectl get clusters.fleet.cattle.io -n fleet-default

# Label for environment + provider (matches fleet.yaml + GitRepo targets)
kubectl -n fleet-default label clusters.fleet.cattle.io/<cluster-name> \
  env=dev provider=rke2 --overwrite
```

Supported `env` values in this repo: `dev`, `staging`, `prod`.

## 2. Point Fleet at this repository

Edit `gitrepos/hello-world.yaml` and set `spec.repo` (and branch/auth if needed):

```yaml
spec:
  repo: https://github.com/<org>/<repo>.git
  branch: main
  paths:
    - apps/hello-world
```

Apply the GitRepo on the management cluster:

```bash
kubectl apply -f gitrepos/hello-world.yaml
```

For a private repo, create a secret first and reference it:

```bash
kubectl -n fleet-default create secret generic git-auth \
  --from-literal=username=<user> \
  --from-literal=password=<token-or-password>
# Then set clientSecretName: git-auth on the GitRepo
```

## 3. Watch the rollout

```bash
kubectl -n fleet-default get gitrepo hello-world -w
kubectl -n fleet-default get bundles,bundledeployments -l fleet.cattle.io/repo-name=hello-world

# On a downstream cluster (or via Rancher UI → Continuous Delivery)
kubectl -n hello-world get deploy,svc,pods
kubectl -n hello-world port-forward svc/hello-world 8080:8080
# open http://127.0.0.1:8080
```

Or use **Rancher UI → Continuous Delivery → Git Repos**.

## Local chart development

```bash
# Lint
helm lint apps/hello-world --strict

# Render
helm template hello-world apps/hello-world --namespace hello-world

# Install directly (bypasses Fleet — useful for smoke tests)
helm upgrade --install hello-world apps/hello-world \
  --namespace hello-world --create-namespace

# Optional: produce a Fleet Bundle without a cluster
fleet apply hello-world apps/hello-world -o /tmp/bundle.yaml
```

## Per-environment values

Overrides live in `apps/hello-world/fleet.yaml` under `targetCustomizations`. First match wins:

| Cluster label | Replicas | Message |
|---------------|----------|---------|
| `env=dev`     | 1        | Hello from DEV (RKE) via Fleet |
| `env=staging` | 2        | Hello from STAGING (RKE) via Fleet |
| `env=prod`    | 3        | Hello from PROD (RKE) via Fleet (+ soft anti-affinity) |

Change values in Git; Fleet reconciles. No `helm upgrade` on the cluster.

## Fleet CI workflow

`.github/workflows/fleet-ci.yml` runs on PRs and pushes that touch the chart:

1. **Helm lint** (strict)
2. **Helm template** for default / dev / staging / prod value sets
3. **kubeconform** schema validation (Kubernetes 1.28 APIs, RKE2-friendly)
4. **fleet.yaml / GitRepo** structure checks
5. **fleet apply** dry-run (best-effort Bundle render)

CI never deploys. Deployment is pull-based by Fleet after merge to the watched branch.

## GitOps change flow

1. Open a PR that edits `apps/hello-world/**`
2. Fleet CI must pass
3. Merge to `main`
4. Fleet polls (or receives a webhook) → updates Bundle → agents apply on matching RKE clusters
5. Drift correction is enabled on the sample GitRepo (`correctDrift.enabled: true`)

## Troubleshooting

| Symptom | Check |
|---------|--------|
| GitRepo stuck `GitUpdating` | Repo URL, branch, credentials, network from Rancher |
| Bundle `NotReady` | `kubectl -n fleet-default describe bundle …`; agent logs on downstream |
| No deploy on a cluster | Cluster labels (`env`, `provider`) vs `targets` / `targetCustomizations` |
| Wrong values | Confirm first matching `targetCustomizations` entry; inspect Bundle values |
| Image pull errors | Downstream nodes must reach `nginxinc/nginx-unprivileged` (or set a private mirror in values) |

## References

- [Fleet documentation](https://fleet.rancher.io/)
- [fleet.yaml reference](https://fleet.rancher.io/ref-fleet-yaml)
- [Fleet examples](https://github.com/rancher/fleet-examples)
- [Rancher Continuous Delivery](https://ranchermanager.docs.rancher.com/integrations-in-rancher/fleet/overview)
