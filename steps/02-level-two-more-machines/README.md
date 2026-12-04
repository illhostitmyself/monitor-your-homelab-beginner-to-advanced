# Step 2: Level two, more machines and your own panels

## A second machine

1. Install Node Exporter directly on the second machine (the way upstream recommends). It listens on port 9100.
2. From your main machine: `curl http://SECOND_MACHINE_IP:9100/metrics`. A wall of text means it works.
3. Add the machine to the `node` job targets in `prometheus.yml` (see the file here), restart Prometheus, and check Status, Targets for two `node` targets, both UP. In Node Exporter Full, use the dropdown at the top to switch machines.

## App exporters

Node Exporter says a machine is healthy, not whether Sonarr talks to its indexers. Run an exporter next to the app (for example exportarr for Sonarr): one more service in Compose, one more job in `prometheus.yml`. `exportarr-example.yml` is a sketch; check the exportarr docs for the current image tag and variables. After adding the job, restart Prometheus, check Targets, then type the app's name in the Graph tab to see its metrics.

## PromQL

`queries.promql` has the two queries from the video. Paste them in the Prometheus Graph tab first, then into a new Grafana dashboard (New dashboard, Add visualization, Prometheus).

To stop hard-coding machines, add a dashboard variable of type Query with `label_values(node_uname_info, nodename)` and use `$nodename` in the panel filter.
