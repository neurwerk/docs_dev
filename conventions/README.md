# Development conventions

**Keep it simple.** Choose the smallest change that solves today's problem safely. A reader should be able to follow it from input to result. If removing a layer makes that easier without losing a check or duplicating a decision, leave the layer out.

## Guides

Use [Ownership and reuse](ownership.md) to choose the repository and [Structure and naming](structure.md) to place the change. Review [Security](security.md) for access and data handling. Use [Builds and checks](build.md) to verify the result.

This folder is the single source for engineering conventions. Paths below are relative to the repository you are changing.

| Where you are working | Files to read together | Shared conventions |
| --- | --- | --- |
| Application `src/`, `apps/` or `packages/` | Entry point, settings, callers and tests | [Coding](coding.md), [Python](coding.md#python), [TypeScript and UI](coding.md#typescript-and-ui) |
| Tooling `src/k8s_stack_tooling/` or `cli_tools/<tool>/` | The project's `pyproject.toml`, `uv.lock` and tests, plus the image or service definition where applicable | [Scripts and application code](structure.md#scripts-and-application-code), [failure handling](coding.md#make-failures-readable) |
| `charts/<product>/` | `Chart.yaml` and `values.yaml`, plus `Chart.lock` and `values.schema.json` where present | [Helm templates and values](templates.md), [chart dependencies](deployment.md#helm-charts) |
| A chart's `templates/` or `files/` | The resource, its values, any included files and the release that selects it | [Template layout](templates.md#make-the-resource-visible), [script placement](templates.md#choose-where-code-belongs), [JSON and native files](templates.md#keep-files-readable) |
| A chart's `crds/` | Definitions, the owning HelmRelease and the resources that use them | [CRD installation and upgrades](deployment.md#custom-resource-definitions) |
| `releases/<product>/` or `releases/namespaces/` | `kustomization.yaml`, namespace definitions, HelmRelease and referenced settings | [Deployment](deployment.md), [value precedence](deployment.md#configuration), [Flux ordering](deployment.md#flux) |
| Base `release/` | `config.yaml`, generated `manifest.yaml` and the selected packages | [Generated files](ownership.md#track-copies-and-generated-files), [release checks](build.md#check-the-handoff) |
| Add-on `release/` or `tooling/` | `release/manifest.yaml`, product charts, commands and image definition | [Add-ons](addons.md), [product tooling](addons.md#product-tooling) |
| Client `config/`, `apps/`, `infrastructure/`, `products/` or `clusters/` | `config/client.yaml`, product overrides, generators, source pins and stage indexes | [Client configuration](clients.md), [selection and generated files](clients.md#separate-declarations-from-output) |
| `tests/`, `scripts/`, `.github/workflows/` or `Dockerfile` | Project dependencies, local check commands and the workflow that runs them | [Tests](#tests), [build logic](build.md#keep-build-logic-local), [runtime packaging](build.md#package-the-runtime) |
| `docs/` | The folder's `README.md`, topic pages and linked source files | [Documentation](documentation.md), [writing and review](documentation.md#write-and-review) |

## Apply a rule

These pages describe the intended design. The selected source, build files and workflows show what is implemented and checked today. See [Architecture](../architecture/README.md) for how the system fits together and [Operations](../operations/README.md) for verified procedures.

Review shared changes with the maintainers who implement and use the affected behavior. See [Repositories](../repos.md) for workspace paths and the owning project's development guide for required checks.

Use the defaults for new work. For a necessary exception, name the affected path, the constraint and the check that protects it. Revisit it when that constraint changes. Preserve working interfaces when improving existing code; do not turn an unrelated change into a rewrite.

## Tests

- Add or expand tests only to protect important behavior or prevent a concrete repeat bug.
- Before writing a test, have a second reviewer assess what it would catch beyond existing checks or a focused manual check. For agent-assisted work, use a separate agent for this review.
- Reject tests that merely repeat implementation, configuration, file layout, or documentation, and tests added only for coverage.
- Use small synthetic fixtures. For imported data, record its source and how to refresh it. Keep fixture updates distinct from changes to the logic being checked.
- Do not add automated frontend tests. Preserve required checks already in CI. Validate the frontend with linting, type checks, production builds, and manual browser checks.
