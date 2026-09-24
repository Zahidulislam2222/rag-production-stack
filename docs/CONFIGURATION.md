# Configuration reference

## Ownership and precedence

| Configuration class | Current owner | Handling |
| --- | --- | --- |
| Provider credentials and runtime environment | Private `configs/.env` | Copy variable names from [example](../configs/.env.example); restrict access |
| Identity secrets and users | Private Authelia configuration/user database | Generate and inject locally; never commit |
| Service topology, ports, resource limits, image tags | [Compose](../configs/docker-compose.yml) | Deployment configuration; review changes before restart |
| Domain, redirects, TLS paths, rate limits | [Nginx configuration](../configs/nginx/default.conf) | Currently static; adapt to deployment |
| Metrics, logs, alert policy | [Monitoring](../monitoring/README.md) | Review as operational configuration |
| Parser and Python adapter defaults | [Python adapter](../ragAnything/config.py) | Legacy source defaults; central typed settings are roadmap work |

Compose uses its interpolation environment and the service `env_file` mechanism for different purposes. Shell variables may override values used in interpolation. Run from `configs` or pass an explicit project directory. Consult [Compose environment precedence](https://docs.docker.com/compose/how-tos/environment-variables/envvars-precedence/).

## Operator-set environment variables

| Variable | Consumer | Requirement |
| --- | --- | --- |
| `LLM_BINDING` | LightRAG upstream | Binding supported by selected release |
| `LLM_MODEL` | LightRAG and Python adapter | Explicit compatible text/model choice |
| `LLM_BINDING_API_KEY` | LightRAG upstream | Confirm the variable contract for the selected image |
| `LLM_BINDING_HOST` | LightRAG upstream | Optional provider endpoint; confirm release support |
| `EMBEDDING_BINDING` | LightRAG upstream | Supported embedding binding |
| `EMBEDDING_MODEL` | LightRAG and Python adapter | Explicit embedding model |
| `EMBEDDING_DIM` | LightRAG and Python adapter | Match actual output dimensions |
| `EMBEDDING_BINDING_API_KEY` | LightRAG upstream | Provider-specific credential if required |
| `EMBEDDING_BINDING_HOST` | LightRAG upstream | Optional endpoint; confirm release support |
| `GEMINI_API_KEY` | Custom Python adapter | Required when using this Gemini-specific adapter |
| `GRAFANA_ADMIN_PASSWORD` | Grafana | Strong private administrator password |
| `DEV_PATH` | Compose bind mounts | Explicit intended local source directory |
| `TERRAFORM_PROD_PATH` | Checkov mount | Explicit authorized Terraform source |
| `AWS_CONFIG_DIR` | AWS Prowler mount | Scoped read-only assessment credentials |
| `GCP_KEY_PATH` | GCP Prowler mount | Scoped service-account credential file |
| `AZURE_CLIENT_ID` | Azure Prowler | Assessment service principal |
| `AZURE_CLIENT_SECRET` | Azure Prowler | Private assessment secret |
| `AZURE_TENANT_ID` | Azure Prowler | Intended tenant |
| `AZURE_SUBSCRIPTION_ID` | Azure Prowler | Intended subscription |
| `PROJECT_PATH` | Healthcare scanner | Relative directory beneath the mounted source |
| `PROJECT_TYPE` | Healthcare scanner | `auto`, `node`, or `python` |

The repository's previous `LLM_API_KEY` quick-start name is not read by the custom adapter. Verify upstream-specific environment names against the selected LightRAG release instead of assuming that every integration uses the same credential name.

## Values supplied directly by Compose

These are container environment settings already declared in Compose, rather than required operator entries in `.env`:

- `OTEL_EXPORTER_OTLP_ENDPOINT` for LightRAG.
- `GF_SECURITY_ADMIN_PASSWORD`, `GF_USERS_ALLOW_SIGN_UP`, `GF_USERS_ALLOW_ORG_CREATE`, and `GF_AUTH_ANONYMOUS_ENABLED` for Grafana.
- `GOOGLE_APPLICATION_CREDENTIALS` for GCP assessment.
- `HAPI_FHIR_VALIDATION_REQUESTS_ENABLED`, `HAPI_FHIR_FHIR_VERSION`, and `JAVA_TOOL_OPTIONS` for HAPI.
- `REDIS_URL`, `FHIR_RESOURCE_VALIDATOR_URL`, `INFERNO_HOST`, and `SESSION_CACHE_DURATION` for Inferno.

## Existing limitations to address

- The custom adapter uses Gemini-specific imports and source fallback model names. Changing `LLM_BINDING` alone does not make it provider-neutral.
- Parser settings, storage paths, embedding token limit, supported extensions, and CLI defaults are still distributed across Python files.
- GCP scan target and several scan/ingress targets remain embedded in deployment configuration. Environment examples do not override literals that the code does not read.
- Provider timeout/retry policy, pricing, and tenant quotas do not have a central typed application settings boundary.
- Embedding dimension consistency is the operator's responsibility until an automated startup compatibility check exists.

These are explicit [roadmap](ROADMAP.md) items. No configuration-refactor completion is claimed by this documentation release.

## Secrets lifecycle

Use environment injection or a suitable secret manager in a deployment. Keep recovery copies private, encrypted at rest where possible, and access-controlled. Record owner, scope, expiration, rotation procedure, and dependent services. Rotate suspected exposures before investigating history cleanup. Preserve audit records without retaining usable expired secrets in public logs.

## Safe validation

The public example is a schema aid, not a working account configuration. Empty provider values are deliberate. Never copy actual values into issues, CI variables visible to forks, Compose output, screenshots, or documentation.
