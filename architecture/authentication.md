# Authentication

Authentication identifies the caller. Authorization decides what that caller may do. Keycloak issues tokens for users and services. Applications check their own sessions and API permissions, and AgentGateway checks access to the requested destination.

## Users and directory identities

Keycloak provides OpenID Connect (OIDC) sign-in for applications that enable it. When Active Directory federation is enabled, Keycloak checks passwords and reads account status and direct group membership over a verified, read-only LDAPS connection. Nested membership does not grant access. A local Keycloak administrator remains available for recovery.

Changes to groups or roles may take time to affect existing tokens, application sessions and cached permissions. Applications must enforce access on the server even when the interface hides an action.

## Add-on identity approval

Selecting a product grants no access. The add-on declares what it needs and the client approves the exact settings. Shared provisioning checks those approvals before creating or changing an identity:

- **Browser OIDC clients:** check callback URLs, allowed origins and logout destinations.
- **Gateway service identities:** check roles, token audiences and permission scopes separately from browser sign-in.
- **Directory mappings:** create the target groups first and reject mappings outside the approved set.

See [Add-on ownership](README.md#add-on-ownership) and [Bootstrap order](../conventions/deployment.md#bootstrap-order).

## Gateway credentials

The platform credential identifies the caller to AgentGateway. The endpoint determines which credential, if any, the upstream provider needs.

| Connection | Platform identity | Provider access |
| --- | --- | --- |
| Default model or MCP API | `Authorization` with a bearer API key or eligible Keycloak access token | The configured route supplies any shared credential. Local models may need none. |
| Override or Codex API | `Authorization-Neurwerk` with a bearer API key or eligible Keycloak access token | The client supplies the provider's native headers. Override requests never fall back to shared credentials. |
| Inspected forward proxy | `Proxy-Authorization` with Basic authentication over TLS. Use a nonempty username and the platform API key as the password. | The client handles provider sign-in. The username does not select the platform identity. |

AgentGateway removes platform credentials before forwarding requests. The proxy checks each decrypted HTTP request. Clients must send proxy credentials without waiting for a challenge on `CONNECT`.

For Keycloak tokens, the gateway checks the signature, issuer, audience, expiry, authorized client and required permissions.

The [API Key Bridge](https://github.com/neurwerk/k8s_stack_keycloak_api_key_bridge/blob/main/docs/architecture/README.md) allows only permissions granted to both the key and its account. A personal key represents its owner. A managed key represents its service account. The bridge checks personal key expiry and revocation on each validation.

By default, the bridge [caches permissions](https://github.com/neurwerk/k8s_stack_keycloak_api_key_bridge/blob/main/src/keycloak_api_key_bridge/lib/keycloak.py) for enabled accounts for 30 seconds and remembers missing or disabled accounts for 5 seconds. If Keycloak cannot be reached for a required lookup, the bridge reports that authorization is unavailable. That result does not mean the key is invalid.

### Client setup

Copy the endpoint's base URL and identity header from Studio. Append `/chat/completions` or `/responses` only for an endpoint that supports that operation. Verify the gateway's TLS certificate. For inspection, verify the published root's fingerprint with the operator before installing it separately. See [AI endpoints](https://github.com/neurwerk/k8s_stack_base/blob/main/docs/endpoints.md) and [inspection setup](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/agentgateway/inspection-pki/README.md#client-staging).

### Live acceptance helper

The [Base acceptance helper](https://github.com/neurwerk/k8s_stack_base/blob/main/tests/live/agentgateway/acceptance.py) reads cluster configuration and sends real model requests. It requires explicit approval, a Chat Completions route using global provider credentials and a temporary personal key with the required grants. Its synthetic PII check needs reversible name replacement and restoration. Revoke the key afterward. Rejection of an invalid key does not prove revocation.

## Permissions

Sign-in, administration, invocation and use of shared provider credentials are separate grants. A visible destination is not proof of access.

| Action | Required gateway permissions |
| --- | --- |
| Call a model | `llm:invoke` and `model:<id>:invoke` |
| Call an MCP server | `llm:invoke` and `mcp:<id>:invoke` |
| Invoke a configured application | `llm:invoke` and `application:<id>:invoke` |
| Use a global provider credential | `provider:<id>:global-use` in addition to the destination grants |

Each `<id>` identifies a specific resource. Wildcards are unsupported. A provider grant alone cannot authorize a model call. See [Base access groups](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/keycloak/realm-config/realm-roles/README.md).

For example, the [model API example](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/agentgateway/README.md#model-api) names the binding `example-api`, the model `example-chat` and the provider `example`. Calling it with shared credentials requires `llm:invoke`, `model:example-chat:invoke` and `provider:example:global-use`. The binding name belongs in the URL.

Protected Studio API calls require `studio-user`. Feature roles and ownership checks apply separately. For example, `gateway-admin` allows wider visibility without granting invocation. Refreshing the shared MCP tool catalog requires `mcp-admin`, the caller's invocation grants and the necessary upstream account access.

## Service and provider credentials

Services use scoped credentials or mutual TLS. Studio checks the caller's permission before using its workload certificate for a policy operation. ContextForge holds personal MCP connections and OAuth tokens. Studio tracks setup and connection status. Shared MCP keys come from OpenBao through External Secrets.

Revoking a personal platform key does not revoke a provider credential or end an OIDC session. See [Architecture](README.md#request-flows) for where each service checks a request.
