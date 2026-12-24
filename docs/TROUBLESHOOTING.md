# Troubleshooting

## Helm chart not found

Verify that `spec.source.path` points to `helm/ecommerce` and that the path exists at the configured Git revision.

```powershell
argocd app get ecommerce-dev
```

## Values file not found

Check the spelling and location of each file in `spec.source.helm.valueFiles`. These paths are resolved relative to the chart directory.

## Unexpected replica count or configuration

Render the chart with the same values-file order used by the Application. Chart defaults apply first; later values files override earlier files.

```powershell
helm template ecommerce .\helm\ecommerce `
  --namespace production `
  -f .\helm\ecommerce\values.yaml `
  -f .\helm\ecommerce\values-prod.yaml
```

## Application is OutOfSync

Inspect the diff between the desired Git state and live resources:

```powershell
argocd app diff ecommerce-prod
argocd app resources ecommerce-prod
```

Check the target Git revision, source path, selected values files, and any manual changes made to the cluster.

## Application is Degraded or Pods are not ready

```powershell
kubectl get pods -n production
kubectl get events -n production --sort-by=.lastTimestamp
kubectl describe deployment ecommerce-ecommerce -n production
```

Investigate Pod readiness, rollout progress, resource pressure, and container events.

## ImagePullBackOff

Check that the image repository and immutable tag exist, and verify that the cluster has the required registry access. For private registries such as ECR, verify the approved image pull integration and permissions.

## Private repository access fails

Check the repository URL, target branch, and Argo CD repository credentials. Do not put access tokens in Git or paste them into logs or documentation.

## Chart dependency is missing

Check `Chart.yaml` and ensure dependencies are available to the repo server, for example by packaging them under the chart's `charts/` directory or using the repository's approved dependency workflow.

## Roll back a bad production image

Revert the Git change that introduced the image or values update, submit the required review, and let Argo CD reconcile the known-good desired state. Avoid manually changing the live Deployment, as reconciliation may overwrite that change.
