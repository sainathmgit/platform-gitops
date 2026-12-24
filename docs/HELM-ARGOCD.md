# Helm and Argo CD: Multi-Environment GitOps

This guide covers the project's reusable ecommerce Helm chart and its Argo CD Applications for development, staging, and production.

## Architecture

```text
Git repository (chart + values)
              |
              v
     Argo CD repo server
     renders Helm templates
              |
              v
  Kubernetes manifests / cluster
              |
              v
 Argo CD continuously reconciles
```

Argo CD invokes Helm to render templates into Kubernetes manifests. It then applies and monitors those resources. Helm is a manifest generator in this workflow; Argo CD manages sync state, continuous reconciliation, and rollback through Git revisions.

| Helm CLI workflow | Helm through Argo CD |
|---|---|
| `helm install` | Create or configure an Argo CD Application |
| `helm upgrade` | Commit a chart or values change to Git |
| `helm rollback` | Revert the desired configuration in Git |
| Helm manages release lifecycle | Argo CD manages desired state and synchronization |

## Repository structure

```text
platform-gitops/
├── argocd/
│   ├── ecommerce-dev.yaml
│   ├── ecommerce-staging.yaml
│   └── ecommerce-prod.yaml
├── helm/
│   └── ecommerce/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── values-dev.yaml
│       ├── values-staging.yaml
│       ├── values-prod.yaml
│       └── templates/
│           ├── deployment.yaml
│           └── service.yaml
└── docs/
```

One chart avoids duplicating Kubernetes templates. Separate values files customize the same chart without duplicating its workload definitions.

## Values and precedence

The chart's `values.yaml` supplies common defaults. Each Argo CD Application provides that file and its environment-specific values file. Later files override earlier values when keys overlap:

1. Chart defaults in `values.yaml`
2. The environment file, such as `values-prod.yaml`

For example, the common replica count is two, while production overrides it to three. The Applications select separate Kubernetes namespaces, so the common Helm release name does not cause resource name collisions between environments.

The repository's environment targets are:

| Environment | Argo CD Application | Namespace | Replicas |
|---|---|---|---:|
| Development | `ecommerce-dev` | `dev` | 1 |
| Staging | `ecommerce-staging` | `staging` | 2 |
| Production | `ecommerce-prod` | `production` | 3 |

## Validate the chart

Run these commands from the repository root before relying on Argo CD to deploy a chart change:

```powershell
helm lint .\helm\ecommerce

helm template ecommerce .\helm\ecommerce `
  --namespace dev `
  -f .\helm\ecommerce\values.yaml `
  -f .\helm\ecommerce\values-dev.yaml

helm template ecommerce .\helm\ecommerce `
  --namespace staging `
  -f .\helm\ecommerce\values.yaml `
  -f .\helm\ecommerce\values-staging.yaml

helm template ecommerce .\helm\ecommerce `
  --namespace production `
  -f .\helm\ecommerce\values.yaml `
  -f .\helm\ecommerce\values-prod.yaml
```

Check the rendered image, namespace, resource requests and limits, and replica count for each environment.

## Application configuration

Each manifest in `argocd/` points to this repository's `helm/ecommerce` chart and selects its own values file and destination namespace. For example:

```yaml
source:
  repoURL: https://github.com/sainathmgit/platform-gitops.git
  targetRevision: main
  path: helm/ecommerce
  helm:
    releaseName: ecommerce
    valueFiles:
      - values.yaml
      - values-prod.yaml

destination:
  server: https://kubernetes.default.svc
  namespace: production
```

`CreateNamespace=true` lets Argo CD create the destination namespace when syncing.

## Image promotion workflow

Separate application CI from GitOps deployment:

1. CI builds, tests, and scans the application image.
2. CI pushes an immutable image tag or digest to the registry.
3. A reviewed Git change updates the development values.
4. After validation, a reviewed change promotes the same artifact to staging.
5. After staging approval, a reviewed change promotes it to production.
6. Argo CD detects the commit and reconciles the selected environment.

CI should not need to run `kubectl apply` or `helm upgrade` for this GitOps workflow.

## Production practices

- Use immutable image references and promote the same tested image across environments.
- Protect production changes with branch protection, code review, and appropriate repository permissions.
- Keep secrets out of plaintext values files; use a secret manager integration.
- Decide between automated and manual production sync based on organizational change controls.
- Roll back by reverting the Git change to a known-good image or configuration.
- Monitor both Argo CD sync status and Kubernetes health; they describe different aspects of the application.
