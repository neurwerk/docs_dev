# Developer tools

## Check a change

Start in the [repository](repos.md) you changed. Its development guide lists the checks and their working directories. Use `.tool-versions` where provided to find the project’s tool versions.

- **[Base](https://github.com/neurwerk/k8s_stack_base/blob/main/docs/development/README.md) and [example client](https://github.com/neurwerk/k8s_stack_client_example_com/blob/main/docs/development/README.md):** Run `make help` at the repository root to list targets. With the project tools installed, run `make check`, or `mise exec -- make check` when using mise.
- **[Tooling](https://github.com/neurwerk/k8s_stack_tooling/blob/main/docs/development/README.md):** From the Tooling root, preview affected tests with `python3 -IBS scripts/test.py --list`, then omit `--list` to run them. Follow the development guide for lint, type and build checks in the affected projects.

## Find a workstation command

Choose a row and run its help command from the listed directory in a [Tooling checkout](https://github.com/neurwerk/k8s_stack_tooling). These examples display usage without selecting a cluster or an installation.

| Task | Directory | Show help |
| --- | --- | --- |
| [Filter Kubernetes logs](https://github.com/neurwerk/k8s_stack_tooling/blob/main/cli_tools/opensearch_logs/src/opensearch_logs/main.py) | `cli_tools/opensearch_logs/` | `uv run --frozen opensearch-logs --help` |
| [Check monitoring email controls](https://github.com/neurwerk/k8s_stack_tooling/blob/main/docs/operations/README.md) | `cli_tools/monitoring_email/` | `uv run --frozen monitoring-email --help` |
| [Review capture controls](operations/request-capture.md) | `cli_tools/request_capture/` | `uv run --frozen capture --help` |
| [Review encrypted backup options](https://github.com/neurwerk/k8s_stack_tooling/blob/main/cli_tools/stack_backup/README.md) | `cli_tools/stack_backup/` | `uv run --frozen stack-backup --help` |
| [Inspect maintenance mode](https://github.com/neurwerk/k8s_stack_tooling/blob/main/cli_tools/maintenance/README.md) | `cli_tools/maintenance/` | `uv run --frozen maintenance --help` |
| [Check network connectivity](https://github.com/neurwerk/k8s_stack_tooling/blob/main/cli_tools/connection_test/connection_test.sh) | `cli_tools/connection_test/` | `bash connection_test.sh --help` |
| [Review user management options](https://github.com/neurwerk/k8s_stack_tooling/blob/main/cli_tools/keycloak_users/README.md) | `cli_tools/keycloak_users/` | `uv run --frozen keycloak-users --help` |
| [Explore platform release commands](https://github.com/neurwerk/k8s_stack_tooling/blob/main/cli_tools/platform_release/README.md) | `cli_tools/platform_release/` | `uv run --frozen platform-release --help` |
| [Explore setup commands](operations/openbao.md#preflight) | `cli_tools/openbao_stack_setup/` | `uv run --frozen stack-setup --help` |

Use the Tooling project directory for `stack-setup --help`. Run source verification from the selected client checkout as described in [OpenBao operations](operations/openbao.md#preflight).

The [Tooling operations guide](https://github.com/neurwerk/k8s_stack_tooling/blob/main/docs/operations/README.md) lists more workstation tools and explains which commands run in the operations image.

## Maintenance scopes

The maintenance CLI reads approved scopes from the `maintenance-runtime` ConfigMap in the `maintenance` namespace. An entry in a local inventory does not authorize a scope. Check the [runtime template](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/maintenance/templates/runtime-config.yaml) and verify the intended scope before a change. The default is global.
