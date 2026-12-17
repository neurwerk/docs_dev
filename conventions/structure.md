# Structure and naming

## Product paths

Group files by product. Add component folders only when a product needs separate parts, such as `charts/studio/api/` and `charts/studio/web/` in Base. Use the [ownership table](ownership.md#choose-the-owner) to choose the repository.

| Repository | Path | Purpose |
| --- | --- | --- |
| Base or add-on | `charts/<product>/` | Deployment templates and reusable defaults |
| Base or add-on | `releases/<product>/` | Deployment definitions and product defaults |
| Base or add-on | `releases/namespaces/` | Namespace definitions |
| Base | `release/` | Platform publication metadata |
| Add-on | `release/manifest.yaml` | Product definitions, prerequisites, and release artifacts |
| Add-on | `tooling/` | Thin product commands and packaged native payloads |
| Client | `config/client.yaml` | Shared, non-secret client settings |
| Client | `apps/<product>/` or `infrastructure/<area>/<product>/` | Application or infrastructure overrides and ConfigMap generators in the example client |
| Client | `products/<product>/` | Product-specific inputs that generators can read from elsewhere |
| Client | `clusters/<cluster>/` | Source selection, product selection, and deployment order |

Use `values.yaml` for new product settings. Keep shared client settings in one place. Stage indexes reference product packages; the product files stay in their product folders. Follow [Client configuration](clients.md) when working with existing layouts.

## Names

- Use the product name directly: `keycloak`, `studio`, or `pii-engine`. Add a component or purpose when needed: `studio-api` or `postgres-auth`.
- Name namespaces by product or purpose. Components may share a namespace; separate them when ownership or isolation requires it.
- Use kebab-case for deployment paths and resource names. Follow [Helm's chart naming rules](https://helm.sh/docs/chart_best_practices/conventions/): at most 63 lowercase letters, digits or dashes, starting and ending with a letter or digit. Use the same vocabulary for [value keys](templates.md#design-values-for-overrides), such as `pii-engine` and `piiEngine`.
- Name resources by product and component or purpose. A Deployment and Service can both be `studio-api`; omit resource-kind suffixes. Distinguish multiple ConfigMaps or Secrets by purpose.
- Chart names identify packages, release names identify installations, and namespaces define scope. Keep their vocabulary consistent without forcing identical names.
- Use [standard labels](https://helm.sh/docs/chart_best_practices/labels/) for identity and queries: `app.kubernetes.io/name`, `app.kubernetes.io/instance`, `app.kubernetes.io/managed-by` and `helm.sh/chart`. Use `app.kubernetes.io/component` to distinguish roles. In the chart label, replace `+` in the version with `_`. Use annotations for hooks and metadata that operators do not query.
- Use explicit, stable selectors for Deployments, StatefulSets, DaemonSets and Services that select Pods. Match the Pod labels by name, instance and component as needed. Keep versions and other changing metadata out of selectors.
- Follow upstream naming and configuration requirements for dependencies and generated resources.
- Preserve published names, selectors, configuration keys and paths referenced by other packages. A spelling change can be a migration. Use the [language conventions](coding.md) for source identifiers.

## Scripts and application code

- Shared Tooling owns reusable operational helpers and setup mechanisms. Put container commands in `tooling/src/k8s_stack_tooling/` and workstation tools in `tooling/cli_tools/<tool>/`. Use `tooling/services/<service>/` for new host services. Check existing service definitions where their build or installer reads them.
- Add-ons own product definitions and native operational behavior in their own `tooling/` packages.
- Charts declare resources and invoke packaged workflows. Follow the [execution rules](templates.md#choose-where-code-belongs) for inline launchers and small chart-specific native files.
- Repository-specific build and test helpers stay with their repository. Application behavior stays with its component, regardless of programming language.
- Keep tests beside the project that owns the behavior. Add directories and shared helpers only when they serve a clear purpose.

## Add-on tooling layout

Use this layout for add-on tooling. Take the product identifier from the published package; it can differ from the repository name.

```text
tooling/
  Dockerfile
  pyproject.toml
  uv.lock
  src/
    <product>_tooling/
      __init__.py
      cli.py
      payloads/  # Optional native application payloads
  tests/
```

Use `<product>-tooling` for the Python distribution, `<product>_tooling` for imports, and `ghcr.io/neurwerk/k8s-stack-addon-<product>-tooling` for the image. `tooling/` is the Docker build context. Keep product documentation under its repository's `docs/` directory. Follow [Add-on conventions](addons.md#product-tooling) for dependencies, execution, and shared-helper use.
