# Monitor your homelab: beginner to advanced

Three levels of homelab monitoring with Prometheus, Grafana and Alertmanager, from a single Docker host up to a Kubernetes cluster.

Watch: {{VIDEO_URL}}

## What's here

| Folder | Part of the video |
|---|---|
| [`steps/01-level-one-docker/`](steps/01-level-one-docker) | Level 1: Prometheus, Grafana, Node Exporter and cAdvisor in one Compose file |
| [`steps/02-level-two-more-machines/`](steps/02-level-two-more-machines) | Level 2: a second machine, app exporters and your own PromQL panels |
| [`steps/03-alerting/`](steps/03-alerting) | Alerting: rules, Alertmanager and a Discord receiver |
| [`steps/04-level-three-kubernetes/`](steps/04-level-three-kubernetes) | Level 3: service discovery, ServiceMonitors and a crash-loop alert |

Each step folder has its own README and holds the files as they are at the end of that step.

## Prerequisites

- Level 1: one machine with Docker and Docker Compose.
- Level 2: a second machine (a Raspberry Pi, mini PC, NAS, anything that runs Node Exporter).
- Alerting: a Discord server where you can create a webhook. Alertmanager 0.28 or newer (Discord support arrived in 0.25, but `webhook_url_file` only works from 0.28).
- Level 3: a Kubernetes cluster. The automated alerts work with just Docker.

## Follow along

1. `cd steps/01-level-one-docker`, replace `HOST_IP` in `prometheus.yml` with your Docker host's LAN IP, then `docker compose up -d` and `docker compose ps`.
2. Open Prometheus on port 9090, then Status, then Targets. Every job should say UP.
3. Open Grafana on port 3000 (first login `admin` / `admin`), add `http://prometheus:9090` as a data source and import dashboard 1860.
4. Continue with steps 02, 03 and 04 in order. Each Docker step folder has a complete `docker-compose.yml`, and each README lists what changed.

## Notes and caveats

- Placeholders (`HOST_IP`, `SECOND_MACHINE_IP`, `SONARR_HOST`, the webhook file) must be replaced with your own values.
- Image tags are pinned so the files stay reproducible. They were chosen as recent releases when this repo was written, not taken from the video. Bump them deliberately and check the release notes, because config keys change between releases.
- Tested on Debian 13 VMs with Docker 29 (steps 01 to 03, including an alert delivered to a Discord-style webhook) and on a single-node k3s cluster with the Prometheus Operator and kube-state-metrics (step 04). Your hardware and versions may still need small tweaks.
- Keep Prometheus, Grafana and Alertmanager reachable from your LAN only. Do not port forward them; use a VPN such as Tailscale for remote access.
- The Discord webhook URL is a password. It lives in `secrets/discord_webhook`, which is git-ignored.
- The Kubernetes step shows the generic patterns from the video, not the author's private homelab repo.

## Credits

All files were written for this video. No code was copied from another repository.
