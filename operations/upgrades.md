# Platform upgrades

Start with the exact current revision and the intended destination. Read `release/manifest.yaml`, `CHANGELOG.md` and the migration notes **at the verified destination tag**. The [Base release guide](https://github.com/neurwerk/k8s_stack_base/blob/main/docs/releases/README.md) and [manifest schema](https://github.com/neurwerk/k8s_stack_base/blob/main/release/manifest.schema.json) explain where to look. A moving branch cannot establish compatibility for a past release.

## Check compatibility

| Starting point | What to verify |
| --- | --- |
| Stable release | Select a newer exact tag. Current manifests require `compatibility.stableUpgrade: supported`. For a supported legacy manifest, `compatibility.upgradesFrom` must contain the exact current tag. |
| Alpha revision | Resolve the running source to a commit and reconcile that exact revision first. The destination must list it in `compatibility.upgradesFromAlphaRevisions`. Record it in `platform.neurwerk.com/promoted-from-alpha`. |
| New installation | Confirm that the destination is empty or a deliberate replacement. A `fresh-install-only` destination is unsuitable for an in-place upgrade. Selecting `fresh-install` does not clear or inspect existing state. |

Read the notes for every intervening release, including changes to optional packages you use. Check the source revision, required setup tools, migration order and recovery path against the manifest. Stop if the notes conflict with the manifest or a required transition is missing.

## Prepare adoption

1. Inventory the selected packages, values, image pins, controllers, persistent data and external dependencies. Compare them with the destination requirements. Check [setup sources and artifacts](openbao.md#sources-and-artifacts) for packages that require setup.
2. Verify independent backups for the affected data, including databases, application files, object storage and configuration needed for recovery. A replica on the same storage is not an independent backup.
3. Plan the order of configuration, controller, storage and application changes. Follow the [bootstrap order](../conventions/deployment.md#bootstrap-order) where a new component is required. Preserve existing identities, data and ownership unless the migration explicitly changes them.
4. Run the release and consumer compatibility checks for the exact revisions. Include dependency and installation health checks. Record how to confirm that existing data is readable after the change.

### Add-on ownership handoff

When resources move from one release to another, use a maintenance window if both owners cannot run safely together. Before removing the old definitions, identify which Helm release owns each object and which Flux inventory can prune it. Protect adopted resources from deletion by either owner.

Keep resource names, keys, persistent volumes and application versions stable during the handoff. Check the deployed Helm controller's behavior for upgrades and uninstalls. A `helm.sh/resource-policy: keep` annotation alone does not transfer ownership or prevent Flux pruning. Verify the new owner and delivery path before retiring the old one.

## Select the release

In the consumer's `platform-source.yaml`, select one exact `spec.ref.tag`. Set `spec.verify.mode` to `Tag` and use the configured release-verification reference. The annotation `platform.neurwerk.com/adoption-target` must equal the tag. Set `platform.neurwerk.com/adoption-mode` to `upgrade` or `fresh-install` as appropriate.

The [Base compatibility checker](https://github.com/neurwerk/k8s_stack_base/blob/main/scripts/check_platform_compatibility.py) reads specific source and bootstrap paths. Check the paths in the selected version before running it against a different repository layout. Confirm that it compared the intended previous and proposed revisions. A passing source check cannot verify backups, workload readiness or the contents of a volume.

## Publication and signing

Operators publishing Base should follow the [platform release CLI guide](https://github.com/neurwerk/k8s_stack_tooling/blob/main/cli_tools/platform_release/README.md). From a clean Base checkout at the reviewed commit, run `make check` and `make release-check` before signing. Verify the signed annotated tag and run `make release-check TAG=<exact-tag>` with the actual tag substituted.

The CLI can initiate publication as part of signing. Review the exact tag and commit before starting. The [tag workflow](https://github.com/neurwerk/k8s_stack_base/blob/main/.github/workflows/release.yaml) verifies the signed release, then the [publication workflow](https://github.com/neurwerk/k8s_stack_base/blob/main/.github/workflows/publish-release.yaml) publishes the verified result. Check the resulting release and artifacts before adoption. Inspect partial results before retrying; never replace a published tag.

## Recovery

Use the destination manifest's `compatibility.recovery` value and the affected component's recovery instructions.

| Recovery path | Action |
| --- | --- |
| `configuration-revert` | Restore compatible configuration while keeping the adopted platform version. |
| `forward-fix` | Apply a compatible correction to the adopted version. |
| `component-native-restore` | Restore an independent backup with the component's supported tooling. |
| `replacement-restore` | Restore into a separate installation in the documented dependency order. |

A Git revert or Helm rollback cannot undo a database migration, storage change or external side effect. If the recovery path is unclear, stop before changing persistent state. Identify the last known good data, the affected components and the supported recovery procedure.

## After deployment

Use a verified Kubernetes context. These read-only checks show whether Flux fetched the intended revision, applied it and completed the Helm releases. Set `CONTEXT` to the selected context before running them.

```sh
flux --context "$CONTEXT" get sources git --all-namespaces
flux --context "$CONTEXT" get kustomizations --all-namespaces
flux --context "$CONTEXT" get helmreleases --all-namespaces
kubectl --context "$CONTEXT" get events --all-namespaces --field-selector type=Warning
```

Compare the fetched and applied revisions with the selected tag and commit. Investigate pending dependencies, failed Jobs, repeated restarts and new warning events. Check affected applications, data readability, [monitoring targets](prometheus-monitoring.md#verify-the-result) and [reporting delivery](reporting.md#upgrade-checks). Review relevant logs without exporting their contents. Record the observed revision and channel, along with any unresolved failures.
