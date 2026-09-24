# Testing and evaluation

## Acceptance before implementation

For each change, define the observable behavior and failure cases before writing code. Describe setup, expected outcome and evidence. Update [Verification](VERIFICATION.md) with measured results and remaining limitations.

The baseline has no committed application unit-test suite, type-check configuration or custom frontend build. A successful documentation check does not establish application correctness.

## Test layers

| Layer | Required evidence |
| --- | --- |
| Static | YAML/JSON parsing, shell syntax, Python compilation, secret scanning, security analysis |
| Configuration | Sanitized Compose validation, complete environment schema, no secret defaults |
| Unit | Pure configuration, authorization, parsing/job-state and retry logic |
| Integration | Identity, API, storage, model adapter, queue and telemetry relationships |
| Browser | Login, UI assets, upload, query/stream, cancellation, logout, accessibility |
| Security | Cross-tenant denial, prompt injection, malicious uploads, output handling and quotas |
| RAG evaluation | Grounding, citations, retrieval quality, abstention, deletion and freshness |
| Resilience | Provider failure, worker kill, node loss, disk pressure, failover and restore |
| Performance | Defined sessions, arrival rate, token/corpus distribution, latency and error percentiles |

## RAG evaluation design

Use a versioned synthetic or appropriately licensed dataset containing known-answer questions, unanswerable questions, conflicting documents, stale revisions, permissions boundaries and adversarial instructions.

For each run capture:

- Dataset revision and allowed purpose.
- Parser/chunking/index/model/embedding versions.
- Retrieval relevance and coverage against labeled evidence.
- Citation accuracy and answer support.
- Appropriate abstention when evidence is missing.
- Tenant leakage and deleted-document retrieval results.
- Latency, token consumption and cost inputs.

Set thresholds with domain owners before evaluating. Do not tune on the held-out set and then describe its result as independent validation. Automated judges require calibration against human-reviewed examples.

## Static commands

Run from the repository root with the named tools installed:

```bash
git diff --check
gitleaks git --redact --no-banner .
bandit -r ragAnything
bash -n scripts/backup.sh scripts/verify-backup.sh
bash -n security/healthcare-scanner/scanner.sh security/inferno/setup.sh
docker compose --project-directory configs -f configs/docker-compose.yml config --quiet
```

The last command reads local configuration; use a synthetic, isolated checkout in CI. Never echo secrets to inspect a resolved Compose file. YAML parsing alone is not Compose schema validation.

## End-to-end release scenario

1. Deploy the intended revision in isolated staging with synthetic identities/documents.
2. Confirm anonymous access is denied on protected routes.
3. Authenticate and ingest a small known document.
4. Query it through the browser and API; verify citations and expected facts.
5. Repeat as a user without access and verify denial.
6. Delete the document and confirm it cannot be retrieved or served from cache.
7. Simulate provider timeout/rate limit and verify bounded failure.
8. Verify related metrics, traces, redacted logs and alert delivery.
9. Restore onto a separate host and repeat authorized/unauthorized queries.

Provider-connected tests may incur charges. Mock-provider tests are useful but must be labeled separately from real-provider validation.

## Public evidence format

Publish commit, date, test scope, sanitized environment, dataset provenance, workload, gates, measured results and limitations. Keep raw prompts, private URLs, access tokens, identity records and sensitive reports private.

For capacity testing follow the [validation ladder](SCALABILITY.md). For uptime measurement follow [Reliability](RELIABILITY.md). Report missing gates explicitly, including build/type checks and independent review.
