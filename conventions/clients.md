# Client configuration

A client declares what one environment should run, what access it approves and how to reach a ready state. Keep shared implementation with the [package owner](ownership.md). Use synthetic examples outside the client checkout.

## Trace a setting

1. Put a shared, non-secret environment fact in `config/client.yaml`. Set a product override only when the environment deliberately differs from the package default.
2. Follow the selected Flux source and path through its Kustomize index to the generator. A file under `products/` can be input to a generator elsewhere. Use the actual build root; preserve working paths and names.
3. Match the generated ConfigMap's namespace, stable name and data key to the consuming HelmRelease. Check [value precedence](deployment.md#configuration) and whether a change causes the intended reload.

For example, the [Studio generator](https://github.com/neurwerk/k8s_stack_client_example_com/blob/main/apps/studio/kustomization.yaml) reads shared settings from `config/client.yaml`, product overrides from `apps/studio/values.yaml` and pricing from `products/studio/mcp-pricing.yaml`. The [time zone example](../README.md#example-trace-a-studio-setting) follows an override into the Deployment. If every client should receive a new default, propose that change to the chart owner.

## Separate declarations from output

| Decision | Source |
| --- | --- |
| Where to fetch and which revision to use | The selected Flux source object. Follow the [pin and readiness rules](deployment.md#flux). |
| Which product and access to approve | The client declaration, referencing that source by name. Check permissions independently of selection. |
| When to reconcile | The hand-written dependency graph. Gate each consumer on the resource it actually needs. |
| Which validator is trusted | The reviewed validation revision. A candidate validator cannot approve itself or change the deployment pin. |

Where setup uses a generated selection file, derive it from the declaration **and the selected sources** with shared Tooling. Regenerate it with its inputs and compare a fresh result in a temporary location. Never edit generated fields by hand. Keep generated and authored fields distinct even when they share a file.

Keep non-secret client files in their native format. The [example cluster](https://github.com/neurwerk/k8s_stack_client_example_com/blob/main/clusters/prod-eu-1/kustomization.yaml) uses `selection.json=addon-selection.json` in Kustomize's `configMapGenerator.files` to publish a standalone JSON file under the key the consumer expects. Keep the ConfigMap name, namespace and reload behavior stable.

## Checks

Trace one change from the source pin through the package, generated values, approval and workload. Check for duplicate resource owners and cycles. Review the rendered result for disabled features and retained state. Check actual selected revisions and artifacts separately from the shape of the YAML.

Keep local validation adapters small and typed. Share parsing and source verification through released Tooling interfaces. Keep trusted bootstrap checks usable before the sources they verify have been fetched.
