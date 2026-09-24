# Getting started

## Before deployment

This is an operator-configured reference stack. Review [Verification](VERIFICATION.md) first: the published baseline has unresolved integration checks. Use synthetic documents in an isolated environment until authentication, egress, telemetry, and recovery are verified.

Prerequisites:

- Git, Docker Engine/Desktop with Compose, and a POSIX shell for maintenance scripts.
- Enough host memory for the 4,352 MiB sum of core limits plus OS and runtime overhead; optional processors/scanners need additional capacity.
- A deployment domain and valid TLS material, or an isolated test certificate trusted by the test client.
- A compatible provider account/model configuration when model calls are enabled.
- Restic and Python 3 for the supplied backup tooling.
- Loki Docker logging driver if retaining the configured logging mode.

Provisioning cloud infrastructure and invoking a model provider can incur charges. Define a spend ceiling and obtain the operator's approval before enabling these activities. This guide does not provision resources.

## 1. Clone and prepare private configuration

```bash
git clone https://github.com/Zahidulislam2222/rag-production-stack.git
cd rag-production-stack
cp -n configs/.env.example configs/.env
cp -n configs/authelia/configuration.yml.example configs/authelia/configuration.yml
cp -n configs/authelia/users_database.yml.example configs/authelia/users_database.yml
```

Edit the local copies using [Configuration](CONFIGURATION.md). Never commit actual credentials or identity data. The environment example intentionally leaves account-specific values empty.

## 2. Adapt identity and ingress

- Set the same deployment domain across Nginx routing, auth redirect targets, and Authelia cookie/access-control settings.
- Generate independent random values for identity secrets and an Argon2 password hash using the selected Authelia version.
- Review the example against that version's supported schema; the supplied example contains legacy-style fields.
- Configure a real notification/recovery mechanism appropriate to the deployment.
- Confirm service subpaths, secure cookies, redirect validation, trusted proxy handling, and denial behavior using [Authelia's Nginx integration guide](https://www.authelia.com/integration/proxies/nginx/).

Do not copy public examples into production without adapting them. Existing domain literals in runtime configuration require operator replacement.

## 3. Prepare certificates and logging

The Nginx configuration expects certificate and private-key files in its mounted TLS directory. The Certbot service is a renewal loop, not a first-certificate issuance workflow. Align its certificate lineage with the files Nginx loads and arrange reloads after renewal.

The Compose logging configuration references a Loki driver and a Docker Desktop host alias. Confirm compatibility with the host OS. Installing a Docker logging plugin grants it daemon-level privileges; review the chosen plugin version first. See [Grafana's driver documentation](https://grafana.com/docs/loki/latest/send-data/docker-driver/).

## 4. Validate locally before starting

Run from the repository root:

```bash
docker compose --project-directory configs -f configs/docker-compose.yml config --quiet
```

This parses the deployment configuration; it does not prove endpoints or secrets are correct. Avoid printing a fully resolved Compose document in public logs because interpolation can expose secret values.

Address the network, authentication, health-check, and telemetry items in [Verification](VERIFICATION.md). Do not start the entire scan profile: select only the tool and target you intend to assess.

## 5. Start only after the preflight is accepted

```bash
cd configs
docker compose up -d
docker compose ps
```

Review failures locally without publishing raw logs. Complete [POST_SETUP.md](../POST_SETUP.md), including authenticated and unauthenticated browser flows, before opening access.

The default service set includes SonarQube; budget its memory and initialize its administrator account securely.

## 6. Exercise document processing

Follow [RAG-Anything usage](../ragAnything/README.md). Start with a small synthetic text document, validate retrieval against known answers, and separately test supported rich-document formats. Provider requests may be billable.

A successful container start is not a successful RAG evaluation. Validate citations, tenant boundaries, failed-job handling, and provider timeout behavior.

## Troubleshooting map

| Symptom | Inspect |
| --- | --- |
| Services cannot start with the Loki driver | Driver installation, host alias, Loki reachability |
| Model requests cannot connect | Internal network egress and provider configuration |
| Login redirects loop or assets fail | Domain/cookie agreement, Nginx auth integration and subpath support |
| Prometheus targets fail | Network membership, exporter type, endpoint format |
| Grafana has no provisioned data sources | Actual provisioning search path and startup logs |
| Nginx health check fails | HTTP redirect versus HTTPS health route and certificate trust |
| CLI reports completion despite failed files | Per-file exception handling; inspect stderr and produced index |
| Restore does not recover all application data | Backup coverage and tag-specific restore procedure |

Keep a record of the exact Git revision and image digests used for troubleshooting.
