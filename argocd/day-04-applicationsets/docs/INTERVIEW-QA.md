# Day 4: ApplicationSet Interview Q&A

## What is the difference between an Application and an ApplicationSet?

An Application describes one source-to-destination deployment. An ApplicationSet uses generators and a template to create or manage multiple Applications.

## Does an ApplicationSet deploy workloads directly?

No. It generates Argo CD Application resources. The Application Controller reconciles the workloads described by those Applications.

## List generator vs Git generator?

The List generator uses explicit parameter entries. The Git generator discovers directories or files from a Git repository.

## What does the Matrix generator do?

It combines the outputs of two generators, such as a list of services and a list of environments, to generate their combinations.

## What does the Cluster generator require?

Target clusters must be registered with Argo CD. Cluster labels can select which registered clusters receive generated Applications.

## App of Apps vs ApplicationSet?

App of Apps uses a parent Application to manage child Application manifests in Git. ApplicationSet generates Applications from templates and generators; it is suited to repeated or discovered configurations.

## What is the risk of deleting a generated Application?

The ApplicationSet may recreate it if its generator still emits it. If generation stops or the ApplicationSet is deleted, the generated Application can be removed; finalizers may also delete managed resources. Preservation policies and pruning controls should be tested before production use.

## How would you manage many services across many clusters?

Use standardized Helm charts and values, Git/Cluster generators or a Matrix generator when appropriate, restricted AppProjects, protected Git branches, reviewed image promotion, least-privilege cluster registration, and monitoring of Application health and sync state.

## What happens if Git hosting is unavailable?

Existing workloads usually continue running, but Argo CD may be unable to fetch a new desired revision or synchronize changes until repository access is restored.
