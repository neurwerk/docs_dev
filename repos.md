# Repositories

Use [ownership and reuse](conventions/ownership.md#choose-the-owner) to decide where to make a change. For example, change how Studio displays a setting in Studio, how the platform deploys Studio in Base, and which setting an installation uses in its own configuration.

## Workspace layout

Each repository is independent. The paths below show a suggested layout under one workspace directory. Clone only the repositories you need. `addons/` and `clients/` group checkouts; run Git and build commands inside the relevant checkout.

| Repository | Checkout path |
| --- | --- |
| [Base](https://github.com/neurwerk/k8s_stack_base) | `base/` |
| [Tooling](https://github.com/neurwerk/k8s_stack_tooling) | `tooling/` |
| [Studio](https://github.com/neurwerk/k8s_stack_studio) | `studio/` |
| [AgentGateway extProc](https://github.com/neurwerk/k8s_stack_agentgateway_extproc) | `agentgateway_extproc/` |
| [PII Engine](https://github.com/neurwerk/k8s_stack_pii_engine) | `pii_engine/` |
| [Keycloak API Key Bridge](https://github.com/neurwerk/k8s_stack_keycloak_api_key_bridge) | `keycloak_api_key_bridge/` |
| [Keycloak Theme](https://github.com/neurwerk/k8s_stack_keycloak_theme) | `keycloak_theme/` |
| [Dependency-Track](https://github.com/neurwerk/k8s_stack_addon_dependency_track) | `addons/addon_dependency_track/` |
| [Dify](https://github.com/neurwerk/k8s_stack_addon_dify) | `addons/addon_dify/` |
| [Forgejo](https://github.com/neurwerk/k8s_stack_addon_forgejo) | `addons/addon_forgejo/` |
| [LibreChat](https://github.com/neurwerk/k8s_stack_addon_librechat) | `addons/addon_librechat/` |
| [Open WebUI](https://github.com/neurwerk/k8s_stack_addon_open_webui) | `addons/addon_open_webui/` |
| [Pipecat](https://github.com/neurwerk/k8s_stack_addon_pipecat) | `addons/addon_pipecat/` |
| [Recorder](https://github.com/neurwerk/k8s_stack_addon_recorder) | `addons/addon_recorder/` |
| [Example client](https://github.com/neurwerk/k8s_stack_client_example_com) | `clients/client_example_com/` |
| [Developer guides](https://github.com/neurwerk/docs_dev) | `docs_dev/` |

## Trace a deployment change

1. In [Base](https://github.com/neurwerk/k8s_stack_base/blob/main/docs/architecture/README.md), start with `charts/` for reusable defaults and `releases/` for deployment settings. Edit `release/config.yaml` for release inputs; `release/manifest.yaml` is generated.
2. For an add-on, start with its own `release/manifest.yaml` to find the packages it supplies.
3. In the [example client](https://github.com/neurwerk/k8s_stack_client_example_com/blob/main/docs/architecture/README.md), follow the source and path in `clusters/` to the settings under `apps/` or `infrastructure/`. Shared settings live in `config/client.yaml`.

Follow the [Studio time zone example](README.md#example-trace-a-studio-setting) for a complete trace. See [developer tools](tools.md) for local checks.
