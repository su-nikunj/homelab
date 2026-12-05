# Bootstrap a new cluster

Steps to install this repository on a new machine or a new cluster.

## Prerequisites

- A working Kubernetes cluster with `kubectl` access.
- Flux CLI v2.10 or newer.
- `git` and an SSH key that can push to `github.com/su-nikunj/homelab`.
- A way to reach the workloads you deploy, for example a NodePort, a LoadBalancer, or an Ingress.

Install the Flux CLI:

```bash
# macOS
brew install fluxcd/tap/flux

# Linux
curl -s https://fluxcd.io/install.sh | sudo bash
```

Check the cluster:

```bash
kubectl version
flux --version
flux check --pre
```

Fix anything `flux check --pre` reports before you continue.

## 1. Point kubectl at the cluster

For k3s:

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
kubectl get nodes
```

## 2. Bootstrap Flux

Option A uses SSH and does not need a GitHub token.

```bash
flux bootstrap git \
  --url=ssh://git@github.com/su-nikunj/homelab.git \
  --branch=main \
  --path=./clusters/home \
  --private-key-file="$HOME/.ssh/id_ed25519"
```

Option B uses a GitHub token.

```bash
export GITHUB_TOKEN=<token with repo scope>
flux bootstrap github \
  --owner=su-nikunj \
  --repository=homelab \
  --branch=main \
  --path=./clusters/home \
  --personal
```

`flux bootstrap` can be run more than once. It installs the controllers in `flux-system`, creates the deploy key and secret if they are missing, commits the Flux manifests if they changed, and creates the root Kustomization for `./clusters/home`.

## 3. Watch the cluster sync

```bash
flux get sources git --watch
flux get kustomizations --watch
```

The `flux-system` Kustomization should report `Ready=True`. If the repository contains apps, their Kustomizations appear here too.

## 4. Check the cluster

```bash
flux get kustomizations
kubectl get pods -A
```

## Restore after losing a cluster

Run steps 1 to 3 again on the new cluster. The repository holds all the manifests, so there is no extra backup step for them. Resources created manually with `kubectl` will not be restored.
