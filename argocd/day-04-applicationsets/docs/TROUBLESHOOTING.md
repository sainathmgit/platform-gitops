# Day 4 Troubleshooting

## ApplicationSet does not generate Applications

```powershell
kubectl get applicationsets -n argocd
kubectl describe applicationset day4-ecommerce-list -n argocd
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-applicationset-controller --tail=100
```

Check that the ApplicationSet CRD and controller exist, the manifest is valid, generator parameters are present, and the controller can access the Git repository.

## Generated Application source fails

Check `repoURL`, target revision, chart or manifest path, and the configured values filenames. Validate the chart locally:

```powershell
helm lint .\helm\ecommerce
helm template ecommerce .\helm\ecommerce `
  --namespace dev `
  -f .\helm\ecommerce\values.yaml `
  -f .\helm\ecommerce\values-dev.yaml
```

## Generated Application is OutOfSync or Degraded

```powershell
argocd app get <application-name>
argocd app diff <application-name>
kubectl get events -n <destination-namespace> --sort-by=.lastTimestamp
```

Review the generated Application source, cluster destination, namespace, rendered values, workload events, and image availability.

## Git directory generator finds no directories

Confirm the generator `repoURL`, branch, directory glob, and that each matching directory is committed. Ensure the source path template points to a directory containing valid manifests.

## Cluster generator finds no clusters

```powershell
argocd cluster list
kubectl get secrets -n argocd -l argocd.argoproj.io/secret-type=cluster --show-labels
```

Confirm target clusters are registered and their cluster Secrets have the exact label key and values selected by the generator.

## Matrix output is incomplete or invalid

Check that both generators return the expected parameters, the chart path exists for every service, and each referenced environment values file exists. With two List generators, the result count is the product of their element counts.

## ApplicationSet removal unexpectedly affects workloads

Inspect the ApplicationSet `syncPolicy`, generated Application finalizers, Application pruning, and resource-preservation settings. `preserveResourcesOnDeletion` protects child resources when an Application is deleted; it does not disable normal pruning during a sync. Test removal in a non-production environment.

## Permission denied by AppProject

Check that the repository is listed in `sourceRepos`, the destination cluster and namespace are allowed, and all rendered resource kinds are included in the project policy.
