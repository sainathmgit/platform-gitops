# Helm and Argo CD Interview Q&A

## How does Argo CD deploy Helm charts?

Argo CD uses Helm to render chart templates into Kubernetes manifests. Argo CD then compares and synchronizes those manifests with the live cluster.

## Does Argo CD use `helm install` and `helm upgrade`?

Not for its normal Helm integration. Helm is used as a manifest renderer; Argo CD manages desired state, synchronization, and continuous reconciliation.

## How do you deploy one chart to several environments?

Use one reusable chart, environment-specific values files, and separate Argo CD Applications. Each Application points to the chart, selects its values files, and deploys to its own namespace.

## How are values overrides applied?

Chart defaults are applied first, followed by values files in the order configured. Later files override overlapping keys from earlier files.

## How would you promote a build from staging to production?

Promote the same immutable image tag or digest through reviewed Git changes to each environment's values file. Argo CD reconciles each environment from the approved configuration.

## How do you roll back a deployment managed by Argo CD?

Revert the Git commit or restore a known-good image version in Git. Argo CD then reconciles the previous desired state.

## How should secrets be managed?

Do not commit plaintext secrets or place them in ordinary values files. Use an approved secret-management integration, such as External Secrets Operator backed by AWS Secrets Manager.

## How do you troubleshoot wrong rendered values?

Check the Application's chart path and `valueFiles`, confirm values-file order, and render the chart locally with the same namespace and files. Compare the rendered output with the Argo CD diff.

## How do you protect production deployments?

Use protected branches, required pull-request reviews, repository permissions, Argo CD RBAC, and an intentional sync policy. Automated sync can still be controlled through approved Git changes.

## How could Argo CD manage many services consistently?

Standardize reusable charts and GitOps configuration, organize Applications by service and environment, and consider ApplicationSets when repeatable Application generation is appropriate.
