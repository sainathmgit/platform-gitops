# Day 4 Lab Guide: ApplicationSets and Multi-Cluster GitOps

## Learning goals

- Explain how ApplicationSets generate Argo CD Applications.
- Use List, Git directory, Cluster, and Matrix generators.
- Compare ApplicationSet with App of Apps.
- Restrict application sources and destinations with an AppProject.
- Understand generation and deletion risks.

## Architecture

An ApplicationSet combines a generator with an Application template. The ApplicationSet controller creates or updates Argo CD `Application` resources. The Argo CD Application Controller then renders sources and synchronizes Kubernetes resources.

```text
Generator + Application template
                |
                v
        ApplicationSet Controller
                |
                v
      Argo CD Application resources
                |
                v
        Application Controller
                |
                v
       Kubernetes resources/clusters
```

## Before starting

Verify the controller and CRD are available:

```powershell
kubectl get crd applicationsets.argoproj.io
kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-applicationset-controller
```

The repository already exists at `https://github.com/sainathmgit/platform-gitops.git`; push lab changes there. The examples below use `day4-` names so they do not overwrite the Day 3 Applications named `ecommerce-dev`, `ecommerce-staging`, and `ecommerce-prod`.

## Lab 1: List generator

The List generator uses explicit parameters to generate one Application per environment:

```powershell
kubectl apply -f .\argocd\day-04-applicationsets\list-generator\ecommerce-list.yaml
kubectl get applicationsets -n argocd
kubectl get applications -n argocd
```

Expected generated names are `day4-list-ecommerce-dev`, `day4-list-ecommerce-staging`, and `day4-list-ecommerce-prod`. Each selects the matching values file from the existing Helm chart and deploys to its own `day4-list-*` namespace.

## Lab 2: Git directory generator

The Git generator discovers each directory under:

```text
argocd/day-04-applicationsets/git-generator/services/*
```

Each discovered service directory has a `manifests` directory. To try the lab:

```powershell
kubectl apply -f .\argocd\day-04-applicationsets\git-generator\applicationset.yaml
kubectl get applications -n argocd
kubectl get deployments -n day4-microservices
```

The sample workloads use NGINX as a placeholder, not as actual service implementations. Add a new service directory with `manifests/deployment.yaml`, commit and push it, and verify that the generator discovers it.

## Lab 3: App of Apps

The root Application reads child Application manifests from the repository:

```powershell
kubectl apply -f .\argocd\day-04-applicationsets\app-of-apps\root-app.yaml
kubectl get applications -n argocd
```

The root Application should create the three child Applications in its source directory. Their names and `day4-appofapps-*` namespaces are separate from the Day 3 workloads. Use App of Apps for hierarchical bootstrapping when desired, and tightly control who can modify the parent source: a parent can create powerful child Applications.

## Lab 4: Cluster generator

The Cluster generator selects registered cluster credentials by labels. Register clusters using an approved least-privilege process, then label the corresponding Argo CD cluster Secrets, for example:

```powershell
kubectl get secrets -n argocd -l argocd.argoproj.io/secret-type=cluster
kubectl label secret <cluster-secret> -n argocd environment=dev
```

Use the values `dev`, `staging`, or `prod`. Apply the generator only after the target clusters have been registered and correctly labeled:

```powershell
kubectl apply -f .\argocd\day-04-applicationsets\cluster-generator\ecommerce-clusters.yaml
```

Cluster registration and Secret labeling grant deployment reach; review credentials and access before doing this in a shared or production cluster.

## Lab 5: Matrix generator

The Matrix generator combines service parameters with environment parameters. The supplied example uses the existing ecommerce chart as one service and generates one Application per environment in isolated `day4-matrix-*` namespaces:

```powershell
kubectl apply -f .\argocd\day-04-applicationsets\matrix-generator\ecommerce-matrix.yaml
kubectl get applications -n argocd
```

To scale the example to multiple services, add each service and its valid `chartPath` to the service list. Each chart must exist and provide the environment values files referenced by the second list.

## Lab 6: AppProject restrictions

The example AppProject restricts the allowed Git repository, destination namespaces, and namespaced resource kinds:

```powershell
kubectl apply -f .\argocd\day-04-applicationsets\app-project\ecommerce-project.yaml
```

The Application templates use the `default` project so the labs can be run independently. After applying and reviewing the restricted AppProject, update the relevant Application or ApplicationSet templates to use `day4-ecommerce`. Keep that project aligned with the actual resource kinds the chart renders.

## Generator and deletion safety

The List, Git, and Matrix examples configure `applicationsSync: create-update` and `preserveResourcesOnDeletion: true` as safeguards against removing generated Applications and their workloads. Confirm that the installed ApplicationSet controller permits per-ApplicationSet policy overrides. These controls do not disable ordinary Application pruning during sync, and they do not replace backups, reviews, or a tested removal procedure.

Before removing a generator entry or deleting an ApplicationSet:

1. Inspect which Applications it currently generates.
2. Understand whether the generated Applications or their child resources will be deleted.
3. Use a test namespace/cluster first.
4. Review the `syncPolicy`, pruning, finalizers, and preservation behavior.

## App of Apps vs ApplicationSet

| Topic | App of Apps | ApplicationSet |
|---|---|---|
| Main purpose | Parent Application manages child Application manifests | Generator creates Applications from data and templates |
| Dynamic discovery | Not inherently; child manifests are maintained in Git | Supported through Git, Cluster, SCM, and other generators |
| Useful for | Platform bootstrap and hierarchy | Repetitive environment, service, and cluster combinations |
| Key risk | Parent source can create powerful child Applications | Generator changes can remove or alter generated Applications |

## Production promotion pattern

Build and scan an immutable application image once, then promote the same image reference across dev, staging, and production through reviewed Git changes. ApplicationSets automate Application creation; they do not replace CI, approval controls, secret management, observability, or rollout verification.
