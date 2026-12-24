# Quick Start

## Prerequisites

- A Kubernetes cluster with `kubectl` configured
- Argo CD installed in the `argocd` namespace
- Helm CLI for local chart validation
- Repository access configured in Argo CD if the Git repository is private

## Validate the chart locally

From the repository root:

```powershell
helm lint .\helm\ecommerce

helm template ecommerce .\helm\ecommerce `
  --namespace dev `
  -f .\helm\ecommerce\values.yaml `
  -f .\helm\ecommerce\values-dev.yaml
```

Repeat with `staging` / `values-staging.yaml` and `production` / `values-prod.yaml` to review those rendered outputs.

## Apply the Argo CD Applications

```powershell
kubectl apply -f .\argocd\ecommerce-dev.yaml
kubectl apply -f .\argocd\ecommerce-staging.yaml
kubectl apply -f .\argocd\ecommerce-prod.yaml
```

## Check Argo CD status and workloads

```powershell
kubectl get applications -n argocd
kubectl get deployments -n dev
kubectl get deployments -n staging
kubectl get deployments -n production
```

With automated sync enabled, Argo CD reconciles each Application after it is created.

## Make a GitOps change

1. Change an image tag or environment value in the appropriate values file.
2. Render the chart locally and review the result.
3. Commit and push the change to the configured branch.
4. Inspect the Application diff and sync status:

```powershell
argocd app get ecommerce-dev
argocd app diff ecommerce-dev
argocd app history ecommerce-dev
```

Argo CD should detect the Git change and synchronize it according to the Application policy.
