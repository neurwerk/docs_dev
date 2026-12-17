# Helm templates

A reviewer should be able to read a resource from top to bottom and identify its inputs, its name and when it exists. Follow the complete [Helm Chart Best Practices Guide](https://helm.sh/docs/chart_best_practices/). The [naming](structure.md#names) and [deployment](deployment.md#helm-charts) rules explain our platform choices. For other [exceptions](README.md#apply-a-rule), record the affected path, reason and check.

## Design values for overrides

- Follow the [Helm values guide](https://helm.sh/docs/chart_best_practices/values/). Use lower camelCase for new keys. Preserve published keys and shapes, including upstream names. Use `index` for a key containing dashes.
- Start flat within a product. Group related settings when it makes them easier to read. Require the parent objects in the schema or check optional parents before reading their children.
- Use a map keyed by stable names when callers override individual entries. `servers.auth.port` still identifies the same server after another is added. Use lists when order matters, such as a failover sequence.
- Quote strings, including `"false"` and `"0"`. Keep booleans and numbers typed until a receiving field requires text.
- Document every configurable property directly above its key in `values.yaml`. Start the sentence with the key and explain its effect, units or constraints.
- Make ordinary overrides work with a values file (`-f`) and simple settings easy to change with `--set`. Prefer built-in Helm and Kustomize features over rendering plugins. The same inputs must work through Flux without manual preprocessing.

## Put each decision in one place

| Question | Where to answer it |
| --- | --- |
| What can a caller set? | Put reusable defaults in `values.yaml`. Keep enforced policy out of user settings. |
| Which inputs are valid? | Give every new configurable chart a `values.schema.json` for required fields, types, enums, ranges and conditional shapes. Add missing schemas when revising existing inputs. Accept the shared settings the chart actually receives. |
| Does the selection work in this release? | Keep checks involving the release namespace, resolved names or membership in a computed set in a focused validation template. Report the field and the violated rule. |
| Which fixed details follow from a choice? | Use one chart-owned lookup keyed by the validated choice. Keep distinct fields for different meanings, such as Service and destination ports. |
| Which objects should exist? | Use a short feature gate or loop and direct field substitutions in `templates/`. |
| How does a Job run? | Declare its command, arguments, mounts, permissions, deadline and retry policy. Use the [execution rules](#choose-where-code-belongs) for the implementation. |

## Make the resource visible

- Follow [Helm's template layout](https://helm.sh/docs/chart_best_practices/templates/). Prefer several small files to one long template. Default to one resource per file, named by purpose and kind, such as `export-job.yaml` and `export-network-policy.yaml`. Keep identical resources in one loop when only their inputs differ.
- Keep each resource readable from top to bottom. Avoid splitting one object into helpers for individual fields. Use two spaces, dashed filenames and `.yaml` for output. Changing a filename must preserve the resource name and any references to the file.
- Keep the object shape in YAML. Write complex maps on separate lines. Use template comments for non-obvious constraints.
- Put short rendering helpers in `_helpers.tpl` or a focused `_*.tpl` file. Prefix names with the chart name. Make the input clear, pass only the needed context and indent the result at the call site. Avoid helpers that mutate caller data or serialize a result only for the next helper to parse it again.
- Select once before rendering. If several ternaries ask the same question, name the choice or look up a record.

## Choose where code belongs

| What does it do? | Where does it belong? |
| --- | --- |
| Start a process or run a simple probe | Use `command` and `args` directly. If a shell is necessary, keep the launcher to about three executable lines. |
| Adapt one chart to a host runtime, such as a Lua filter | A small chart-specific integration can live in `files/` as a normal source file. Pass settings through arguments, environment variables or mounted files. Keep Helm expressions out of the source. |
| Wait, retry, parse responses, run SQL, call APIs or recover from partial writes | Package the workflow with Tooling, the add-on or the application that owns it. A native runtime can execute a [staged payload](addons.md#product-tooling). |

Use the three-line guideline to prompt review. A retry loop is still a workflow if it fits on one line. Moving it to `files/` does not change who should own it.

## Keep files readable

Keep static JSON, Lua and shell files in their native formats. Read [files bundled with the chart](https://helm.sh/docs/chart_template_guide/accessing_files/) using `.Files.Get`. Avoid `tpl` for plain content: a dashboard may contain literal `{{ ... }}` expressions. Use a [client generator](clients.md#separate-declarations-from-output) for files owned by the environment.

For dynamic JSON, build a structured value and serialize it once. In this example `worker` contains only the public settings the application reads:

```yaml
data:
  dashboard.json: |-
    {{- .Files.Get "files/dashboard.json" | required "missing dashboard.json" | nindent 4 }}
  worker.json: |-
    {{- .Values.worker | mustToPrettyJson | nindent 4 }}
```

Use `mustToJson` for compact output when size matters. Preserve the existing encoding when a checksum or consumer depends on the exact bytes.

## Example: name a choice before rendering

Instead of repeating `and .Values.monitoring.enabled .Values.worker.metrics.enabled` in a port list and a volume list, name the decision once in that template:

```yaml
{{- $worker := .Values.worker -}}
{{- $exposeMetrics := and .Values.monitoring.enabled $worker.metrics.enabled -}}
ports:
  - name: http
    containerPort: {{ $worker.port }}
  {{- if $exposeMetrics }}
  - name: metrics
    containerPort: {{ $worker.metrics.port }}
  {{- end }}
```

Use the same flag for the related mount. Require the parent objects in the schema. Keep a condition inline when it is already clear and used only once.

## Example: preserve an explicit choice

Suppose a worker can scale to zero. `replicas: {{ .Values.worker.replicas | default 1 }}` silently turns a deliberate zero into one because [Helm treats zero as empty](https://helm.sh/docs/chart_template_guide/function_list/). The same trap applies to `false`.

Set the default in `values.yaml`:

```yaml
# worker configures the background worker.
worker:
  # replicas sets the number of workers. Zero pauses processing.
  replicas: 1
```

Require a non-negative integer in the schema. Render the validated field directly:

```yaml
spec:
  replicas: {{ .Values.worker.replicas }}
```

An omitted override now uses one, zero stays zero, and a negative value fails before deployment. If disabling the feature must remove resources, gate them on a separate `enabled` flag. Scaling to zero still leaves the objects in place.

## Checks

Render the old and new charts with the same effective release inputs. Compare parsed objects by kind, namespace and name. Check selectors, ports, commands, permissions, images and the contents of any nested configuration. Include a disabled case and an invalid case; confirm the intended failure before deleting a guard. Keep startup checks for other entry points.

Follow the [deployment rules](deployment.md) through the selected release and overrides. Check that the packaged chart includes each referenced file. Parse generated configuration in its target format and [check native code](build.md#choose-the-checks) with its target interpreter.
