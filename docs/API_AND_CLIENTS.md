# API and client integration

## Existing interfaces

| Interface | Owner | Integration contract |
| --- | --- | --- |
| Browser UI and HTTP API | Upstream LightRAG container | Inspect the schema of the exact deployed image |
| Authenticated ingress | Nginx and Authelia | Browser session, proxy authorization, and configured subpaths |
| Document/query CLI | Repository Python processor | Positional file, `--dir`, `--query`, `--mode`, `--output` |
| Metrics and operational APIs | Individual upstream services | Operator access, separate from public customer API |

The repository has no custom HTTP route implementation or checked-in OpenAPI contract. Do not build a client by treating a roadmap endpoint name as an implemented endpoint.

For the selected LightRAG version, capture its OpenAPI schema in a controlled test environment and confirm authentication, request/response shapes, upload limits, streaming format, and error behavior. Use the [upstream release](https://github.com/HKUDS/LightRAG/tree/v1.4.6) as the starting point. Strip deployment-specific details before publishing any derived schema.

## Browser integration checks

- Verify UI assets and navigation work through the configured subpath.
- Check login redirects, cookie domain/path/SameSite behavior, logout, expiry and revocation.
- Verify state-changing operations have suitable CSRF protection.
- Confirm answer streaming flushes through the proxy and cancellation releases backend work.
- Escape generated output and treat document links as untrusted input.
- Display source citations, index freshness, errors and partial answers clearly.
- Test keyboard navigation, labels, focus management and screen-reader status announcements.
- Keep model-provider credentials out of browser bundles and browser storage.

## Service-client integration checks

A human browser session does not define a service-account authentication protocol. Select an explicit supported mechanism for machine clients; constrain scopes and rotation, and preserve document-level authorization.

Define client deadlines, bounded retries with jitter, cancellation, pagination, maximum upload size, idempotency for accepted jobs and stable error codes before exposing a public integration contract.

Retry safe reads after transient errors only within the overall deadline. Do not blindly repeat ingestion after an uncertain response; determine whether a job was already accepted.

## Proposed future contract

A dedicated API layer should provide versioned contracts for document submission/status/deletion, querying, feedback and tenant administration. The design should include:

| Concern | Required design |
| --- | --- |
| Authorization | Tenant and document policy checked on every operation |
| Ingestion | Asynchronous accepted-job receipt with idempotency key |
| Queries | Explicit retrieval mode, trace/request ID, citations and model/index version |
| Streaming | Documented event types, completion, error and cancellation semantics |
| Limits | Published body, page, token, request and concurrent-job quotas |
| Errors | Stable machine-readable code with safe message and retry guidance |
| Compatibility | Versioning and deprecation policy with migration tests |
| Audit | Actor, operation, target identifier and outcome without raw sensitive content |

These are proposed requirements, not routes supplied by the current repository.

## CLI behavior and limitations

See [RAG-Anything](../ragAnything/README.md) for commands. Directory discovery is non-recursive and uses the listed lowercase extension patterns. File and directory options are not mutually exclusive; when both are supplied, the file branch takes precedence. Query can run after ingestion in the same process.

Per-file processing exceptions are currently logged and swallowed, so process exit status alone cannot confirm batch success. Do not use it as a production job-completion signal until structured results and failure exit codes are implemented.
