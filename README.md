# Neurwerk stack developer guide

The Neurwerk stack runs shared services and optional applications on Kubernetes. Base defines deployments, component repositories build applications, and each client selects what to run. Use this guide to find the source of a change and follow it through to a running workload.

## Find a guide

| I want to… | Start here |
| --- | --- |
| Find the right repository or review a change across projects | [Repository map](repos.md) · [Ownership and reuse](conventions/ownership.md) |
| Understand a request from sign-in to the provider | [Architecture](architecture/README.md) · [Authentication and permissions](architecture/authentication.md) |
| Find the rules for the file I'm editing | [Conventions by directory](conventions/README.md#guides) |
| Set up local tools and choose the right checks | [Tools](tools.md) · [Builds and checks](conventions/build.md) |
| Add a product or change its configuration | [Add-ons](conventions/addons.md) · [Helm templates](conventions/templates.md) · [Client configuration](conventions/clients.md) |
| Prepare a release, operate a service or investigate a failure | [Operations](operations/README.md) |

## Example: trace a Studio setting

Suppose usage totals reset at the wrong time of day. Follow `frontendStudio.api.usageTimezone` across the repositories:

1. The [Studio API chart](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/studio/api/values.yaml) defaults to UTC. The [Deployment](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/studio/api/templates/deployment.yaml) passes the effective value to the application as `K8S_STUDIO_USAGE_TIMEZONE`.
2. The [example client](https://github.com/neurwerk/k8s_stack_client_example_com/blob/main/apps/studio/values.yaml) selects `Europe/Berlin`. Its [Kustomize file](https://github.com/neurwerk/k8s_stack_client_example_com/blob/main/apps/studio/kustomization.yaml) puts that override in the `studio-product-values` ConfigMap.
3. The [Studio API release](https://github.com/neurwerk/k8s_stack_base/blob/main/releases/studio/api.yaml) reads the product override after the shared client settings. Check the [value precedence rules](conventions/deployment.md#configuration) and inspect the rendered Deployment.

If only one environment needs a different time zone, change its override. If the workload receives the right value but calculates the wrong day, check how the [Studio API reads the setting](https://github.com/neurwerk/k8s_stack_studio/blob/main/apps/api/src/k8s_stack_studio/config/settings.py) and how the [usage reader](https://github.com/neurwerk/k8s_stack_studio/blob/main/apps/api/src/k8s_stack_studio/lib/usage.py) applies it.
