# Deployment

Follow [Structure and naming](structure.md) for paths, ownership, and resource names.

## Configuration

- Charts provide safe, reusable defaults; release definitions provide platform settings; clients provide environment settings and product overrides. Keep each setting with its owner.
- Group shared settings by product. Follow [Helm templates](templates.md) for defaults, schemas and release checks, and [Client configuration](clients.md) for overrides and generated inputs.
- Order ordinary `valuesFrom` entries from defaults to shared client settings to product overrides. Later entries win; inline `spec.values` override them. A reference using `targetPath` can override inline values. Keep enforced platform settings distinct from overridable defaults.
- Use ConfigMaps for settings and Secrets for private values. OpenBao stores most application secrets; External Secrets delivers approved fields; controllers own their scoped Secrets. Disabled features create none of their own trust or secret resources.

## Helm charts

- Follow the [template boundaries](templates.md#put-each-decision-in-one-place). Namespace definitions belong to the namespace stage. Let the release set the namespace for ordinary resources. For a cross-namespace resource, name the destination, producer and consumer.
- Pin exact dependency versions in `Chart.yaml` instead of [Helm's suggested patch ranges](https://helm.sh/docs/chart_best_practices/dependencies/) so a refresh cannot silently select a different release. Use trusted HTTPS or OCI sources. Gate optional dependencies with an explicit condition such as `cache.enabled` or a shared tag for one feature.
- Commit `Chart.lock` and dependency archives together. Verify that declarations, locks and archive contents agree; validation must not update dependencies.
- Use semantic versions for charts. Bump the chart version when packaged content changes; `appVersion` identifies the application version.
- Check the [rendered resources](templates.md#checks) and the release composition with representative settings. Any additional tests must meet the [testing rules](README.md#tests).

## Custom resource definitions

Give each cluster-wide [custom resource definition (CRD)](https://helm.sh/docs/chart_best_practices/custom_resource_definitions/) one owner for installation and upgrades. Keep declarations untemplated in `crds/` or a separately managed package. Wait for registration and the required controller before deploying consumers.

For definitions in `crds/`, choose the [Flux policy](https://fluxcd.io/flux/components/helm/helmreleases/#controlling-the-lifecycle-of-custom-resource-definitions) explicitly for both `spec.install.crds` and `spec.upgrade.crds`. Use `Skip` when another owner manages them, `Create` to install missing definitions only, or `CreateReplace` for reviewed updates. Check existing resources, stored versions and controller compatibility before replacement. Treat deletion as a separate decision.

## Flux

- Clients select sources and define deployment order. For stable production releases use exact, reviewed, signed tags with signature verification. Pin optional product sources to immutable revisions; private sources use separate read-only credentials.
- Flux source objects are authoritative for source URLs and revision pins. Client add-on selection references those sources rather than maintaining another pin list. Verify every selected source revision and its actual manifest and Base interfaces; a compatible version declaration alone is insufficient.
- Declare each resource in one Helm release or Flux Kustomization. Keep dependencies free of cycles.
- Gate consumers on ready prerequisites using `wait` or explicit health checks. Explicitly check generated Secrets or the readiness of the resources that create them.
- Keep `valuesFrom` ConfigMaps and Secrets in the HelmRelease namespace. Use stable names for generated values ConfigMaps. Ensure configuration changes trigger reconciliation and, where needed, application reload or restart.
- Prune ordinary Git-owned resources. For retained data, coordinate Flux deletion, Helm uninstall, namespace deletion, and PVC/PV retention. Set retention deliberately for each product; protecting one layer does not protect the others.

### Bootstrap order

1. Stage the sources, stack identity, client settings and setup prerequisites required by the selected release. Keep this stage independent of credentials that setup has yet to prepare.
2. Create delivery objects without waiting for their future Secret contents. Follow the [setup procedure](../operations/openbao.md) for credential preparation.
3. Gate downstream consumers on their actual prerequisites: credential delivery, database provisioning, groups and identity mappings, gateway grants and registration, certificates, and application settings. Use explicit readiness checks and keep the hand-written Flux order free of cycles.

## Workloads

- Use dedicated ServiceAccounts and narrowly scoped permissions for Kubernetes API access. Disable token mounting otherwise. Run as non-root, disable privilege escalation, drop capabilities, and use `RuntimeDefault` seccomp; document required exceptions.
- When identity and permissions are independently configurable, separate [RBAC and ServiceAccount settings](https://helm.sh/docs/chart_best_practices/rbac/): `rbac.create` controls roles and bindings; `serviceAccount.create` and `serviceAccount.name` select the account. If reusing an account for API access, require its name and verify the binding targets it.
- Make resource requests and limits configurable. Use realistic requests and workload-appropriate limits. Readiness controls traffic, startup probes allow initialization, and liveness detects failures that a restart can repair.
- Bound startup prerequisite checks. Make configuration Jobs safe to retry, give them deadlines, and verify their results before reporting success. Release timeouts must allow those Jobs to finish.
- For native commands, distinguish the package that supplies the files from the runtime that executes them. Add-ons follow the [product tooling rules](addons.md#product-tooling).
- Declare every image consumer, including staging containers, native execution containers, hooks and init containers. [Helm recommends a fixed tag or digest](https://helm.sh/docs/chart_best_practices/pods/). For reproducible releases, pin each image independently with both a full version tag and a verified digest. Prefer `IfNotPresent` unless the deployment requires another pull policy. Check effective values and overrides against the declared artifacts.
- Keep internal Services private. Put NetworkPolicies with their workloads and restrict peers and ports to required traffic. Verify TLS certificate trust and identity.
- Use PVCs for durable state. Define retention for scale-down, workload deletion, and claim deletion; keep storage topology in client settings.
