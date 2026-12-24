# Platform GitOps: E-commerce Helm Deployment

This repository demonstrates deploying one reusable Helm chart to development, staging, and production with Argo CD. Environment-specific configuration lives in Git, and Argo CD renders the chart and continuously reconciles each environment.

## Repository layout

```text
argocd/
  ecommerce-dev.yaml
  ecommerce-staging.yaml
  ecommerce-prod.yaml
helm/
  ecommerce/
    Chart.yaml
    values.yaml
    values-dev.yaml
    values-staging.yaml
    values-prod.yaml
    templates/
      deployment.yaml
      service.yaml
docs/
  HELM-ARGOCD.md
  QUICKSTART.md
  TROUBLESHOOTING.md
  INTERVIEW-QA.md
argocd/
  day-04-applicationsets/
    README.md
    list-generator/
    git-generator/
    cluster-generator/
    matrix-generator/
    app-of-apps/
    app-project/
```

## How it works

1. A developer updates the chart or an environment values file and pushes a Git commit.
2. Argo CD reads the `Application` configuration for that environment.
3. The Argo CD repo server renders the Helm chart with the selected values files.
4. Argo CD compares the generated manifests with the live cluster and reconciles differences.

Argo CD uses Helm as a template renderer; Argo CD, rather than Helm's install/upgrade lifecycle, manages synchronization and drift correction.

## Environment configuration

| Environment | Application | Namespace | Values file | Replicas |
|---|---|---|---|---:|
| Development | `ecommerce-dev` | `dev` | `values-dev.yaml` | 1 |
| Staging | `ecommerce-staging` | `staging` | `values-staging.yaml` | 2 |
| Production | `ecommerce-prod` | `production` | `values-prod.yaml` | 3 |

## Documentation

- [Helm and Argo CD guide](docs/HELM-ARGOCD.md)
- [Quick start](docs/QUICKSTART.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Interview Q&A](docs/INTERVIEW-QA.md)
- [Day 4: ApplicationSets and multi-cluster GitOps](argocd/day-04-applicationsets/README.md)

## Production notes

- Replace the example NGINX image with the application's actual image.
- Prefer immutable image tags or digests; avoid `latest`.
- Use reviewed Git changes to promote the same tested artifact between environments.
- Do not commit plaintext secrets. Use an approved secret manager integration, such as External Secrets Operator with AWS Secrets Manager.
- Decide whether production uses automated or manual sync based on release controls. Automated sync should be paired with protected branches and required reviews.
