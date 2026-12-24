# Day 4: ApplicationSets, App of Apps, and Multi-Cluster GitOps

This lab builds on the ecommerce Helm chart in `helm/ecommerce`. It demonstrates generating Argo CD Applications with List, Git, Cluster, and Matrix generators, organizing child Applications with App of Apps, and limiting deployment permissions with an AppProject.

## Lab layout

```text
day-04-applicationsets/
├── README.md
├── list-generator/ecommerce-list.yaml
├── git-generator/
│   ├── applicationset.yaml
│   └── services/{frontend,user-api,payment-api}/manifests/deployment.yaml
├── cluster-generator/ecommerce-clusters.yaml
├── matrix-generator/ecommerce-matrix.yaml
├── app-of-apps/
│   ├── root-app.yaml
│   └── applications/{ecommerce-dev,ecommerce-staging,ecommerce-prod}.yaml
├── app-project/ecommerce-project.yaml
└── docs/
    ├── DAY4-GUIDE.md
    ├── INTERVIEW-QA.md
    └── TROUBLESHOOTING.md
```

## Prerequisites

- The existing `platform-gitops` repository is pushed to GitHub.
- Argo CD is installed and the `applicationsets.argoproj.io` CRD/controller are available.
- The target repo URL in the manifests is `https://github.com/sainathmgit/platform-gitops.git`.
- The local cluster is registered as Argo CD's in-cluster destination for the List, Git, Matrix, and App of Apps labs.
- For the Cluster generator lab, remote clusters must already be registered in Argo CD and their cluster Secrets labeled with an `environment`.

No new GitHub repository is needed; commit and push changes to the existing `platform-gitops` repository.

## Labs

| Lab | File | Purpose |
|---|---|---|
| List generator | `list-generator/ecommerce-list.yaml` | Generate dev, staging, and prod Applications from explicit parameters |
| Git directory generator | `git-generator/applicationset.yaml` | Discover microservice directories and create one Application per directory |
| Cluster generator | `cluster-generator/ecommerce-clusters.yaml` | Target registered clusters by environment label |
| Matrix generator | `matrix-generator/ecommerce-matrix.yaml` | Combine service and environment parameters |
| App of Apps | `app-of-apps/root-app.yaml` | Manage child Application manifests from a parent Application |
| AppProject | `app-project/ecommerce-project.yaml` | Restrict repositories, destinations, and resource kinds |

Read the [Day 4 guide](docs/DAY4-GUIDE.md) before applying the examples. The labs use separate `day4-` Application names and namespaces so they do not replace or share workloads with the existing Day 3 Applications. The manifests are examples; apply only the labs you intend to run.

## Quick check

```powershell
kubectl get crd applicationsets.argoproj.io
kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-applicationset-controller
kubectl get applicationsets -n argocd
kubectl get applications -n argocd
```

The List, Git, and Matrix examples include `create-update` and resource-preservation settings as deletion safeguards. These settings do not replace branch protection, review, backups, or testing deletion behavior.
