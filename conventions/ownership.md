# Ownership and reuse

Give each decision one source. Start with the behavior that needs to change. The repository that displays a setting or deploys a service may not own its meaning.

## Choose the owner

Use the [repository map](../repos.md) to locate a checkout. Its maintainers own the work in the middle column. The last column shows where to take a related change.

| Repository | Change here | Who handles the rest? |
| --- | --- | --- |
| [Base](https://github.com/neurwerk/k8s_stack_base) | Shared charts, gateway bindings, identity and database provisioning in `charts/`. Compose packages in `releases/`, define compatibility in `release/config.yaml` and generate `release/manifest.yaml`. | Components publish application images. Tooling implements reusable commands. Clients select releases and order deployment. |
| [Tooling](https://github.com/neurwerk/k8s_stack_tooling) | `stack-setup`, workstation CLIs, shared add-on validation, retries, file staging, the Python package and operations image. | Base and add-ons choose how Jobs run. Add-ons own product-specific commands. |
| [Studio](https://github.com/neurwerk/k8s_stack_studio) | Dashboard, management API, server-side access checks, MCP setup state and usage accounting in `apps/web`, `apps/api` and `apps/collector`. | Base defines gateway routes. The Bridge issues keys. PII Engine decides policy. |
| [AgentGateway extProc](https://github.com/neurwerk/k8s_stack_agentgateway_extproc) | Parse provider requests in `packages/request_segments/`, call PII Engine and restore eligible response text within the same request. | Base configures routing. PII Engine and Studio consume parser snapshots. |
| [PII Engine](https://github.com/neurwerk/k8s_stack_pii_engine) | Detection, policy evaluation, anonymization, analysis limits and model synchronization. | extProc adapts traffic and restores text. Studio previews policy. Base deploys the service and model sync Job. |
| [Keycloak API Key Bridge](https://github.com/neurwerk/k8s_stack_keycloak_api_key_bridge) | Issue and revoke personal keys, validate personal and managed keys and maintain the key database schema. Allow only permissions granted to both the key and its user or service account. | Keycloak supplies identities and roles. Studio manages keys through the API. Base configures gateway integration. |
| [Keycloak Theme](https://github.com/neurwerk/k8s_stack_keycloak_theme) | Login and email presentation in `theme/neurwerk/` and the themed Keycloak image. | Keycloak runs authentication. Base selects the image, configures realms and mounts deployment branding. |
| [Dependency-Track](https://github.com/neurwerk/k8s_stack_addon_dependency_track) | Bootstrap the product, run scanners, map targets to projects and import software inventories. | Clients choose collection targets. Upstream projects supply the scanners, API and web application. |
| [Dify](https://github.com/neurwerk/k8s_stack_addon_dify) | API and web patches for sign-in and workspaces, provider setup, model synchronization and application image builds. | Base supplies gateway and identity provisioning. Shared Tooling handles reusable Job operations. |
| [Forgejo](https://github.com/neurwerk/k8s_stack_addon_forgejo) | Server startup, migration and bootstrap commands, certificate approval and storage settings. | Upstream supplies the server and administration CLI. Base provisions the database and identity. |
| [LibreChat](https://github.com/neurwerk/k8s_stack_addon_librechat) | Chat interface patches, application image, endpoint and speech settings and native role updates. | Base supplies shared gateway and database services. Tooling stages the files that LibreChat executes. |
| [Open WebUI](https://github.com/neurwerk/k8s_stack_addon_open_webui) | Select the upstream image, configure model and tool connections and validate the product definition. | Upstream owns application behavior. Base defines routes. Clients approve access. |
| [Pipecat](https://github.com/neurwerk/k8s_stack_addon_pipecat) | Voice runtime, session handling, bot bundle format, release channels and the bundled example chatbot. | App maintainers publish bot bundles separately from the runtime. Clients choose each bot's bundle or channel. |
| [Recorder](https://github.com/neurwerk/k8s_stack_addon_recorder) | Desktop recording, playback, transcription, installers, discovery settings and optional downloads. | Base supplies identity and gateway services. Clients approve sign-in origins and access. |
| [Example client](https://github.com/neurwerk/k8s_stack_client_example_com) | Synthetic settings in `config/`, product overrides, access approvals, source pins and Flux stage order in `clusters/`. | Base and add-ons own reusable defaults. Tooling generates the setup selection from approved inputs. |
| [Developer guides](../README.md) | Cross-project architecture, engineering conventions and operating procedures. | Product maintainers document and verify the commands and behavior they ship. |

Application owners maintain their APIs, domain rules and database migrations. Each [add-on](addons.md) also owns its charts, release manifest, product commands and tooling image. Keep [shared engineering rules](README.md) here and product-specific decisions with their owner.

For example, change how a gateway binding produces routes in the [Base chart](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/agentgateway/README.md). To change which models one installation offers, follow its [client settings](https://github.com/neurwerk/k8s_stack_client_example_com/blob/main/infrastructure/networking/agentgateway/kustomization.yaml). Studio displays the published catalog. A second provider list in Studio would give reviewers two places to check for the same decision.

## Decide what to share

1. Start with direct code. A few similar lines are fine when the rules can change independently. If a shared helper needs a switch for each caller, keep the differences local.
2. Share a rule when callers must accept the same inputs, fail in the same way and change together. Try a local function or data definition first. Use a versioned package, command or data format only when independent builds need to share it. Keep the rule with its owner.
3. Keep checks at independent [security boundaries](security.md). A chart can reject an invalid timeout before deployment; a service must still reject it when started directly. Use the same valid and invalid examples to check agreement.

## Track copies and generated files

Name the source, revision, refresh method and expected differences beside a snapshot. Change the source first. Refresh the copy and locks together, compare the result and check how the consumer uses it. For a delayed update, name the supported revision and the condition for catching up.

For example, edit request parsing in extProc's `packages/request_segments/`. Refresh the copies used by Studio and PII Engine from that source. Keep a caller's own request-size limit separate from the parser's reconstruction rules.

## Change an interface

Ask the implementing maintainer to review meaning and failure behavior. Ask affected consumers to review compatibility, including omitted fields, older data and rollback. File-review assignments help find people; they do not decide who owns the behavior.

Publish a compatible producer first, verify the artifact, update consumer pins and check the effective result before retiring the old path. For a coordinated cutover, follow the [upgrade and ownership handoff rules](../operations/upgrades.md). Publication, client adoption and reconciliation are separate decisions.
