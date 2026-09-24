# Operations handbook

## Release and deployment ownership

The deploying organization owns environment configuration, secrets, access, monitoring, costs, incident handling and backups. Open-source maintainers do not operate that organization's service.

For each release, record the Git commit, image digests, dependency versions, sanitized configuration fingerprint, schema/index versions, change owner, validation results and rollback reference.

## Local-first deployment

1. Compare the intended local revision with the files or immutable artifact currently deployed. Resolve unexpected production drift before editing or uploading.
2. Make changes locally and review the resolved configuration privately.
3. Run static checks and representative staging journeys.
4. Capture recoverable data/configuration before migration or replacement.
5. Deploy the reviewed artifact with a bounded rollout.
6. Verify local/artifact and deployed hashes match for changed files.
7. Exercise the authenticated query flow and watch error/latency signals.
8. Roll back if acceptance conditions fail.

Do not edit a running production server as the primary source change. A GitHub push publishes source; it does not establish that a live deployment matches it.

## Observability acceptance

| Signal | Verify | Current caution |
| --- | --- | --- |
| Metrics | Reachable targets returning Prometheus-format metrics | Nginx stub_status and SonarQube JSON need suitable exporters |
| Logs | Service logs arrive, redact sensitive values, expire as configured | Host alias and Docker logging plugin are environment-dependent |
| Traces | Request context spans ingress/retrieval/provider work | Endpoint setting alone does not instrument code or fix network reachability |
| Dashboards | Provisioning loads and panels return expected data | Verify Grafana's configured provisioning directory |
| Alerts | Test alert reaches a real recipient and resolves | Default receiver has no configured delivery transport |

The source defines seven scrape jobs and five alert rules. They are configuration counts, not seven healthy targets or five proven incident detectors. Process metrics are not a complete per-container resource view.

Loki config requests 744-hour retention. Verify effective deletion, disk usage and backup handling in the running deployment.

## Incident response

1. Declare scope, owner and start time; preserve safe operational evidence.
2. Determine user impact across login, query, ingestion and data access.
3. Contain the failure using rate limits, queue controls, feature suspension or rollback.
4. For suspected unauthorized access, revoke affected credentials and preserve audit evidence; do not publish exploit details.
5. Communicate through the operator's agreed status channel.
6. Verify recovery with a representative journey, not only green process health.
7. Record root cause, corrective action, escaped test and follow-up owner.

Typical runbooks should cover provider outage, storage exhaustion, index corruption, login failure, certificate expiry, parsing abuse, queue backlog, data leakage and unavailable telemetry.

## Backup coverage today

| Data | Supplied script coverage |
| --- | --- |
| Configuration directory | Included, but `*.sqlite3` excluded |
| LightRAG data directory | Included |
| Grafana files/provisioning | Included, but `*.db` excluded |
| Upload directory | Not included |
| RAG-Anything output/storage | Not included |
| Authelia database | Excluded by SQLite pattern |
| Other telemetry/analysis state | Not comprehensively included |
| Off-host copy | Not implemented |

The script produces separate snapshots for configuration, LightRAG data and Grafana, then runs retention pruning. Treat execution as a mutating operation: it creates snapshots and may remove old ones. The configuration snapshot also contains private configuration; secure the repository and its recovery password.

The verification script restores only the newest snapshot and removes its fixed temporary restore directory afterwards. It does not prove a complete restore of every backup group. Review that directory before running the script; never place unrelated files there.

## Whole-system recovery procedure

- Store recovery credentials separately from the backed-up host.
- Take application-consistent backups or quiesce writes as appropriate.
- Replicate encrypted backup data into an independent failure domain.
- Restore each required snapshot group to a clean isolated host.
- Restore identity state, source documents, indexes, permissions and deployment configuration.
- Replay deletions and permission revocations newer than the snapshot.
- Validate an authenticated synthetic query and a denied unauthorized query.
- Record actual recovery time, recoverable timestamp, missing data and follow-up actions.

Do not declare the [recovery objectives](RELIABILITY.md) achieved until this drill passes.

## Maintenance cadence proposal

| Cadence | Operator task |
| --- | --- |
| Continuous | Monitor user-facing failures, queue age, spend and capacity |
| Daily | Check backup completion, available disk and actionable alerts |
| Weekly | Review dependency advisories, errors, quotas and certificate runway |
| Monthly | Exercise a scoped restore and access/retention review |
| Before release | Validate rollback, migrations, security and representative RAG quality |
| Periodically by risk | Full recovery drill, incident simulation and legal/vendor review |

Actual schedules should follow the service risk and staffing model. Avoid noisy monitoring that has no accountable responder.
