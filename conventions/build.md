# Builds and checks

The project declares its dependencies and checks. A developer and CI should be able to run the same validation on the same inputs.

## Choose the checks

| Change | Default evidence |
| --- | --- |
| Python | For new projects use `pyproject.toml`, uv with a committed `uv.lock`, Ruff for formatting and linting, and `ty` for type checking. Preserve the configured checker in existing projects, including mypy where used. Check the installed entry point or package as well as the source. |
| Web | Use the project's locked dependencies, lint, strict type check and production build. Check the changed interaction in a browser, including keyboard use and an error state. |
| Shell or native payload | Check syntax with the target interpreter. Use ShellCheck for shell scripts where configured. Verify invocation, arguments and failure handling in the intended runtime. |
| Chart or release | Check dependencies, run Helm lint and [render representative inputs](templates.md#checks). Build the selected Kustomize roots. Use kubeconform for resource schemas and the project's configured policy checks, such as kube-linter. Inspect skipped resources and actual image consumers. |
| Documentation only | Check links, folder structure, formatting and confidentiality. Skip application builds, tests and `make check`. |

For changes beyond documentation, run the full `make check` where provided. In repositories with `.tool-versions`, run commands through `mise exec --` as described in [Tools](../tools.md). Follow the [testing rules](README.md#tests) before adding tests. A passing type check covers only its configured files; review exclusions when moving code.

## Keep build logic local

- Use the project's version declarations and lockfiles. Change declarations deliberately, regenerate locks with the owning tool and check freshness without rewriting inputs. Keep the refresh command separate from verification.
- Use short Make targets or package scripts to expose common tasks. Move branches, parsing and error handling into a typed helper beside the project. Make a failed producer fail the check, even when it emits no rows for the next step.
- Let CI select trusted inputs, supply permissions and run those tasks. Keep validation separate from publication. Review workflow triggers, working directories and the exact output being published. Never give untrusted changes publishing credentials.

## Package the runtime

Build from declared, pinned inputs. Keep the build independent of neighboring checkouts. Include the command, its resources and runtime dependencies; leave developer tools, caches, private settings and credentials out. Give the process a clear entry point and explicit writable paths.

When adapting upstream code, record the source revision, integrity check and notices. Make a patch fail if its target disappears or becomes ambiguous. Compare the patched result and exercise the native integration on upgrades. Retire a patch when upstream provides the required behavior.

## Check the handoff

A build proves that an artifact can be produced. Verify its identity and contents before a consumer changes a pin. Check the effective configuration after overrides, including hooks and init containers. Follow [Image releases](../operations/image-releases.md) for publication and [Upgrades](../operations/upgrades.md) for adoption.
