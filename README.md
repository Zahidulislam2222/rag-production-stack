<div align="center">

# RAG Production Stack

**Production-hardened RAG infrastructure with enterprise observability, zero-trust security, and compliance scanning.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](configs/docker-compose.yml)
[![Security](https://img.shields.io/badge/Security-Zero_Trust-6C3483?style=for-the-badge&logo=shield&logoColor=white)](#security)
[![Observability](https://img.shields.io/badge/Observability-Full_Stack-E67E22?style=for-the-badge&logo=grafana&logoColor=white)](#observability)

[Architecture](#architecture) &bull; [Quick Start](#quick-start) &bull; [Security](#security) &bull; [Observability](#observability) &bull; [Compliance](#compliance)

---

</div>

## Why This Exists

Most RAG tutorials stop at "it works on localhost." This stack is what comes after — the infrastructure you need when uptime, security, and auditability actually matter.

- **Zero-trust by default** — every request is authenticated via 2FA before it touches the RAG engine
- **Full observability** — metrics, logs, and distributed traces from a single pane of glass
- **Compliance-ready** — HIPAA, SOC 2, and GDPR scanning built into the workflow
- **Resource-conscious** — runs on a single machine with 8GB RAM

<br>

## Architecture

```
                         Internet
                            |
                       :80 / :443
                  +---------+---------+
                  |      Nginx        |
                  |  TLS termination  |
                  |  Rate limiting    |
                  |  Security headers |
                  +--+----+----+---+--+
                     |    |    |   |
          +----------+    |    |   +-----------+
          v               v    v               v
   +-----------+   +----------+ +----------+ +----------+
   | Authelia   |   | LightRAG | | Grafana  | |  Jaeger  |
   | 2FA/TOTP   |   | + RAG-   | |Dashboard | | Tracing  |
   | WebAuthn   |   | Anything | |          | |  OTEL    |
   +-----------+   +----+-----+ +----+-----+ +----------+
                        |            |
                  +-----+-----+ +----+---------------------+
                  |    LLM    | | Prometheus | Loki         |
                  |  Provider | | AlertMgr   | 31d retain   |
                  +-----------+ +------------+--------------+
```

> [!NOTE]
> The LLM provider is fully configurable via environment variables — swap models or providers without touching infrastructure.

<br>

## Services

### Core Services (always running)

| Service | Image | Port | Role |
|:--------|:------|:-----|:-----|
| **LightRAG** | `ghcr.io/hkuds/lightrag:1.4.6` | 9621 | Knowledge graph RAG engine |
| **Nginx** | `nginx:1.28-alpine` | 80, 443 | Reverse proxy, TLS termination, rate limiting |
| **Authelia** | `authelia/authelia:4.39.15` | 9091 | Two-factor authentication (TOTP / WebAuthn) |
| **Prometheus** | `prom/prometheus:v2.53.5` | 9090 | Metrics collection — 7 scrape targets, 15s interval |
| **Loki** | `grafana/loki:3.6.0` | 3100 | Log aggregation — 31-day retention, 4MB/s rate limit |
| **Grafana** | `grafana/grafana:10.2.3` | 3000 | Dashboards — auto-provisioned datasources |
| **Jaeger** | `jaegertracing/all-in-one:1.53` | 16686 | Distributed tracing via OpenTelemetry |
| **AlertManager** | `prom/alertmanager:v0.27.0` | 9093 | Alert routing — downtime, high CPU/memory, errors |
| **SonarQube** | `sonarqube:10.8-community` | 9000 | Static code analysis |

### On-Demand Services (profile-activated)

| Service | Image | Profile | Role |
|:--------|:------|:--------|:-----|
| **RAG-Anything** | Built from Dockerfile | `rag` | Multimodal document processor (PDF, images, tables) |
| **Checkov** | `bridgecrew/checkov:latest` | `scan` | Infrastructure-as-code compliance scanning |
| **Trivy** | `aquasec/trivy:0.69.3` | `scan` | Container CVE scanning |
| **Prowler** | `prowlercloud/prowler:latest` | `scan` | AWS/GCP/Azure cloud security scanning |
| **OWASP ZAP** | `ghcr.io/zaproxy/zaproxy:stable` | `scan` | Dynamic application security testing |
| **HAPI FHIR** | `hapiproject/hapi:latest` | `scan` | FHIR server for healthcare interop testing |
| **Inferno** | Built from Dockerfile | `scan` | ONC Certification (g)(10) FHIR test kit |
| **Healthcare Scanner** | Built from Dockerfile | `scan` | Custom healthcare compliance scanner |
| **Certbot** | `certbot/certbot:v3.3.0` | `certbot` | SSL certificate auto-renewal |

> Core service images are pinned to specific versions. On-demand scanning tools use `:latest` or `:stable` tags since they run ephemerally and should pull current rule sets.

<br>

## Quick Start

### Prerequisites

- Docker Desktop 4.0+ (allocate 4.5GB+ RAM)
- [Loki Docker driver plugin](https://grafana.com/docs/loki/latest/send-data/docker-driver/)
- SSL certificates for your domain
- API key for your chosen LLM provider

### 1. Configure Environment

Create `configs/.env` with your provider settings:

```env
LLM_BINDING=<your-provider>
LLM_MODEL=<your-model>
LLM_API_KEY=<your-key>
EMBEDDING_BINDING=<your-provider>
EMBEDDING_MODEL=<your-embedding-model>
EMBEDDING_DIM=<dimension>
GRAFANA_ADMIN_PASSWORD=<your-password>
```

### 2. Set Up Authentication

```bash
# Copy example configs
cp configs/authelia/configuration.yml.example configs/authelia/configuration.yml
cp configs/authelia/users_database.yml.example configs/authelia/users_database.yml

# Generate secrets
openssl rand -hex 32  # jwt_secret
openssl rand -hex 32  # session.secret
openssl rand -hex 32  # storage.encryption_key

# Generate user password hash
docker run --rm authelia/authelia:4.39.15 authelia crypto hash generate argon2
```

### 3. Add SSL Certificates

Place your certificates in `configs/ssl/`:
- `fullchain.pem`
- `privkey.pem`

### 4. Install Loki Driver & Deploy

```bash
docker plugin install grafana/loki-docker-driver:latest --alias loki --grant-all-permissions
cd configs && docker compose up -d
```

<br>

## Security

<table>
<tr><td><strong>Authentication</strong></td><td>Authelia forward-auth on all proxied endpoints. 2FA (TOTP/WebAuthn) enforced. Unauthenticated requests get 302 to login.</td></tr>
<tr><td><strong>Transport</strong></td><td>TLS 1.2/1.3 only. HSTS with <code>includeSubDomains; preload</code>. Strict cipher suite.</td></tr>
<tr><td><strong>Headers</strong></td><td><code>X-Frame-Options: DENY</code>, <code>X-Content-Type-Options: nosniff</code>, <code>Referrer-Policy: strict-origin-when-cross-origin</code>, Permissions-Policy restricting camera/mic/geo.</td></tr>
<tr><td><strong>Rate Limiting</strong></td><td>10 req/s per IP, burst of 20, <code>nodelay</code>.</td></tr>
<tr><td><strong>Container Hardening</strong></td><td>Read-only root filesystem, <code>no-new-privileges</code>, <code>cap_drop: ALL</code> with minimal capabilities.</td></tr>
<tr><td><strong>Network Isolation</strong></td><td>Three Docker networks — <code>frontend</code> (bridge), <code>backend</code> (internal), <code>monitoring</code> (internal). No cross-zone leakage.</td></tr>
<tr><td><strong>Secrets</strong></td><td>All secrets externalized. No credentials in version control. Example templates provided.</td></tr>
</table>

<br>

## Observability

| Layer | Tool | What It Does |
|:------|:-----|:-------------|
| **Metrics** | Prometheus | Scrapes 7 targets at 15s intervals — RAG engine, proxy, dashboards, tracing, logs, code analysis, self |
| **Logs** | Loki | Docker log driver on all services (non-blocking, retry-aware). JSON rotation with `10m` max / 3 files |
| **Traces** | Jaeger | OpenTelemetry-instrumented RAG pipeline — full request lifecycle visibility |
| **Alerts** | AlertManager | Container down (1m), high memory >400MB (5m), high CPU >80% (5m), target missing (5m), Loki 5xx errors |
| **Dashboards** | Grafana | Auto-provisioned with Prometheus, Loki, Jaeger datasources. Docker Services Overview included |

<br>

## Compliance

Run scans on-demand — no always-on overhead:

```bash
# Infrastructure compliance scan
docker compose --profile scan run --rm checkov

# Container CVE scan
docker compose --profile scan run --rm trivy

# Cloud security audit (AWS/GCP/Azure)
docker compose --profile scan run --rm prowler
docker compose --profile scan run --rm prowler-gcp
docker compose --profile scan run --rm prowler-azure

# DAST scan
docker compose --profile scan run --rm owasp-zap

# ONC (g)(10) FHIR certification testing
docker compose --profile scan up inferno
```

Reports are generated to `reports/hipaa/`, `reports/soc2/`, and `reports/gdpr/`.

<br>

## Resource Allocation

Calibrated for 8GB RAM hosts (~4.3GB container budget):

| Service | Memory | CPU |
|:--------|:-------|:----|
| SonarQube | 1536M | 2.0 |
| LightRAG | 1024M | 2.0 |
| RAG-Anything | 1024M | 2.0 (on-demand) |
| Prometheus | 384M | 1.0 |
| Grafana | 384M | 1.0 |
| Loki | 384M | 1.0 |
| Jaeger | 256M | 1.0 |
| Nginx | 128M | 0.5 |
| Authelia | 128M | 0.5 |
| AlertManager | 128M | 0.5 |

All services include Docker healthchecks with configurable intervals, timeouts, retries, and start periods.

<br>

## RAG-Anything Usage

```bash
# Build the processor
docker compose --profile rag build raganything

# Process a single document
docker compose --profile rag run --rm raganything /app/data/inputs/document.pdf

# Process a directory
docker compose --profile rag run --rm raganything --dir /app/data/inputs/

# Query your knowledge base
docker compose --profile rag run --rm raganything -q "your question" --mode hybrid
```

<br>

## Backup & Recovery

```bash
bash scripts/backup.sh           # Encrypted incremental backup (Restic)
bash scripts/verify-backup.sh    # Integrity verification + test restore
```

<br>

## Project Structure

```
rag-production-stack/
├── configs/
│   ├── docker-compose.yml          # Service orchestration (23 services)
│   ├── .env                        # Environment variables (not in repo)
│   ├── nginx/default.conf          # Reverse proxy + security headers
│   ├── authelia/                   # 2FA config + example templates
│   └── ssl/                        # TLS certificates (not in repo)
├── monitoring/
│   ├── prometheus/                 # Metrics + alert rules (5 alerts)
│   ├── loki/                       # Log aggregation config
│   ├── alertmanager/               # Alert routing
│   └── grafana/provisioning/       # Datasources + dashboards
├── security/
│   ├── checkov/                    # IaC compliance rules
│   ├── healthcare-scanner/         # Custom healthcare compliance scanner
│   ├── inferno/                    # ONC G10 FHIR certification test kit
│   ├── openscap/                   # OpenSCAP config
│   └── owasp/                      # OWASP ZAP config
├── ragAnything/                    # Multimodal document processor
├── lightrag/                       # LightRAG data + uploads
├── scripts/                        # Backup + verification
├── backups/                        # Restic backup repository
├── certbot/                        # SSL renewal + ACME challenges
└── reports/                        # Compliance scan output
    ├── hipaa/
    ├── soc2/
    └── gdpr/
```

<br>

## Network Topology

```
+------------------------------------------------------------+
|  frontend (bridge)                                          |
|  +---------+  +----------+                                  |
|  |  Nginx   |--|  Authelia |                                |
|  +----+-----+  +----+-----+                                |
+-------+--------------+-------------------------------------+
|  backend (internal)                                         |
|  +----------+  +----------+  +--------------+              |
|  | LightRAG |  | Authelia  |  | RAG-Anything |             |
|  +----------+  +----------+  +--------------+              |
+------------------------------------------------------------+
|  monitoring (internal)                                      |
|  +----------+ +------+ +------+ +-------+ +------------+  |
|  |Prometheus| | Loki | |Jaeger| |Grafana| | SonarQube  |  |
|  |+AlertMgr | |      | |      | |       | |            |  |
|  +----------+ +------+ +------+ +-------+ +------------+  |
+------------------------------------------------------------+
```

<br>

## License

[MIT](LICENSE)

## Author

**Zahidul Islam** — [healthcodeanalysis.com](https://healthcodeanalysis.com)
