# Request capture

Use temporary capture only when ordinary diagnostics cannot explain a reproducible failure. Treat captured data as sensitive.

## Triage first

Establish the time window, affected component and observed outcome. Compare application errors, gateway decisions and aggregate metrics. Determine whether the request reached the component under investigation. A failure earlier in the request path can leave no record there.

In the reviewed Tooling checkout, run `uv run --frozen capture diagnostics --help` from `cli_tools/request_capture/` for the counter-only options. The [Tooling operations guide](https://github.com/neurwerk/k8s_stack_tooling/blob/main/docs/operations/README.md#select-the-execution-environment) lists session controls and the separate login reader.

## Decide whether to capture

The [gateway processor chart](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/agentgateway-extproc/values.yaml) defaults `ingressDebug.requestCapture.enabled` to `false`. Debug logging and a capture session are separate controls.

Before starting, agree on the minimum scope, authorized readers, expiry and disposal deadline. Confirm the selected release supports the session and that the operator can stop it. Use the shortest approved window and confirm readiness before reproducing the failure.

## Close and verify

Stop collection as soon as the diagnostic question is answered. Verify that capture is disabled and temporary access has ended, including after a failed or interrupted session. Expiry stops collection; it does not prove that all copies have been removed.

Keep any approved output in restricted storage and account for its deletion. Share a sanitized description of the finding, not the captured data. Record the outcome and cleanup status. If cleanup cannot be confirmed, notify the responsible operator before starting another session.
