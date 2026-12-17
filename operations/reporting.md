# Application reporting

OpenSearch stores the source logs. The reporting adapter selects failures in configured scopes, applies grouping rules and sends events to GlitchTip. Alertmanager handles availability, infrastructure and reporting health alerts. These paths can fail independently.

The [Base chart](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/glitchtip/values.yaml) disables the adapter by default. When enabling it, check the source filters, destination, delivery state and notification route together.

## Policy rules

Set `glitchtip.adapter.reportingPolicy` in Helm values. The [policy template](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/glitchtip/templates/reporting-policy.yaml) passes the policy to the adapter. The [Tooling policy loader](https://github.com/neurwerk/k8s_stack_tooling/blob/main/src/k8s_stack_tooling/opensearch_glitchtip/policy.py) validates version `1` and merges `defaults`, `products` and `overrides` by rule `id`, in that order.

**Base ships two default rules**, including a `log_only` rule. The `products` and `overrides` lists start empty. Inspect the selected chart before changing them. For the same ID, later fields replace earlier fields; a new `match` replaces the whole match map. Keep each ID unique within its list.

| Field | Effect |
| --- | --- |
| `enabled`, `priority` | Disabled rules are skipped. Higher priority runs first; ties sort by ID. |
| `match` | Every listed field must match exactly. Use source metadata or `json.` fields from a structured log. Source filters run first, so a rule cannot recover an excluded record. |
| `group_by` | Required grouping fields. Missing or empty values cause exact fallback grouping. Other retained fields still contribute to identity. |
| `drop_fields` | Remove only supported occurrence fields, such as a request ID. Preserve fields that distinguish targets, operations and causes. |
| `action` | `report` sends an event. `log_only` keeps the original log searchable without sending the matching event. |
| `title`, `explanation`, `level` | Control presentation and severity, not issue identity. |
| `count_unit` | Prefer `error_events`. Use `failed_operations` only when one event represents one failed operation. |

For example, a synthetic producer emits `operation_failed` with `operation`, `target`, `stage`, `code` and `cause`. Those five JSON fields form the default `group_by`. This override drops only two occurrence fields:

```yaml
glitchtip:
  adapter:
    reportingPolicy:
      version: 1
      overrides:
        - id: example-operation-failed
          match:
            json.event: operation_failed
          drop_fields: [timestamp, request_id]
          title: "{service}: {json.operation} failed ({json.code})"
          count_unit: error_events
```

Retain any other required overrides when editing a values list. Test examples that should merge and examples that must remain separate, especially different targets or causes.

## Preview before activation

Use synthetic records and the same scope definitions as the proposed configuration. The [preview command](https://github.com/neurwerk/k8s_stack_tooling/blob/main/src/k8s_stack_tooling/opensearch_glitchtip/preview.py) accepts a JSON log export. The [scope loader](https://github.com/neurwerk/k8s_stack_tooling/blob/main/src/k8s_stack_tooling/opensearch_glitchtip/settings.py) expects a nonempty array with `id`, `application`, `service`, `namespaces`, `containers` and `failure_types` for each scope.

From the Tooling repository root, place the sample files outside the checkout and set `SAMPLE_DIR` to their absolute directory. Use the **effective policy objects** as JSON, including the chart defaults, rather than entire Helm values files. Choose a UTC window containing the sample records.

```sh
uv run --frozen opensearch-glitchtip-preview \
  --input "$SAMPLE_DIR/events.json" \
  --scopes "$SAMPLE_DIR/scopes.json" \
  --environment example \
  --policy "$SAMPLE_DIR/proposed.json" \
  --active-policy "$SAMPLE_DIR/active.json" \
  --starts-at-utc 2025-01-01T00:00:00Z \
  --ends-at-utc 2025-01-02T00:00:00Z
```

Compare with the last valid active policy. Omit `--active-policy` only when the intended baseline is exact fallback. Review matched groups, exclusions, `log_only` decisions and changes in issue identity. An empty preview does not demonstrate that a rule works. Check the time window, scope and source fields first.

The [adapter state store](https://github.com/neurwerk/k8s_stack_tooling/blob/main/src/k8s_stack_tooling/opensearch_glitchtip/state.py) retains the last valid policy across restarts. An invalid replacement marks policy health as failed. Rules apply to new processing; they do not replay excluded records or regroup past issues.

## Notifications and links

Keep application-error email enabled until delivery is verified for each intended scope. Supply the same `glitchtip.adapter.scopes` to the GlitchTip and monitoring charts. Set `monitorKubePrometheusStack.alerting.email.applicationErrors.verifiedGlitchtipScopeIds` only for confirmed scopes. The [routing template](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/kube-prometheus-stack/templates/alertmanager-config-secret.yaml) limits suppression to matching namespaces and containers. Configure health alerts and quiet hours separately.

The adapter adds rule details and Studio links under `extra.reporting`. The matching link identifies the source event; the context link includes nearby logs from the same container. Test both from a synthetic event. Check the destination's notification settings separately: an accepted event does not guarantee one email per occurrence.

## Upgrade checks

1. Follow [image releases](image-releases.md) and [platform upgrades](upgrades.md). Check the source, scope, destination and persistent delivery state before switching images. Treat identity or state changes as a migration.
2. Confirm that the adapter is running, its [monitor](prometheus-monitoring.md#applications-identity-and-reporting) is healthy and `reporting_adapter_policy_valid` is `1`.
3. Check polling and backlog age using the [adapter alerts](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/glitchtip/templates/adapter-monitoring.yaml). The chart defaults under `glitchtip.adapter.monitoring` are 300 seconds for `pollStaleSeconds`, 900 seconds for `pendingAgeSeconds` and `2m` for `alertFor`. Compare with the effective values.
4. Trace a synthetic failure from source to issue and notification. Check that unrelated failures remain distinct, verified duplicates are suppressed as intended and availability alerts still reach their recipients.
