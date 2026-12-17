# Security

Start with one question: **who may do what to which resource?** Use the existing identity and permission checks at the point that performs the action. Keep the decision easy to find.

## Check access before acting

- Authenticate the caller. On the server, check the requested action on the specific resource. Derive identity from verified credentials, never from an unverified header or form field.
- Treat product selection, sign-in, administration, invocation and use of shared credentials as separate decisions. Follow [Authentication](../architecture/authentication.md) for the exact grants.
- If a required permission check fails or cannot run, stop before reading protected data, writing state or calling the provider. Distinguish a denial from an unavailable permission service. Never retry with broader credentials.
- Check external input where it enters the system. Limit sizes, validate destinations against approved choices and pass data as values rather than executable text. See [Coding](coding.md).

For example, Studio checks the user's permission before calling PII Engine. Its workload certificate identifies Studio to the Engine. It cannot grant the user permission to edit policy.

## Limit what crosses each boundary

| Boundary | Rule |
| --- | --- |
| Client to add-on | Compare requested roles, audiences and callback URLs with [client approvals](../architecture/authentication.md#add-on-identity-approval) before provisioning. A disabled feature gets no new access. |
| Gateway to provider | Send only the credential selected for the destination. Strip platform credentials. A missing override must never charge a shared account. |
| Setup to workload | Keep privileged setup in [stack-setup](../operations/openbao.md). Deliver only the required Secret fields to the consumer. Pass references through charts. Keep credentials out of Git, images and command arguments, and [recovery material](../operations/recovery-custody.md) outside the workspace. |
| Workload to cluster | Grant only the API operations, resources, network peers and ports the workload needs. Verify the peer's certificate and identity. Apply the [workload defaults](deployment.md#workloads). |
| Application to logs | Record the operation, outcome and a safe identifier. Keep credentials, private records and request bodies out of logs, traces and errors. Use synthetic examples. |
| Change to release | Keep publishing credentials away from untrusted changes. Verify the selected source and the actual [artifacts](build.md#check-the-handoff), including hooks and init containers. |

## Security exceptions

### Diagnostic request capture

Authorized operators may capture and inspect sensitive request content only through [diagnostic request capture](../operations/request-capture.md). Each session requires explicit activation, automatic expiry, credential masking, authenticated transport and encrypted storage.

Only the individually authorized reader may decrypt and inspect the sealed archive locally on a trusted workstation. Keep request content out of logs, traces, errors, search indexes, usage accounting and public reports.

## Checks

Use the smallest check that exercises the changed boundary. Compare an allowed action with the same action by a caller missing just one required grant. For example, a caller allowed to invoke a model but lacking [global-use permission](../architecture/authentication.md#permissions) must not reach the provider using shared credentials.

Check the result and the side effects: no unauthorized write, outbound call or sensitive error detail. If the change affects a required dependency, check what happens when it is unavailable. Follow the [testing rules](README.md#tests) before adding tests.
