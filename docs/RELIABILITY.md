# Reliability objectives

These are proposed objectives for organizations deploying this open-source stack. They are not historical uptime measurements or a contractual SLA supplied by the repository.

## Staged availability targets

Use a rolling 30-day window and monitor user journeys, not only process health.

| Stage | Proposed objective | Time-based 30-day error budget |
| --- | --- | --- |
| Validated pilot | 99% | 7 h 12 min |
| Multi-zone service | 99.9% | 43 min 12 s |
| Higher-reliability option | 99.95% | 21 min 36 s |

A 99% objective permits over seven hours of unavailability per 30 days. Operators serving critical workflows should evaluate whether that is acceptable before selecting a target.

The budgets above apply to a time-based indicator. For a request-based indicator, budget = eligible requests × (1 − objective); do not translate that into outage duration without a traffic model.

## Indicators and denominators

| Journey | Good event | Measurement |
| --- | --- | --- |
| UI access | Expected authenticated page and essential assets load | External synthetic browser journey |
| Authentication | Eligible login succeeds within agreed deadline | Identity metrics and synthetic account |
| Query service | Authorized query completes successfully within its class deadline | Ingress plus backend completion events |
| Ingestion | Accepted job reaches correct, queryable state within deadline | Durable job state, enqueue/completion times |
| Deletion | Document and derived data become inaccessible within policy deadline | Reconciliation and negative retrieval test |

Define eligible requests before operating: supported inputs within published quotas, valid authenticated sessions, and supported client behavior. Track malicious/invalid requests separately. Provider failures affecting eligible users count as service failures; maintenance remains visible in user-facing availability.

Track query availability, latency, factual/citation quality, and data freshness separately. A fast irrelevant answer does not pass a quality evaluation. Admission control must not make an objective look better by silently removing legitimate overload failures from the denominator.

## Initial latency proposals

For the [illustrative workload](SCALABILITY.md), investigate p95 time-to-first-token ≤ 3 seconds and p95 complete-answer latency ≤ 20 seconds for a defined short-answer query class. Separate longer answers, OCR ingestion, large uploads, and batch jobs.

These numbers are design proposals requiring corpus- and provider-specific measurements. Fix input/output token bounds and client geography in the test manifest. Publish p50, p95, p99, error rate and throughput together.

## Error-budget policy

Following the [SRE approach to objectives](https://sre.google/workbook/implementing-slos/), set the measurement and decision rules before release:

- Burn alerts use a short and long window to distinguish spikes from sustained degradation.
- The on-call operator owns immediate mitigation; the service owner owns reliability prioritization.
- If the budget is exhausted, pause feature deployments and capacity expansion until the service stabilizes; allow reviewed security and reliability fixes.
- Review false positives, dependencies, and missed user impact after incidents.
- Revisit targets with users and operators when cost or workload changes.

Record any exclusions publicly in an operator SLA if one exists. This project does not create one on the operator's behalf.

## Failure domains and graceful degradation

The single-host baseline loses application, identity, monitoring, and local data access together when that host fails. Multi-zone objectives require replicated ingress, identity, API, storage and recovery capabilities.

Define behavior for provider failure, retrieval failure, stale index, queue saturation, storage exhaustion, unavailable identity, and telemetry loss. Never route around authorization to preserve availability. If retrieval evidence is unavailable, surface the limitation instead of presenting an unsupported grounded answer.

## Recovery objectives

Proposed initial recovery targets, subject to a successful drill:

| Data / capability | Recovery point objective | Recovery time objective |
| --- | --- | --- |
| Pilot document and index state | ≤ 24 h data loss | ≤ 8 h |
| Distributed service committed source data | ≤ 15 min | ≤ 1 h |
| Rebuildable derived indexes | Versioned source plus change log | Corpus-specific measured rebuild time |

Agree on a stricter requirement for identity, audit, or regulated records when needed. Replication is not a substitute for backups against deletion or corruption.

A recovery drill must include a separate host/failure domain, credentials, identity state, source documents, indexes, permissions, routing, and an authenticated query. Record actual recovery point and elapsed time; keep private operational details out of public results.
