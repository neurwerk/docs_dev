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

Compare a missing panel with its source series over the same time range. Node Exporter supplies node metrics and can publish Proxmox guest snapshots. GPU utilization comes from the GPU exporter and chassis power from a separate meter. Missing measurements are unavailable, not zero.

## Prepare the servers

### Kubernetes nodes and VMs

Use the existing node exporter on Kubernetes nodes. Attach `studio_server` and `studio_server_type` through the node exporter's target relabeling rules. Match `__meta_kubernetes_pod_node_name` to one node at a time and preserve existing rules. A VM needs its own inventory entry. Measure physical power at the host, without counting the VM again.

### Proxmox guests

Use the physical host's private Node Exporter endpoint. Prometheus assigns `studio_server` to the host; the collector assigns `studio_vm` to each guest. In Studio set `kind: vm`, `host` to the physical ID, `node: true` and `proxmox: true`. Keep the Kubernetes node exporter for Kubernetes graphs.

1. Install the [Proxmox monitoring service](https://github.com/neurwerk/k8s_stack_tooling/tree/main/services/proxmox_monitoring) on each host. Copy both `src/` files to `/usr/local/lib/neurwerk/` as root and the service and timer to `/etc/systemd/system/`. Update these files together.
2. In `/etc/neurwerk/proxmox-vms.json` set `guests` to a map of string VM IDs to unique Studio IDs and `textfile_directory` to the exporter's textfile directory under `/run`. Keep the config root-owned and readable by `prometheus`. Ensure the directory exists after boot and is writable by `prometheus`.
3. Check that the VirtIO balloon reports fresh statistics. For disk capacity install `qemu-guest-agent` in each Linux guest and enable its Proxmox channel. If the change is pending, schedule a graceful shutdown and start. Verify `qm agent <vmid> ping` and `qm guest cmd <vmid> get-fsinfo`. The agent enables broader management operations; review backup freeze settings before activation.
4. Run `systemctl daemon-reload` and `systemctl enable --now neurwerk-proxmox-vms.timer`. Check the service result and `proxmox-vms.prom` after two 15-second cycles.

| Reading | Collection and verification |
| --- | --- |
| Status, CPU and throughput | Local running QEMU guests use Proxmox resource counters. Studio shows five-minute network and disk read/write rates. A stopped guest reports status only. |
| RAM | VirtIO `stat-total-memory` minus `stat-available-memory`. Compare with `MemTotal` and `MemAvailable` in `/proc/meminfo`. Missing or minute-old samples omit RAM rather than counting reclaimable cache as used. |
| Disk space | Linux `guest-get-fsinfo` reports non-root `total-bytes`; subtract `used-bytes` and compare with `df -B1` **Avail**. On the host use `node_filesystem_avail_bytes`. Check `/` and each supported mount separately. An absent agent omits capacity but leaves throughput intact. |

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
| `studio_vm_up` | One status per selected local guest. Check the parent and guest labels together. |
| `studio_vm_filesystem_avail_bytes` | Bytes available to applications per guest and mount. Zero means full. |
| `rate(studio_vm_disk_write_bytes_total[5m])` | Bytes written per second. Use `studio_vm_disk_read_bytes_total` for reads. |
| `count by (studio_server) (studio_host_power_watts)` | One series per metered physical machine. |
| `node_textfile_scrape_error` | `0` for exporters using the textfile collector. Check `time() - node_textfile_mtime_seconds` for stale or future-dated files. |

For a missing target, check discovery and selectors. For a failed target, check reachability, certificate validation, authentication and the metrics path. For a healthy target with missing data, compare exporter output with the retained samples and the dashboard's label filters.
