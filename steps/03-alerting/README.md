# Step 3: Alerting

Prometheus evaluates the rules in `alerting_rules.yml`; when an expression is true the alert fires and goes to Alertmanager, which groups and routes it to a Discord receiver.

1. Create a webhook in your Discord channel settings and save the URL, on one line, in `secrets/discord_webhook` (git-ignored). Never commit or share it.
2. Add the `alertmanager` service from `docker-compose.alertmanager.yml` to your Compose file from step 1 (the `secrets` mount included).
3. Copy `alerting_rules.yml` and `alertmanager.yml` next to your Compose file and use `prometheus.yml` here as a reference for the `rule_files` and `alerting` sections.
4. Reload Prometheus (restart the container) and open the Alerts tab: both rules should be listed.

## Test it

- `docker stop <node-exporter container>`. The alert goes pending, then firing after 5 minutes, then Discord buzzes. Start the container and it clears.
- For the disk rule, temporarily set the threshold to something low like 10, then set it back to 85.

## Notes

- `for: 5m` keeps one failed scrape from waking you up.
- Grouping puts related alerts in one message; `repeat_interval` decides how often you are reminded while it still fires; routing by `severity` sends serious alerts to your phone and minor ones to a quieter channel.
- Grafana can also send alerts on its own (contact point, Discord, Test). The trade-off: rules then live in Grafana instead of in a file you can keep in git.
