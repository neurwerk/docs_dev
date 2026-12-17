# Architecture

The platform connects applications to models and tools through AgentGateway. The [Base release manifest](https://github.com/neurwerk/k8s_stack_base/blob/main/release/manifest.yaml) lists default, optional and excluded packages and their prerequisites. Check the selected release and client configuration to see which services and routes are enabled.

## Main components

| Component | Responsibility |
| --- | --- |
| Traefik and AgentGateway | Traefik routes incoming traffic. AgentGateway checks callers and permissions, selects approved destinations and applies processing rules. One catalog defines model API routes, inspected proxy routes and the gateway views in Studio. |
| Keycloak and API Key Bridge | Keycloak manages identities, groups and roles. The bridge issues personal API keys and checks personal and managed keys against their grants and the permissions of the account they represent. |
| [Studio](https://github.com/neurwerk/k8s_stack_studio/blob/main/docs/architecture/README.md) | Provides the dashboard and API for key management, gateway visibility, policy tools and Model Context Protocol (MCP) setup. Studio reads the gateway catalog but does not change routing. |
| [extProc](https://github.com/neurwerk/k8s_stack_agentgateway_extproc/blob/main/docs/architecture/README.md) and PII Engine | extProc extracts supported fields and applies the results. PII Engine detects personally identifiable information (PII), evaluates policy and anonymizes text. |
| ContextForge | Manages MCP tools and personal provider connections. When Studio manages MCP setup, the charts declare integrations and Studio stores tool selections and publication state in PostgreSQL. |
| Storage | PostgreSQL holds identity and application data. The Operations DocumentDB instance supports one product. A second product that needs Mongo-compatible storage requires a separate instance. Rook/Ceph provides persistent volumes and S3-compatible object storage. |
| Observability | Prometheus collects metrics, Grafana displays dashboards, Fluent Bit sends logs to OpenSearch and Langfuse records AI traces. Trace content settings are separate from PII processing. |

## Request flows

- **Model API:** AgentGateway authorizes the caller and model, applies the configured processing and routes to a provider or local model. For text processing, extProc sends selected text to PII Engine over mutual TLS, without provider credentials. It can restore reversible replacements in eligible response fields using only the current request's mappings. Restoration does not scan newly generated text for PII.
- **Inspected proxy:** Traefik passes the TLS connection to AgentGateway. The proxy inspects supported requests to approved destinations. Clients must trust both the proxy endpoint and the separate inspection authority.
- **MCP:** AgentGateway checks the caller's grants and applies configured processing. Managed integrations use ContextForge to reach upstream tools. Other configured MCP routes can reach their server directly.
- **Policy tools:** Studio authorizes the user's action before calling PII Engine. The two services verify each other's certificates.

Gateway checks apply only to traffic that passes through it. See [Authentication](authentication.md) for client credentials, service identities and required grants.

## Secrets, trust, and deployment

OpenBao holds most application secrets. External Secrets copies approved fields into Kubernetes Secrets. cert-manager manages certificates and trust-manager distributes trusted authorities. The proxy's TLS certificate and the authority that signs inspection certificates use separate keys. Studio publishes only the public inspection roots.

Base and add-ons supply deployment packages. Clients select sources, configure products and declare Flux dependencies. Package selection alone does not establish readiness. For example, the inspection root must be published and trusted before clients use the proxy.

## Add-on ownership

- **Base** provides shared services, reusable provisioning charts and platform release metadata.
- **Each add-on** defines its product, charts, native integrations and commands. It owns one tooling package and image.
- **Clients** choose sources and settings, approve requested access and define deployment order.

Shared setup checks the selected definitions and their sources before privileged work. It handles credential creation and policy changes. Product commands receive only the access approved for their tasks, never OpenBao root authority. See [Add-on identity approval](authentication.md#add-on-identity-approval).

## Related guides

- [Repositories](../repos.md) and [add-on conventions](../conventions/addons.md) explain where changes belong.
- [Deployment](../conventions/deployment.md) covers settings, dependencies and readiness.
- [Base architecture](https://github.com/neurwerk/k8s_stack_base/blob/main/docs/architecture/README.md) describes how the release packages fit together.
