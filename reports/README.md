# Local assessment reports

Generated reports belong here locally and are excluded from Git. They can contain resource identifiers, source excerpts, vulnerability details, private paths and personal data.

| Directory | Typical producers |
| --- | --- |
| `hipaa/` | Checkov, healthcare scanner, cloud assessment, interoperability tooling |
| `soc2/` | Trivy, ZAP and cloud assessment |
| `gdpr/` | Cloud assessment rule sets |
| Top-level logs | Backup script |

Folder names categorize intended assessment output. They are not evidence of certification, legal compliance or complete coverage.

## Evidence handling

Record the tool version, rule set, authorized target scope, date, result and remediation owner. Validate that a report was actually produced and is non-empty; a wrapper's success message may conceal earlier command failures.

Keep raw reports private with access and retention controls. Publish only reviewed summaries with identifiers, secrets, personal data and exploit details removed. Preserve enough context to distinguish findings, false positives and untested controls.

See [Security tooling](../security/README.md), [Legal and privacy readiness](../docs/LEGAL_AND_PRIVACY.md), and [Verification](../docs/VERIFICATION.md).
