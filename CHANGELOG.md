# Changelog

## 2026-09-24 — Open-source documentation and publication safeguards

- Rewrote every existing README and the deployment checklist.
- Added a public handbook for architecture, frontend/backend integration, configuration, operation, testing, security, legal/privacy readiness and third-party notices.
- Added a staged roadmap to 1M+ simultaneous sessions with explicit workload assumptions, capacity equations, provider demand, failure tests and cost controls.
- Defined proposed 99%, 99.9% and 99.95% availability objectives with measurement and recovery requirements.
- Added contribution, support, vulnerability-reporting and issue/PR guidance.
- Added a safe environment example and expanded private-file/report exclusions.
- Added security CI based on the local security template, with pinned action revisions and paid model review disabled.
- Corrected the Nginx health location to set its content type without overriding inherited security headers.
- Published known integration gaps and the scope of validation in [Verification](docs/VERIFICATION.md).

This update publishes source and documentation. It does not deploy a live service, demonstrate million-user capacity, or establish a hosted SLA.
