# Step 1: Level one, one Docker host

Four containers: Prometheus, Grafana, Node Exporter and cAdvisor.

1. Replace `HOST_IP` in `prometheus.yml` with your Docker host's LAN IP. Node Exporter runs on the host network, so it is not on the Compose network and Prometheus reaches it through the host's IP on port 9100.
2. `docker compose up -d`, then `docker compose ps`. All four should be running. If one restarts, `docker compose logs <service>`.
3. Prometheus: `http://<host>:9090`, Status, Targets. All jobs UP. Optionally `curl http://<host>:9100/metrics` to see the raw text Prometheus pulls.
4. Grafana: `http://<host>:3000`, login `admin` / `admin`, change the password. Add a Prometheus data source with URL `http://prometheus:9090` (service name, not `localhost`), Save and test.
5. Dashboards, New, Import, ID `1860` (Node Exporter Full), pick your Prometheus data source. The Node Exporter job is named `node` because that dashboard expects it.

Prometheus keeps 15 days of data by default. Change it with `--storage.tsdb.retention.time` or cap it with `--storage.tsdb.retention.size`; more history means more disk.
