# Monitoring configuration

| Component | Tracked configuration | Purpose |
| --- | --- | --- |
| Prometheus | [Scrapes](prometheus/prometheus.yml), [alerts](prometheus/alert.rules) | Seven configured jobs and five alert rules |
| Alertmanager | [Routing](alertmanager/alertmanager.yml) | Grouping/inhibition; delivery transport still needs configuration |
| Loki | [Configuration](loki/loki-config.yml) | Log ingestion and a requested 744-hour retention window |
| Grafana | [Data sources](grafana/provisioning/datasources/datasources.yml), [dashboard provisioning](grafana/provisioning/dashboards/dashboards.yml) | Metrics, logs and trace UI integration |
| Jaeger | Defined in Compose | Trace collection/exploration |

Configuration presence does not prove telemetry delivery. LightRAG lacks a shared network with the monitoring services; Nginx and SonarQube scrape targets need compatible exporters; Grafana provisioning location must match its runtime settings.

Review [Operations](../docs/OPERATIONS.md) for acceptance tests and [Reliability](../docs/RELIABILITY.md) for user-facing indicators. Generated databases, logs, exports, plugins and screenshots remain private local runtime data.
