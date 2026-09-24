# Verification and known limitations

Review date: **2026-09-24**. Scope: public documentation, publication safeguards, environment example, security CI, and one Nginx header-inheritance correction. This record distinguishes static source checks from deployment results.

## Source inventory

- 23 Compose services: 9 default and 14 optional.
- Three named application/operations networks.
- Core memory limits total 4,352 MiB.
- Seven Prometheus scrape jobs and five alert rules.
- Five pre-existing READMEs updated; component/documentation entry points added.
- No independent custom frontend source or custom HTTP API implementation tracked; the upstream LightRAG image supplies those interfaces.

## Publication gates

| Gate | Result / boundary |
| --- | --- |
| Acceptance criteria | All existing READMEs, handbook coverage, quantified roadmap, private-file exclusion, reviewed push, and follow-up document review defined before authoring |
| Historical secret scan | Gitleaks: zero findings in the inspected local Git history |
| Public-tree secret scan | Gitleaks: zero findings in the isolated public file snapshot |
| Python security | Bandit: zero findings in the custom Python integration |
| Configuration/source security | Semgrep: initial Nginx header-redefinition finding corrected; rerun passed |
| Nginx regression | Reproduced inherited-header override before the change; static regression check passes after using default_type |
| YAML/JSON, Python and shell syntax | All public YAML/JSON parsed; Python AST and shell syntax checks passed |
| Documentation links and whitespace | 136 local links resolved; code fences and git diff whitespace checks passed |
| Compose resolution | Passed in an isolated public snapshot with synthetic environment values; no daemon or provider used |
| CI policy | Pinned action revisions, read-only repository permission, public-repository guard, no paid model calls |
| Unit/integration suite | No committed application test suite was present; no live application integration test run |
| Type check | No project type-check configuration present; not run |
| Build | Container build and frontend build not run; no separate frontend source/build exists here |
| Runtime / browser / provider flow | Not run; local Docker daemon unavailable, and provider spending not authorized |
| Independent review | Not performed in this publication session; nontrivial runtime changes still require independent review |
| Deployment parity | Not applicable to this source publication; no live deployment performed |

The real flow exercised for this change is source-to-publication validation and Git publication, not a deployed user session. Hosted CI status belongs to the corresponding GitHub commit and may differ from local tool results.

## Configuration and secret hygiene

Secret patterns found by the automated historical scan: **none**. This is a scanner result, not proof that every possible sensitive value is absent. Private runtime credentials, local documents, recovery notes, reports, certificates, backups and memory are excluded from publication.

Hardcoded changeable values remain in the existing runtime source: model fallbacks, parser/storage settings, token limits, provider-specific imports, scan targets and deployment literals. This release documents those gaps and adds the environment example; it does **not** complete a typed-configuration refactor. No changeable runtime defaults were moved by this documentation task.

The Nginx change uses the protocol MIME type `text/plain` through `default_type` to preserve inherited server headers. That MIME type is fixed response syntax, not a provider or deployment setting.

## Integration backlog

| Area | Source finding | Required proof / remediation |
| --- | --- | --- |
| Provider egress | RAG services attach only to the internal backend network | Deliberate egress path and successful approved provider test |
| Telemetry reachability | LightRAG shares no network with Jaeger or Prometheus | Scoped connectivity and actual spans/metrics |
| Metrics format | Nginx stub_status and SonarQube status JSON are configured as scrape targets | Compatible exporters and healthy scrape evidence |
| Grafana provisioning | Provisioning is mounted under its data directory; search-path override is absent | Correct runtime location and loaded data sources/dashboard |
| Notifications | Alertmanager default receiver has no delivery configuration | Delivered and resolved test alert |
| Auth integration | Nginx uses a forward-auth endpoint in an auth_request flow; identity template includes legacy fields | Release-specific integration/schema validation and denial tests |
| Proxy/UI | Subpath asset, redirect and streaming behavior untested | Authenticated browser journey and cancellation |
| Health checks | Nginx health request starts on HTTP while the health location is in HTTPS server | Reliable health check with correct protocol and trust |
| CLI failures | Per-file exceptions are printed without propagating failure status | Structured job outcomes and failure exit-code tests |
| Vision adapter | Vision-specific callback parameters are not explicitly forwarded | Verified image-question flow or corrected adapter |
| Dependency reproducibility | Several Python packages and optional images are not pinned to immutable revisions | Compatible lock/digest policy and clean build |
| Backup scope | Identity DB, uploads and CLI index state are missing/excluded | Full state inventory and separate-host recovery drill |
| Restore validation | Only latest snapshot is restored, despite separate backup groups | Restore every required group and test access/query |
| Configuration | Environment-specific literals and distributed defaults remain | Central validated settings plus regression checks |
| Scan wrappers | Chained commands can finish with a success message after earlier failures | Per-command exit checks and report validation |

The backlog is prioritized in [Roadmap](ROADMAP.md). Future scale, uptime and legal-readiness documents specify acceptance gates rather than claiming these gaps are resolved.

## Capacity and compliance evidence

No million-user load test, continuous uptime measurement, provider-quota validation, whole-system restore timing, clinical validation or compliance certification was performed in this release. Those are separate funded and scoped validation activities. Public targets and equations are in [Scalability](SCALABILITY.md) and [Reliability](RELIABILITY.md).
