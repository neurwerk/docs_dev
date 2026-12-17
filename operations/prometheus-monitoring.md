# Prometheus monitoring

Prometheus pulls metrics from workloads and exporters. The Prometheus Operator turns a `ServiceMonitor` into scrape jobs for Service endpoints, a `PodMonitor` into jobs for pods, and a `ScrapeConfig` into jobs for explicitly configured targets. Exporters do not need access to the Prometheus API.

Start with the [scrape inventory](#scrape-inventory) to find the owner of a signal. Then [inspect actual targets](#list-the-actual-targets-and-metrics). A monitor can exist without selecting any targets.

## Scrape inventory

### Kubernetes and monitoring

| Source | What to check |
| --- | --- |
| API server, kubelet and cAdvisor | API failures, node and pod operations, container CPU, memory and network activity. Check each metrics path separately. |
| kube-state-metrics | Desired and available replicas, pod state, Jobs and storage objects. Object state is different from resource consumption. |
| Node exporter | CPU, memory, filesystems and network activity. A virtual machine reports its own resources, not those of its physical host. |
| Prometheus, Alertmanager and the operator | Target health, rejected configuration, rule evaluation, notification delivery and reconciliation failures. |
| Optional physical exporters | The `studio-physical-hosts` job covers explicitly enabled targets. Check the [physical host setup](#connect-a-physical-host) if a target is missing. |

### Applications, identity and reporting

Product charts own their monitors. For example, [Agentgateway values](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/agentgateway/values.yaml) configure controller and proxy monitoring separately. A healthy controller does not establish that the proxy is serving traffic.

For certificate, identity and secret delivery controllers, check reconciliation errors alongside endpoint health. For log delivery, compare the [Fluent Bit monitor](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/fluent-bit/templates/service-monitor.yaml) with the [reporting adapter monitor](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/glitchtip/templates/adapter-monitoring.yaml). Scraping a healthy collector does not prove that an event reached its destination. See [application reporting](reporting.md).

## List the actual targets and metrics

Use the selected installation's existing monitoring access. In Prometheus, open **Targets** or use the [read-only API](https://prometheus.io/docs/prometheus/latest/querying/api/) through the Kubernetes service proxy. No public Prometheus route is needed.

| API path | Question it answers |
| --- | --- |
| `/api/v1/targets` | Which targets were discovered, what is their scrape interval, and why did the last scrape fail? |
| `/api/v1/targets/metadata` | Which metric names, types and units does an exporter advertise? |
| `/api/v1/query` | Which samples actually reached Prometheus after filtering and relabeling? |

Run `count by (job) (up)` to see discovered targets and `sum by (job) (up)` to count successful scrapes. `up == 0` means the target was scraped unsuccessfully. A missing series can mean no target was discovered. Compare `scrape_samples_scraped` with `scrape_samples_post_metric_relabeling` before assuming an exporter omitted a metric.

## Chart settings

Read the [chart defaults](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/kube-prometheus-stack/values.yaml) and the [HelmRelease](https://github.com/neurwerk/k8s_stack_base/blob/main/releases/kube-prometheus-stack/app.yaml) at the selected revision. The release layers shared resources, application defaults, consumer values, product values and optional mail settings in that order. Later values can replace earlier lists.

| Setting | Effect |
| --- | --- |
| `kube-prometheus-stack.prometheus.prometheusSpec` | Controls intervals, retention, storage and discovery. Check [shared resource settings](https://github.com/neurwerk/k8s_stack_base/blob/main/releases/shared/resources.yaml) before sizing a volume. |
| `serviceMonitorSelectorNilUsesHelmValues` and `podMonitorSelectorNilUsesHelmValues` | Base sets both to `false` under `prometheusSpec`. Inspect the resulting selectors and namespace selectors on the deployed `Prometheus` object. Rules and scrape configurations also need matching release labels. |
| `monitorKubePrometheusStack.alerting.applications` | Selects namespaces and the hold time for [workload availability alerts](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/kube-prometheus-stack/templates/application-alerts.yaml). A workload scaled to zero is excluded. |
| `monitorKubePrometheusStack.alerting.email` | The chart alone disables email. The [release defaults](https://github.com/neurwerk/k8s_stack_base/blob/main/releases/kube-prometheus-stack/app-defaults.yaml) enable it. Check the final routing and [reporting scopes](reporting.md#notifications-and-links). |
| `monitorKubePrometheusStack.physicalHosts` | Empty by default. Each entry creates an `ExternalSecret`. Only `scrape: true` also creates a `ScrapeConfig`. |

For a new monitor, check the selected Service or pod labels, named port, metrics path and network policy. Enable optional control-plane monitors only for components that expose separate endpoints. Check the installed monitoring CRDs before changing the chart.

## What Studio displays

The [Studio API chart](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/studio/api/values.yaml) disables `frontendStudio.api.monitoring.enabled` by default. When enabled, the API queries Prometheus directly. Grafana is optional. Verify the [generated configuration](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/studio/api/templates/monitoring.yaml) and API rollout after changing the inventory.

Compare a missing panel with its source series over the same time range. CPU and memory come from node exporter, GPU utilization from the GPU exporter, and chassis power from a separate meter. Missing measurements should appear as unavailable, not as zero.

## Prepare the servers

### Kubernetes nodes and VMs

Use the existing node exporter on Kubernetes nodes. Attach `studio_server` and `studio_server_type` through the node exporter's target relabeling rules. Match `__meta_kubernetes_pod_node_name` to one node at a time and preserve existing rules. A VM needs its own inventory entry. Measure physical power at the host, without counting the VM again.

### Private Linux hosts

Use a pinned [node exporter](https://prometheus.io/docs/guides/node-exporter/) and restrict inbound access to the Prometheus network. Use [verified TLS and authentication](https://prometheus.io/docs/prometheus/latest/configuration/https/). The certificate must cover the configured target address. Check that unauthenticated access is rejected and an authenticated scrape succeeds without bypassing certificate checks.

### Chassis power

Report one `studio_host_power_watts` series per physical machine from a chassis meter or management controller. Do not add CPU or GPU readings to a whole-machine measurement. For node exporter's textfile collector, write the new sample atomically after a successful reading. Leave the old file untouched on failure so its age exposes the outage.

Set `chassisTextfileAverageSeconds` to the meter's actual averaging window, not the scrape interval. The [physical target template](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/kube-prometheus-stack/templates/physical-hosts.yaml) adds the source and averaging labels. Check `node_textfile_scrape_error` and file age as well as the reported watts.

### NVIDIA GPUs

Check `DCGM_FI_DEV_GPU_UTIL` for each expected device. Use the same `studio_server` label as the node metrics. The physical target map supports one endpoint per server ID. If a separate GPU exporter is needed on that machine, give it a separate scrape configuration with the same server label.

## Declare servers in client values

Use a stable ID for each machine, independent of its model and address. The [monitoring schema](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/kube-prometheus-stack/values.schema.json) requires a private IPv4 address. Replace both placeholders in this illustrative excerpt before validation:

```yaml
monitorKubePrometheusStack:
  physicalHosts:
    "<server-id>":
      address: "<private-ipv4>"
      scrape: false
```

In the separate [Studio inventory](https://github.com/neurwerk/k8s_stack_base/blob/main/charts/studio/api/values.schema.json), match `frontendStudio.api.monitoring.servers` keys to `studio_server`. Select only the `node`, `gpu` and `power` sources that exist. A VM's optional `host` must refer to a physical entry. Inventory entries do not install exporters.

## Connect a physical host

1. Verify the exporter locally, including its identity, network reachability and metrics. Check each address and port pair is unique.
2. Deploy the entry with `scrape: false`. Confirm that the intended `ExternalSecret` exists. The monitoring release can remain pending while delivery is incomplete.
3. Use the selected [setup tooling](openbao.md#sources-and-artifacts) and [delivery procedure](openbao.md#verify-delivery). Confirm the external resource is ready and the monitoring release reconciles. Do not edit the generated resource by hand.
4. Change only the selected entry to `scrape: true`. Verify the generated job uses HTTPS, certificate verification and the expected target labels. The Base template sets a 30-second scrape interval and a 10-second timeout for this job.

## Verify the result

Run the [deployment checks](upgrades.md#after-deployment) and inspect these queries in Prometheus after several scrapes:

| PromQL | Expected result |
| --- | --- |
| `up{job="studio-physical-hosts"}` | One successful series per enabled target. |
| `min_over_time(up{job="studio-physical-hosts"}[5m])` | `1` for every observed target. Also check `count_over_time` for gaps; a minimum cannot prove that samples arrived on schedule. |
| `count by (studio_server) (node_memory_MemTotal_bytes{studio_server!=""})` | One memory series per configured node exporter. |
| `count by (studio_server) (studio_host_power_watts)` | One series per metered physical machine. |
| `node_textfile_scrape_error` | `0` for exporters using the textfile collector. Check `time() - node_textfile_mtime_seconds` for stale or future-dated files. |

For a missing target, check discovery and selectors. For a failed target, check reachability, certificate validation, authentication and the metrics path. For a healthy target with missing data, compare exporter output with the retained samples and the dashboard's label filters.
