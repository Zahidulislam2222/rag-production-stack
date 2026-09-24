# Security and assessment tooling

The stack includes optional assessment tools; scanner availability does not certify a deployment.

| Tool | Scope / caution |
| --- | --- |
| Checkov | Terraform/IaC checks against an explicitly selected source mount |
| Trivy | Container vulnerability assessment; verify trusted version and advisory status |
| Prowler AWS/GCP/Azure | Scoped cloud posture assessment using authorized read-only credentials |
| OWASP ZAP | API security testing; verify the target OpenAPI document and authorization first |
| Healthcare scanner | Pattern-based source checks; review false positives and coverage |
| HAPI FHIR | FHIR resource validation |
| Inferno | Interoperability test kit with separate worker, Redis and validator services |
| SonarQube | Static analysis service in the default Compose set |

Select individual services after reviewing configuration. Do not start all scan-profile services together. Scan targets include legacy deployment-specific literals; an environment file does not override a literal the command never reads.

The [Inferno setup script](inferno/setup.sh) clones or pulls upstream code. Review and pin the revision before building. The [healthcare scanner](healthcare-scanner/scanner.sh) searches patterns rather than proving application controls.

Use synthetic data and only authorized targets. Raw results belong in private [reports](../reports/README.md). See [Security design](../docs/SECURITY_DESIGN.md), [Legal readiness](../docs/LEGAL_AND_PRIVACY.md), and [Security reporting](../SECURITY.md).
