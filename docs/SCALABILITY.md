# Roadmap to 1M+ simultaneous users

## Target and workload contract

The future target is a deployment capable of supporting **at least one million simultaneous user sessions**, with a separately declared active-query workload and availability objective. The current Compose baseline has not been tested at that scale.

Capacity is a vector, not a user-count badge:

| Dimension | Must be defined before a capacity test |
| --- | --- |
| Sessions | Logged-in/connected users, connection lifetime, reconnect rate |
| Requests | Query arrival rate, uploads, navigation, authentication, cancellation |
| Model work | Concurrent generations, input/output tokens, provider quota, latency |
| Retrieval | Corpus size, tenants, filters, vector/graph queries, hot/cold indexes |
| Ingestion | Documents per minute, bytes/pages, parser/OCR mix, reindex frequency |
| User experience | Time to first token, completion latency, failure rate, freshness |
| Data safety | Tenant isolation, deletion correctness, citation quality |
| Infrastructure | Regions/zones, instance sizes, limits, versions, spend ceiling |

A million connected users do not automatically mean a million simultaneous model generations. If the product requires the latter, it needs a separate capacity and commercial plan.

## Illustrative capacity calculation

These are planning assumptions, not benchmark results:

- 1,000,000 simultaneous sessions.
- 10% actively asking questions during a measured interval.
- Each active user submits one query per minute.
- Mean query service time is 12 seconds.
- 50% of responses are served by an authorized, valid application cache.
- An uncached query consumes 2,000 input and 500 output model tokens.

Resulting sustained demand:

| Quantity | Calculation | Illustrative result |
| --- | --- | --- |
| Query arrival rate | 1,000,000 × 0.10 / 60 | about 1,667 queries/s |
| In-flight queries | arrival rate × 12 s | about 20,000 |
| Provider-bound queries | arrival rate × (1 − 0.50) | about 833/s |
| Model input throughput | provider-bound rate × 2,000 | about 1.67M tokens/s |
| Model output throughput | provider-bound rate × 500 | about 0.417M tokens/s |

This simplified token model assumes one provider call per uncached query. Extraction, query rewriting, reranking, tool calls, retries, and agent loops add work. Cache lookup and retrieval still consume resources.

Sensitivity: if every session submits one query per minute, demand becomes about **16,667 queries/s**, with **200,000 in-flight queries** at the same mean duration. With one million actual simultaneous 12-second generations, maintaining that concurrency implies roughly **83,333 generation completions/s** in steady state.

Measure average latency for concurrency calculations; use p95/p99 separately for experience and tail-risk objectives. Validate arrival rate and concurrency together with a load generator that does not hide overload.

## Proposed distributed architecture

```mermaid
flowchart TD
    Users[Browser and API clients] --> Edge[CDN, traffic filtering, regional ingress]
    Edge --> UI[Static UI delivery]
    Edge --> API[Stateless authenticated API replicas]
    API --> Auth[Highly available identity and policy]
    API --> Cache[Tenant-scoped response and retrieval caches]
    API --> Retrieval[Retrieval service replicas]
    Retrieval --> Index[Partitioned vector and graph storage]
    API --> Gateway[Model gateway: quotas and budgets]
    Gateway --> Models[Approved model providers or inference fleet]
    API --> Upload[Upload validation and quarantine]
    Upload --> Objects[Encrypted object storage]
    Upload --> Queue[Durable ingestion queue]
    Queue --> Workers[Parser, embedding and indexing workers]
    Workers --> Index
    API --> Telemetry[Metrics, redacted logs and traces]
    Workers --> Telemetry
```

This architecture is proposed. Kubernetes or another scheduler is an implementation choice, not a substitute for designing state consistency, quotas, or recovery.

## Component changes required

