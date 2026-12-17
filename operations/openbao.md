# OpenBao operations

Use the standalone `stack-setup` CLI for OpenBao setup and reconciliation. Use `bootstrap` for a new installation or a matching interrupted bootstrap. Use `reconcile` after bootstrap has completed.

## Sources and artifacts

1. Read the [Base release manifest](https://github.com/neurwerk/k8s_stack_base/blob/main/release/manifest.yaml) at the selected release. Check the required `stack-setup` version and Tooling source revision for every selected package. Updating the Tooling image does not update the workstation CLI.
2. Use the reviewed Tooling checkout at that revision. Verify that the exact published packages and hashes required by the CLI lockfile are available. A source check alone does not establish artifact availability. Never substitute a local build or regenerate the lockfile during setup.
3. Confirm the approved Kubernetes context and client identity. Stage the selected configuration and OpenBao release. Arrange [recovery custody](recovery-custody.md#storage) before making changes.

## Preflight

Run from the selected **client checkout**. Set `SETUP_PROJECT` to the absolute path of `cli_tools/openbao_stack_setup` in the pinned Tooling checkout. Set `CONTEXT` and `CLIENT` to the approved context and client identity.

```sh
uv run --project "$SETUP_PROJECT" --frozen stack-setup preflight \
  --context "$CONTEXT" --client "$CLIENT"
```

The CLI [locates the client checkout](https://github.com/neurwerk/k8s_stack_tooling/blob/main/cli_tools/openbao_stack_setup/src/openbao_stack_setup/selection.py) from the working directory. It reads the staged selection, acquires the pinned sources and checks that they match. `--project` selects the CLI project while keeping the client checkout as the working directory.

Preflight checks identity, required resources and certificates, and the configured Kubernetes API endpoint against ready nodes and API endpoints. Verify Kubernetes Secret encryption at rest separately on every control-plane server.

## Bootstrap and resume

Confirm that the target is new before starting bootstrap. For an interrupted run, resume only when the target identity and recorded setup state agree. If the installation is already initialized and its state is unclear, stop and request a recovery review.

## Reconcile an existing installation

Review the staged changes and selected integrations before reconciliation. The CLI confirmation checks the target identity. It does not grant approval or establish custody.

Use `stack-setup secret set --help` from the selected CLI to check supported updates. Updates can span multiple writes. After a failure, establish which changes took effect before retrying with the same approved inputs.

## Verify delivery

`stack-setup status` reports initialization and custody state. Check `SecretStore` and `ExternalSecret` readiness, target Secret metadata and the consuming application's behavior separately. A successful write does not prove that the application has loaded the change. Keep values out of commands, logs and change records.
