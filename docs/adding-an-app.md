# Add an app

## 1. Create the manifests

```bash
mkdir -p apps/myapp
```

Add `namespace.yaml`, `deployment.yaml`, `service.yaml` and `kustomization.yaml` in `apps/myapp`. The kustomization lists the other files.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
  - deployment.yaml
  - service.yaml
```

## 2. Add the Flux Kustomization

Create `clusters/home/myapp-kustomization.yaml`.

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: myapp
  namespace: flux-system
spec:
  interval: 1m
  path: ./apps/myapp
  prune: true
  wait: true
  timeout: 2m
  sourceRef:
    kind: GitRepository
    name: flux-system
```

The file goes in `clusters/home/`, not in `flux-system/`. The `flux-system/kustomization.yaml` only includes `gotk-components.yaml` and `gotk-sync.yaml`, so a file placed there is ignored.

## 3. Commit and push

```bash
git add apps/myapp clusters/home/myapp-kustomization.yaml
git commit -m "Add myapp"
git push
```

## 4. Apply the change now

This skips the wait for the next poll.

```bash
flux reconcile kustomization flux-system --with-source
```

## 5. Check it

```bash
flux get kustomizations
kubectl -n <myapp-namespace> get all
```
