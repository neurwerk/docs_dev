# Image releases

Start in the [repository that owns the image](../repos.md). Read its build workflow, version files and image consumers together. A merge, a published package, a chart pin and a running workload are four different milestones. Record which one you verified.

## CI and tooling maintenance

Use the repository's [pinned tools and check command](../tools.md) locally and in CI. When changing how CI installs tools, compare the old and new runtime versions, lockfiles, build context, checks and output artifacts. A change to the build environment can change an image even when the application source is identical.

## Add-on release titles

Use these titles for GitHub releases:

| Published artifact | Title |
| --- | --- |
| Integration package | `<Product> Neurwerk add-on vX.Y.Z` |
| Product tooling | `<Product> Neurwerk add-on tooling vX.Y.Z` |

For example, `LibreChat Neurwerk add-on v1.2.3` describes the integration package. List the upstream application version and pinned image separately in the notes. Changing a title does not require renaming tags, packages or images.

## Prepare and publish

1. Identify the reviewed commit and the artifact being released. Check that the source version, lockfiles, build inputs and proposed tag agree. Run the repository's checks, including `make check` where provided.
2. Read the workflow trigger **before** creating a tag. Use the owning project's version scheme. Never move a published tag or overwrite a released version.
3. Publish dependencies first. Each [add-on's tooling](../conventions/addons.md#product-tooling) uses its own build and image. Verify the exact shared package it consumes, then check any separate application or execution images.
4. Wait for publication to finish. Record the source commit, version, image digest and release artifacts. If a job fails partway through, inspect what already exists before retrying.

The current workflows use different triggers:

| Artifact | Trigger and source |
| --- | --- |
| Shared Tooling image | [`v*` tag](https://github.com/neurwerk/k8s_stack_tooling/blob/main/.github/workflows/build-push.yaml) |
| Standalone setup CLI | [`stack-setup-v*` tag](https://github.com/neurwerk/k8s_stack_tooling/blob/main/.github/workflows/stack-setup-release.yaml) |
| Dify tooling | [`tooling-v*` tag](https://github.com/neurwerk/k8s_stack_addon_dify/blob/main/.github/workflows/tooling-build-push.yaml) |
| LibreChat tooling | [`tooling/v*` tag](https://github.com/neurwerk/k8s_stack_addon_librechat/blob/main/.github/workflows/tooling-build-push.yaml) |
| LibreChat application | [Manual workflow](https://github.com/neurwerk/k8s_stack_addon_librechat/blob/main/.github/workflows/app-build-push.yaml) |

The [shared Tooling and standalone setup releases](https://github.com/neurwerk/k8s_stack_tooling/blob/main/docs/releases.md) have separate versions and source revisions. Verify the published shared artifact and hash before releasing a dependent CLI. Updating the image does not install a new workstation CLI. Check [setup sources and artifacts](openbao.md#sources-and-artifacts) before use.

## Verify publication

Read the tag and manifest back from the registry. Check that the Git tag resolves to the reviewed commit and the versioned image resolves to the published digest. For a multi-platform image, distinguish the index digest from each platform's manifest digest. Verify every required architecture, including `linux/amd64` for the workflows above that build it.

Compare the source, revision and version labels with the release inputs. Stop if the tag, digest, platform or source differs. Pin a release version and its verified digest; avoid moving aliases such as `latest`.

## GHCR visibility and pull access

Repository visibility and package visibility are separate. Check [package access](https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility) for each artifact. For a public package, confirm that a clean, signed-out client can fetch the exact image and platform by digest before advertising it as publicly available.

## Update deployment pins

Search the consuming repository for the image name. Check chart values, init containers, Jobs, tooling containers, validation fixtures and generated release metadata. Update the version and digest together. Bump each affected chart's `version`; change `appVersion` only when the application it describes changes.

For Base, run these checks from the repository root using its [Makefile](https://github.com/neurwerk/k8s_stack_base/blob/main/Makefile):

```sh
make release-manifest
make check
make release-check
```

Inspect the generated manifest diff for unexpected package or image changes. For an add-on, update its own charts and run its own checks. Keep images referenced by supported releases available. Follow [platform upgrades](upgrades.md) to adopt a release.

## Dify

The operator builds and publishes the API and Web images using the [Dify publisher](https://github.com/neurwerk/k8s_stack_addon_dify/blob/main/deploy.sh). The tooling workflow publishes a separate artifact.

Check the pinned upstream version, source revision, archive checksum, base image digests and reviewed build changes. Verify both published images independently. In the [Dify charts](https://github.com/neurwerk/k8s_stack_addon_dify/tree/main/charts/dify), apply the API pin to `api`, `beat` and `worker`, and the Web pin to `web`. A packaging-only release keeps the upstream `appVersion`. Run `make check` from the Dify add-on root.

## Third-party images

Review upstream migration notes, configuration changes, entrypoints, runtime dependencies and controller compatibility. A successful pull establishes availability; verify the workload's startup and readiness separately.

For LibreChat, compare the [permission provisioning script](https://github.com/neurwerk/k8s_stack_addon_librechat/blob/main/tooling/src/librechat_tooling/payloads/provision-permissions.cjs) with the [permissions Job](https://github.com/neurwerk/k8s_stack_addon_librechat/blob/main/charts/librechat/app/templates/permissions.yaml) and the target application image. Check that the role and cache APIs still load, the shared cache is ready, and the script operates on the base tenant. Verify the expected user and administrator permissions in both the database and cache. A failed write or failed readback must fail the Job.
