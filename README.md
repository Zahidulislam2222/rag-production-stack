# RAG Production Stack

A Docker Compose reference stack for authenticated retrieval-augmented generation, multimodal document processing, observability, security assessment, and recovery tooling.

[Documentation](docs/README.md) · [Setup](docs/GETTING_STARTED.md) · [Architecture](docs/ARCHITECTURE.md) · [Scaling roadmap](docs/SCALABILITY.md) · [Security](SECURITY.md) · [License](LICENSE)

## Project status

The repository contains deployment configuration and integration code for a **single-host baseline**. Its browser application and HTTP API come from the upstream LightRAG image; the custom Python component is a RAG-Anything command-line processor. There is no separate custom frontend application in this repository.

The long-term roadmap targets **1M+ simultaneous user sessions**, with model-query concurrency specified separately, and staged availability objectives starting at **99%**. See the capacity assumptions, architecture changes, and acceptance gates in [Scalability](docs/SCALABILITY.md), [Reliability](docs/RELIABILITY.md), and [Roadmap](docs/ROADMAP.md).

| Evidence level | Meaning |
| --- | --- |
| Present in source | Configuration, integration code, scripts, or documentation exists |
| Requires deployment validation | Authentication, provider access, telemetry, recovery, and application behavior must be exercised |
| Future target | Proposed capability with implementation and measurement gates |

Current integration gaps and this publication's actual checks are recorded in [Verification](docs/VERIFICATION.md). Read them before treating the stack as a production deployment.

## What is included

- LightRAG browser UI and API, with an Nginx ingress and Authelia authentication configuration.
- RAG-Anything CLI for document ingestion and knowledge-base queries.
- Prometheus, Grafana, Loki, Jaeger, and Alertmanager configuration.
- SonarQube and optional infrastructure, container, cloud, API, and healthcare assessment tools.
- Local encrypted Restic backup and restore-check scripts.
- Public operating, security, privacy, legal-readiness, and scaling documentation.

## Architecture at a glance

```mermaid
flowchart TD
    Browser[Browser client] --> Proxy[Nginx ingress]
    Proxy --> Auth[Authelia authorization]
    Proxy --> App[LightRAG UI and API]
    CLI[RAG-Anything CLI] --> Data[Document and index storage]
    App --> Data
    App -. Requires provider egress .-> Provider[Model provider]
    CLI -. Requires provider egress .-> Provider
    Proxy --> Ops[Protected operations interfaces]
    Ops --> Metrics[Prometheus and Grafana]
    Ops --> Logs[Loki]
    Ops --> Traces[Jaeger]
```

The diagram shows intended logical flows. Physical network gaps and upstream UI compatibility checks are detailed in [Architecture](docs/ARCHITECTURE.md).

## Start here

1. Read [known integration gaps](docs/VERIFICATION.md).
2. Follow [Getting started](docs/GETTING_STARTED.md) and [Configuration](docs/CONFIGURATION.md).
3. Validate with synthetic documents before connecting business data.
4. Complete the [deployment checklist](POST_SETUP.md).
5. Use [Operations](docs/OPERATIONS.md) for ongoing maintenance.

A safe initial configuration step, from the repository root:

```bash
cp -n configs/.env.example configs/.env
cp -n configs/authelia/configuration.yml.example configs/authelia/configuration.yml
cp -n configs/authelia/users_database.yml.example configs/authelia/users_database.yml
```

Existing local files are preserved. Supply your own values and review the release-specific upstream configuration before starting containers. Provider requests and hosted infrastructure can incur charges; approve a deployment budget before enabling them.

## Service inventory

The Compose file defines **23 services: 9 core and 14 optional**.

| Group | Services | Activation |
| --- | --- | --- |
| Application and ingress | LightRAG, Nginx, Authelia | Default |
| Observability | Prometheus, Grafana, Loki, Jaeger, Alertmanager | Default |
| Static analysis | SonarQube | Default |
| Multimodal processing | RAG-Anything | `rag` profile |
| Assessment | Checkov, Trivy, Prowler AWS/GCP/Azure, HAPI FHIR, OWASP ZAP, Inferno and its worker/Redis/validator, healthcare scanner | `scan` profile; select services individually |
| Certificates | Certbot renewal loop | `certbot` profile |

Core memory limits total **4,352 MiB**, excluding host, Docker, filesystem cache, and optional services. An 8 GiB host is a baseline planning assumption, not a measured throughput promise. Run heavyweight assessment jobs separately.

## Repository guide

| Location | Purpose |
| --- | --- |
| [configs/](configs/README.md) | Compose, ingress, identity templates, environment example |
| [ragAnything/](ragAnything/README.md) | Custom Python ingestion/query integration |
| [clients/](clients/README.md) | Client integration conventions |
| [monitoring/](monitoring/README.md) | Metrics, logs, traces, dashboards, and alerts |
| [security/](security/README.md) | Optional assessment tooling |
| [scripts/](scripts/README.md) | Backup and restore-check tooling |
| [reports/](reports/README.md) | Local assessment-output handling |
| [docs/](docs/README.md) | Public technical and operational handbook |

## Contributing and support

See [CONTRIBUTING.md](CONTRIBUTING.md) for review expectations and [SECURITY.md](SECURITY.md) for vulnerability handling. Use [GitHub issues](https://github.com/Zahidulislam2222/rag-production-stack/issues) for reproducible, non-sensitive bugs and proposals.

This project does not supply a managed hosting service or contractual SLA. Applicable privacy and healthcare obligations depend on the operator's use case; see [Legal and privacy readiness](docs/LEGAL_AND_PRIVACY.md).

## License and attribution

Repository-authored material is distributed under the [MIT license](LICENSE). Bundled or downloaded third-party software retains its own license. See [Third-party notices](docs/THIRD_PARTY_NOTICES.md).

Maintained by [Zahidul Islam](https://github.com/Zahidulislam2222).
