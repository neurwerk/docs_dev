# Coding

Choose the [owner](ownership.md) before the language. Keep code with the product whose behavior it implements. Follow [Structure and naming](structure.md) for paths and [Builds and checks](build.md) for validation.

## Keep it simple

Start with a direct call or a small function. Add a layer only when you can name the current problem it solves. Parsing, deciding and acting can be three clear steps in one function. They do not need three classes or files.

For example, a command that loads one settings file can validate it and pass the result to the operation. Skip the settings factory, provider interface and plugin registry. If a second input arrives, [share only the rules both inputs need](ownership.md#decide-what-to-share).

## Choose a language

| Work | Default | Boundary |
| --- | --- | --- |
| Services, workers, commands, validators and automation | Typed Python | Reuse an existing native runtime when it owns the integration. |
| New web interfaces | Strict TypeScript; TSX for components | Use the host application's language and build for upstream patches. |
| Database changes and queries | SQL in the owning project | Bind values as parameters. Select dynamic identifiers from approved names and quote them for the database. Keep SQL out of Helm interpolation. |
| Launchers and short pipelines | The shell available in the image | Check failures, quote expansions and preserve exit status. Move parsing, retries and stateful work into a packaged command. |
| Native extensions and fixtures | The language of the required host API | A controller fixture can use Go to run the real translator. A Go template alone does not require a Go service. |
| Deployment and settings | Declarative YAML and schemas | Follow [Helm templates](templates.md) for rendering. |

## Keep data typed

Parse external input at the edge: environment, files, request bodies, database results and upstream responses. Validate the fields you use, then pass a typed value to the code that makes decisions. Translate external names and units once. Use one internal name and unit, such as `timeout_seconds`, after conversion.

Model alternatives explicitly. For example, a lookup can return a match, no match or an unavailable source. Returning an empty list for the last two hides a failure. Make callers handle each outcome. Distinguish missing, null, false and zero where they have different meanings.

Narrow unchecked library results where they enter the code. Limit a cast or checker suppression to the affected expression, explain the evidence and remove it when the library types allow. Avoid weakening checks for an entire package.

## Python

- Use `src/<package>/` for installable services, libraries, and CLIs, with tests beside the owning project. Standalone helpers do not need packaging when installation adds no value.
- Use `snake_case` for modules, functions and variables, `PascalCase` for classes and `UPPER_SNAKE_CASE` for constants. Give functions action names and predicates a clear yes/no meaning.
- Type parameters and returns, including asynchronous code. Use `object` for untrusted values and narrow them. Keep `Any` out of business logic. Prefer a named record for a stable shape over repeated string lookups in a dictionary.
- Accept the smallest interface needed, such as a read-only mapping for lookup. Return a specific result type. A type hint alone does not validate JSON. See [Python typing practices](https://typing.python.org/en/latest/reference/best_practices.html).
- Validate settings at startup and pass them explicitly. Give long-lived clients a clear owner and close them during shutdown, including failure paths.

## TypeScript and UI

- Keep strict type checking and `noUncheckedIndexedAccess`. Check for missing entries. Use type-only imports, `PascalCase` for types and components, and `camelCase` for values and functions.
- Treat decoded data as `unknown`. [Narrow it](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) with the project's parser or a guard that checks every claimed field. Avoid `as` and non-null assertions as substitutes for validation.
- Use Server Components where appropriate and Client Components for browser APIs and interaction. Keep authorization enforced by the server.
- Reuse UI components and design tokens. Provide semantic controls, clear labels, keyboard access, visible focus, and useful loading, error, and empty states.
- Keep upstream customizations small and compatible with the pinned upstream code, translations, styling, and build process.

## Make failures readable

Keep input parsing, decisions and external effects easy to identify. Use guard clauses for invalid inputs and name intermediate results after their meaning. Explain why an unusual constraint exists rather than repeating the code in a comment.

Bound external calls. Retry only when repeating the operation is safe. If a write times out, check the resulting state before trying again. Preserve the cause internally and report the operation, a safe identifier and the next useful action. Exclude credentials, private records, request bodies and recovery material from errors, traces and logs.
