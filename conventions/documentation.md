# Documentation

## Choose the home

| What the reader needs | Where it belongs |
| --- | --- |
| Which component owns a decision or how a request flows | [Architecture](../architecture/README.md) and [ownership](ownership.md) |
| A rule that applies across repositories | [Shared conventions](README.md) |
| A procedure that crosses product boundaries | [Operations](../operations/README.md) |
| How to build, configure, test or operate one product | The owning repository's `docs/` |

Use the [repository map](../repos.md) to find the owner. For example, document how to choose between a packaged command and a chart launcher in [Helm templates](templates.md#choose-where-code-belongs). Document the command's actual arguments and checks with the project that installs it.

## Keep conventions together

Keep the engineering rules in this repository's `conventions/` directory. When adding or moving a guide, update the [index by path](README.md#guides). Link to the shared rule from product documentation instead of maintaining a second conventions folder.

In product repositories, start at `docs/README.md`. Use `architecture/` for design decisions, `development/` for local work and `operations/` for verified procedures. Create a section only when there is something to explain.

## Write and review

- Write plain English in Markdown. Use `README.md` as the overview in each documentation folder. Give topics short kebab-case filenames and match the source spelling of identifiers and paths.
- Use one title per page and name sections for what the reader needs to do. Use tables for comparisons and numbered steps when order matters. Do not wrap prose to a fixed column width.
- Explain the intended design separately from current behavior. Point to the source of changing versions, digests and command flags. Leave change history to Git.
- Give examples with synthetic values and the correct working directory. Explain the expected result and what a failed check means. Public instructions must work without access to private material.
- Link to authoritative files. Check relative links and heading anchors from the overview, including links from other repositories when moving a page. Follow the [documentation checks](build.md#choose-the-checks).
