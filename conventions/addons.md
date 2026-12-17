# Add-ons

Each add-on owns its product definitions, charts, native integrations, thin tooling package, and tooling image. Shared Tooling provides stable public helpers for reusable work; Base provides shared services and reusable provisioning charts. See [Architecture](../architecture/README.md#add-on-ownership).

Human-readable release titles distinguish the Neurwerk integration package and its tooling from the upstream application. Follow the [add-on release title rule](../operations/image-releases.md#add-on-release-titles); report upstream versions separately without renaming machine-readable artifacts or existing tags.

## Definitions and selection

`release/manifest.yaml` is authored product input. Base's file of the same name is a generated inventory. For an add-on, declare product identity, packages, reviewed prerequisites, resource ownership, setup needs, image consumers, deployment dependencies and retention. Keep exact supported Base and Tooling revisions in release metadata. Use one supported format and one shared parser for validation and setup; reject older definitions without compatibility adapters or fallback paths.

Use `charts/<product>`, `releases/namespaces/<product>`, and `releases/<product>`. Trace each declared package through its index to the [templates](templates.md) it selects. A directory alone does not place a chart in a release.

Keep deployment simple. Do not create a separate release stage for each responsibility by default. Split stages only when they need separate selection, lifecycle management, or readiness ordering. Keep dependencies explicit and wait for prerequisites the consumer actually needs.

[Clients](clients.md) select sources, set features, approve access and order deployment. Require only the inputs a product uses; a minimal add-on need not have a hostname, database, or browser identity.

Reuse Base's provisioning and access charts. Add-ons declare product roles, databases, Secret delivery, and certificate needs; clients approve access. Privileged credential preparation stays in shared setup. Product code never receives OpenBao root authority.

Deliver private values directly from OpenBao through External Secrets Operator (ESO) into the final Kubernetes Secrets consumed by workloads. Helm receives nonsecret Secret names and key references, not secret contents in values or rendered templates. Gate consumers on delivery readiness as described in [bootstrap order](deployment.md#bootstrap-order).

## Product tooling

Use the [uniform tooling layout](structure.md#add-on-tooling-layout). Product commands validate product inputs, call shared helpers, and apply native transformations. Reuse shared parsing, HTTP, retries, logging, database and identity operations, Job handling, and payload staging. Add reusable behavior to shared Tooling rather than copying it into each add-on. Prefer declarative setup definitions where shared setup already performs the operation.

Build one tooling image per add-on from its `tooling/` directory. Install one locked Python environment on a pinned Python base, including an exact versioned `k8s-stack-tooling` package with locked artifact hashes. Import its supported public API. Builds do not depend on sibling checkouts. Install tooling dependencies at build time, never in the running Pod.

Keep native operational payloads as Python package resources. Shared helpers stage declared resources to a writable volume; the pinned application image executes them when they need application dependencies. Declare both staging and native execution images. Keep application behavior and health probes with the application.

Use non-root execution and support a read-only runtime. Jobs select installed commands explicitly; product commands use product-prefixed names. Images contain no credentials or private client settings. Follow [Image releases](../operations/image-releases.md) for publication, visibility, and exact consumer pins.

## Checks and operations

Expose root Make targets `tooling-check`, `tooling-build`, and `check`; `check` includes `tooling-check`. Product tests protect native behavior and use of public helpers, rather than retesting shared engines.

Validate every selected add-on and the actual selected Base revision, including resource ownership, prerequisites, deployment order, and all image consumers. Candidate checks accept reviewed working sources; installable checks require exact published sources and artifacts. Passing candidate checks does not establish release availability.

Check the [client declarations](clients.md#separate-declarations-from-output) for product selection and access. Confirm the [approved maintenance scope](../tools.md#maintenance-scopes) before a planned outage. Follow [Image releases](../operations/image-releases.md) for publication.

Retain databases, volumes, and credentials by default. Workload removal is separate from approved data deletion.
