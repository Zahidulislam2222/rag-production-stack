# Architecture

## Current delivery boundary

This repository assembles an upstream application with surrounding operational services. It does not contain a custom React/Vue frontend or a separately developed HTTP backend.

| Component | Responsibility | Source |
| --- | --- | --- |
| Browser UI / HTTP API | Upstream LightRAG application delivered by the configured container image | [Compose](../configs/docker-compose.yml), [upstream LightRAG](https://github.com/HKUDS/LightRAG) |
| Ingress | HTTPS routing, response headers, IP rate limit, auth subrequests | [Nginx](../configs/nginx/default.conf) |
| Identity | File-backed user database, two-factor policy, session and local storage settings | [example](../configs/authelia/configuration.yml.example) |
| Custom integration | Gemini-backed document processing and queries through RAG-Anything | [processor](../ragAnything/process.py), [adapter](../ragAnything/config.py) |
| Operational UI | Grafana, Jaeger, Prometheus; local SonarQube and Alertmanager access | [monitoring](../monitoring/README.md) |
| Persistence | Host bind mounts for documents, indexes, identity state, observability, and analysis | Compose volume mappings |

Upstream documentation describes the upstream project's current development. Validate API and configuration compatibility against the image tag used here; upstream main may include features absent from that release.

## Frontend request path

1. A browser connects to the deployment's HTTPS ingress.
2. Nginx makes an internal authorization subrequest for protected application routes.
3. The authentication portal handles login; authorized requests are proxied upstream.
4. LightRAG serves its own UI/API. UI assets, redirects, cookies, streaming, and base-path behavior must be verified under the configured subpath.
5. The browser displays retrieved evidence and generated output as supplied by the upstream application.

The auth portal, ACME challenge path, and health/status endpoints have distinct handling. Do not describe every URL as requiring two-factor authentication.

## Backend processing path

The LightRAG service owns its upstream ingestion/query API. Separately, the Python CLI initializes RAG-Anything, invokes document processing or `aquery`, and writes to its mounted storage. Sharing an input directory does **not** establish that both applications share a compatible index or ingestion state.

The Python callbacks currently use Gemini-specific functions. Text and vision callbacks share a model setting, but the vision callback does not explicitly forward its `image_data` or `messages` parameters. End-to-end image understanding therefore needs validation and adapter work before it is advertised as supported here.

A future service should separate upload acceptance, parsing, extraction, embedding, index publication, and query serving. The current CLI processes matching files sequentially; it is not a durable multiworker queue.

## Network topology

| Network | Members in source | Notes |
| --- | --- | --- |
| `frontend` | Nginx, Authelia | Bridge network |
| `backend` | Nginx, Authelia, LightRAG, RAG-Anything | Internal network |
| `monitoring` | Nginx, Prometheus, Grafana, Loki, Jaeger, SonarQube, Alertmanager | Internal network |

Core application/operations ports are generally published on loopback; Nginx publishes HTTP and HTTPS. Loopback access is a separate trust boundary and can bypass ingress authentication.

Two important source-level integration gaps:

- LightRAG and RAG-Anything have only the internal backend network. Ordinary outbound model-provider connectivity needs a deliberate egress design.
- LightRAG points to Jaeger but has no shared network with it; Prometheus also has no shared network with LightRAG. Trace/metric delivery is not established by those settings alone.

Resolve these through least-privilege network design and tests, not by exposing all backend ports publicly.

## State and consistency

| State | Current location class | Scaling requirement |
| --- | --- | --- |
| Uploaded documents | Host upload/data mounts | Encrypted object storage, ownership metadata, lifecycle policy |
| CLI indexes | Separate RAG-Anything storage mount | Tested shared backend, versioned indexes, controlled concurrent writers |
| Identity | File users, local database/session configuration | Highly available identity and shared session state |
| Logs and metrics | Host-mounted/local service state | Capacity-managed durable storage with tenant/privacy boundaries |
| Backups | Local encrypted Restic repository | Separate failure domain and verified whole-system recovery |

Model and embedding version changes can require reindexing. Record model, dimension, parser, chunking, source document revision, and index schema as one compatibility manifest. Publish a new index version only after evaluation; retain rollback access subject to retention obligations.

## Design decisions

- Compose keeps the baseline approachable and makes service relationships inspectable.
- Optional profiles avoid running every assessment tool continuously.
- Ingress authentication reduces exposed application surfaces, while application-level document authorization remains a separate requirement.
- Telemetry definitions are included alongside source so operators can review intended coverage.
- Single-host state is appropriate for evaluation but creates a shared failure domain.

The distributed replacement is specified in [Scalability](SCALABILITY.md); it requires new components and deployment work. [Docker's production guidance](https://docs.docker.com/compose/how-tos/production/) describes the baseline deployment model.
