# Step 4: Level three, Kubernetes

In a cluster pods move and their addresses change, so instead of listing targets you let Prometheus (or a collector) ask Kubernetes: service discovery.

| File | What it shows |
|---|---|
| `prometheus-annotations-job.yml` | The older way: scrape Services annotated `prometheus.io/scrape: "true"`. It sets `honor_labels: true` so exporters such as kube-state-metrics keep their own `namespace` label |
| `servicemonitor.yml` | The newer way: a ServiceMonitor (from the Prometheus Operator CRDs) |
| `crashloop-rule.yml` | A crash-loop alert, routed through the same Alertmanager and Discord channel. With the Prometheus Operator, put its `groups` under the `spec` of a `PrometheusRule` |

## Two selectors, easy to mix up

The ServiceMonitor's `selector` picks which Services get scraped. On the Prometheus side, a selector picks which ServiceMonitors it reads. If either is empty or wrong, nothing is scraped and nothing tells you.

## Something has to read the ServiceMonitors

The common setup is kube-prometheus-stack, where the Prometheus Operator configures Prometheus from them. The author instead installs only the ServiceMonitor definitions and lets Grafana Alloy (the `k8s-monitoring` chart, with `prometheusOperatorObjects` and `annotationAutodiscovery` enabled) find them and send the samples to Prometheus with remote write. Those targets then do not appear on Prometheus's Targets page. See the chart's docs for exact values; they are not reproduced here.

## Did it work?

1. `kubectl get servicemonitors -A`: is yours listed?
2. Does its selector match the labels on the Service? Does the port name match the Service's port name?
3. Did the thing that reads it (the operator or Alloy) pick it up?
4. Query one of the app's metrics in the Graph tab. Series with the right labels means done.

## Provisioning

In the video, Grafana starts already connected to Prometheus, Alertmanager and Loki, and dashboards are provisioned by ID. Pin the dashboard revision: an ID without one defaults to revision 1, the oldest version.
