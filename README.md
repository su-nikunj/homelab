# homelab

This repository holds the Kubernetes manifests for my homelab cluster. Flux CD runs inside the cluster and applies whatever is committed to `main`.

## Reconciliation flow

1. Flux polls the `main` branch every minute.
2. The root Kustomization applies `clusters/home`.
3. Each Flux Kustomization in `clusters/home` applies one app from `apps/`.

```
GitHub: su-nikunj/homelab (main)
        |
        v
clusters/home/                     root Kustomization
├── flux-system/                   Flux controllers and sync manifests
│   ├── gotk-components.yaml       Flux version, generated
│   ├── gotk-sync.yaml             GitRepository and root Kustomization
│   └── kustomization.yaml
└── <app>-kustomization.yaml       one Flux Kustomization per app

apps/<app>/                        plain Kustomize overlay
├── namespace.yaml
├── deployment.yaml
├── service.yaml
└── kustomization.yaml
```

`clusters/home` has no `kustomization.yaml` on purpose. Flux builds one at runtime from the top level YAML files. A subdirectory that has its own `kustomization.yaml`, such as `flux-system/`, is applied as one unit.

## Layout

| Path | Contents |
| --- | --- |
| `apps/` | Workloads, each directory has its own `kustomization.yaml` |
| `clusters/home/` | Flux entrypoint for the home cluster |
| `clusters/vps/` | Placeholder for a future VPS cluster |
| `infrastructure/` | Placeholder for shared infrastructure such as ingress and cert-manager |

## Documentation

- [Bootstrap a new cluster](docs/bootstrap.md)
- [Add an app](docs/adding-an-app.md)

## Validation

Every push and pull request runs `.github/workflows/validate.yaml`. It renders each directory in `apps/` with `kustomize` and checks the output with `kubeconform`.

To run the same check locally:

```bash
kustomize build apps/<app> | kubeconform -strict -summary -ignore-missing-schemas
```

The workflow only reports a result. It does not change the repository or the cluster.

To keep `main` from breaking, enable branch protection or a ruleset on `main`, require a pull request, and require the `Render and validate` check before merging. If a bad commit lands anyway, Flux does not roll back. If the manifests fail to build it applies nothing and reports an error. If some resources apply, they stay applied. Fix the manifests or revert the commit, then reconcile.

## Conventions

- Pin image tags. Do not use `latest`.
- Do not run `kubectl apply`, `kubectl edit`, or `kubectl delete` on resources that Flux manages. Make the change in Git and push. Manual changes cause drift and can be overwritten on the next reconcile.
- Do not commit plaintext secrets.
- Put app manifests in `apps/<app>/` with a `kustomization.yaml`, and add the matching Flux Kustomization in `clusters/home/`. Files placed in `clusters/home/flux-system/` are not applied.
- To apply a change immediately, run `flux reconcile kustomization flux-system --with-source` instead of waiting for the next poll.
