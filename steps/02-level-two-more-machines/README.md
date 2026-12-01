# Step 2: Level two, more machines and your own panels

## A second machine

1. Install Node Exporter directly on the second machine (the way upstream recommends). It listens on port 9100.
2. From your main machine: `curl http://SECOND_MACHINE_IP:9100/metrics`. A wall of text means it works.
3. Add the machine to the `node` job targets in `prometheus.yml` (see the file here), restart Prometheus, and check Status, Targets for two `node` targets, both UP. In Node Exporter Full, use the dropdown at the top to switch machines.

## App exporters

Node Exporter says a machine is healthy, not whether Sonarr talks to its indexers. Run an exporter next to the app (for example exportarr for Sonarr): one more service in Compose, one more job in `prometheus.yml`. `docker-compose.yml` here is the step 1 file plus an `exportarr-sonarr` service:

1. Replace `SONARR_HOST` with the address of your Sonarr.
2. Create a `.env` file next to `docker-compose.yml` with `SONARR_API_KEY=<your key>` (Sonarr: Settings, General). `.env` is git-ignored.
3. `docker compose up -d`, then `docker compose restart prometheus` so it reads the new job.
4. Check Status, Targets for `exportarr-sonarr` UP, then type `sonarr` in the Graph tab: autocomplete lists every metric the exporter publishes.

## PromQL

`queries.promql` has the two queries from the video. Paste them in the Prometheus Graph tab first, then into a new Grafana dashboard (New dashboard, Add visualization, Prometheus).

To stop hard-coding machines, add a dashboard variable named `nodename`, of type Query, with `label_values(node_uname_info, nodename)`. Then filter the panel on it.

One catch: only `node_uname_info` carries the `nodename` label, so `node_memory_MemAvailable_bytes{nodename=~"$nodename"}` matches nothing. Join the label in from `node_uname_info` instead (the last query in `queries.promql`):

```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
  * on(instance) group_left(nodename) node_uname_info{nodename=~"$nodename"}
```

Turn on Multi-value and Include All on the variable to pick several machines at once.