| Layer | Implementation requirement | Acceptance evidence |
| --- | --- | --- |
| Frontend | CDN delivery, supported base paths, accessible UI, connection lifecycle, cancellation and retry UX | Browser journeys under slow networks and reconnect storms |
| Ingress | Multi-zone load balancing, trusted proxy chain, tenant/user quotas and body limits | Admission control and authorization tests during overload |
| API | Stateless replicas, explicit document authorization, idempotent job submission | Cross-replica consistency and cross-tenant denial tests |
| Sessions | Shared secure session store or verified identity-provider contract | Login/logout/revocation work during replica failure |
| Retrieval | Tenant filtering before retrieval, measured vector/graph backends, index versioning | Recall and latency preserved as corpus and shard count grow |
| Ingestion | Durable jobs, retry bounds, idempotency, poison-job isolation, resumability | Kill workers mid-job without loss or duplicate publication |
| Models | Provider concurrency/token limits, deadlines, budgets, circuit breakers | Provider 429/timeout/outage tests without retry storms |
| Storage | Replication, partitioning, tested migrations, object lifecycle | Node loss, rebuild, deletion and restore tests |
| Telemetry | Cardinality controls, sampling, retention and separate capacity | Monitoring remains useful during application saturation |

Shard by an explicit ownership strategy. A tenant may fit one shard initially; very large tenants may require their own partitioning. Test graph relationships and authorization across partitions before adopting the design.

## Caching and backpressure

Cache keys must include tenant, access-policy version, corpus/index revision, model/prompt version, query options, and freshness requirements. Never serve a cached answer across authorization boundaries. Deletion and permission changes must invalidate associated entries.

Bound every queue. Prefer an explicit busy response or accepted-job status over unbounded memory growth. Respect retry hints, add jitter, cap attempts, and charge retries against a total deadline and budget. Separate interactive queries from bulk ingestion so indexing cannot consume all query capacity.

Autoscale on work signals: arrival rate, queue age, active streams, token demand and tail latency. CPU alone misses provider-bound waiting. Keep warm capacity for bursts and verify scale-out completes before queues exceed the latency budget.

## Regions and recovery

Start with multi-zone availability in one region. Add regions only when residency, latency, recovery requirements, and operating capacity justify them.

Define home-region ownership per tenant, replication lag, write-conflict policy, index freshness, routing failover, and lawful data-transfer boundaries. Test model-provider availability and quotas in the recovery region. Cross-region routing without compatible state is not disaster recovery.

## Validation ladder

Each phase uses the same published workload definition and records instance topology, corpus, tenant distribution, model versions, cache hit rate, quotas, and cost assumptions.

| Stage | Session target | Required gate before progression |
| --- | --- | --- |
| Baseline | Measured single-host limit | Integration gaps resolved; reliable small-corpus ingestion/query/auth tests |
| Pilot | 1,000 | Instrumented load test, tenant isolation, bounded queues, restore proof |
| Growth | 10,000 | Stateless API replicas, shared state, admission control, node-loss exercise |
| Regional | 100,000 | Multi-zone storage, realistic ingestion mix, quota and cost validation |
| Large scale | 1,000,000+ | Distributed generators, session/query targets both met, zone-loss and soak tests |

Proposed minimum campaign per distributed stage: 30-minute warmup, 60-minute steady load, a 2× arrival-rate burst, and a 24-hour soak. At the million-session stage also exercise reconnect storms and an unavailable zone during steady load. These durations are test-design proposals; operators must extend them for the actual risk profile.

Publish results only if the agreed latency/error objectives hold, no authorization leakage occurs, queues recover, and the spend ceiling is respected. Emulated provider tests validate orchestration capacity; a separately approved real-provider test validates actual provider limits. Label both.

## Cost model and approval boundary

Do not assume open-source software implies free operation. Calculate:

```text
model cost = sum(input_tokens × input_price_per_token
               + output_tokens × output_price_per_token)
total cost = model + compute + storage + operations
           + network egress + observability + backup
           + security services + load generation
```

Record price source/date, currencies, reserved/on-demand assumptions, provider minimums, retry amplification, cache hit rate, peak headroom and taxes where applicable. Prices belong in reviewed configuration or planning data, never application logic.

Estimate three scenarios: expected use, uncached peak, and provider degradation with bounded retries. Set per-tenant budgets, maximum job size, global daily spend limit, alert thresholds, and a tested stop mechanism. Obtain explicit approval for the actual quoted budget before paid testing or provisioning.
