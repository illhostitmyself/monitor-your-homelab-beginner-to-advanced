# Step 3: Alerting

Prometheus evaluates the rules in `alerting_rules.yml`; when an expression is true the alert fires and goes to Alertmanager, which groups and routes it to a Discord receiver.

`docker-compose.yml` here is the step 2 file plus the `alertmanager` service and the rules mounted into Prometheus. `prometheus.yml` adds the `rule_files` and `alerting` sections.

1. Create a webhook in your Discord channel settings and save the URL, on one line, in `secrets/discord_webhook` (git-ignored). Never commit or share it.
2. Replace the placeholders (`HOST_IP`, `SECOND_MACHINE_IP`, `SONARR_HOST`) and keep the `.env` file from step 2.
3. `docker compose up -d`, then `docker compose restart prometheus` so it loads the rules.
4. Open the Prometheus Alerts tab: `InstanceDown` and `DiskUsageHigh` should be listed.

## Test it

- `docker stop node-exporter`. Within about a minute the alert is pending, 5 minutes later it is firing and Discord buzzes. `docker start node-exporter` and it clears (Discord gets a resolved message).
- For the disk rule, temporarily set the threshold to something low like 10, then set it back to 85.

## Notes

- `for: 5m` keeps one failed scrape from waking you up.
- Grouping puts related alerts in one message; `repeat_interval` decides how often you are reminded while it still fires; routing by `severity` sends serious alerts to your phone and minor ones to a quieter channel.
- Grafana can also send alerts on its own (contact point, Discord, Test). The trade-off: rules then live in Grafana instead of in a file you can keep in git.
