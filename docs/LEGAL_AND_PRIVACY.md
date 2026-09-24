# Open-source legal and privacy readiness

This document is an operational review guide. Applicable duties depend on jurisdiction, data, contracts, deployment role, and use case. Obtain qualified review for the operator's actual service before publishing binding legal policies or processing regulated data.

## Project license versus operated service

The repository is open source under [MIT](../LICENSE). The license allows use, modification, and redistribution subject to its notice requirements and includes warranty/liability terms. Read the [canonical MIT text](https://opensource.org/license/mit).

The project does not operate a hosted customer service through this repository. It does not supply an operator privacy notice, customer contract, data-processing agreement, availability warranty, or certification. Organizations deploying it must establish those documents for their own service.

Third-party applications, containers, parser dependencies, models and datasets retain their own terms. Repository licensing does not grant rights to uploaded documents, provider services or training material.

## Responsibility map

| Party | Responsibilities to resolve |
| --- | --- |
| Project maintainers | Accurate documentation, license notices, review process, vulnerability coordination |
| Deployment operator | Lawful processing, notices, access policy, security operations, retention, contracts and incident response |
| Organization uploading documents | Authority to upload/process/share content and assign access |
| Model/cloud provider | Contractual service and data-handling obligations agreed with the operator |
| Contributor | Right to contribute code/docs/test data; preservation of upstream attribution |

Avoid imposing new use restrictions through a documentation page that contradict the MIT license. An operator may separately establish lawful acceptable-use rules for its hosted service.

## Data inventory and lifecycle

Before deployment, record the purpose, owner, legal basis where required, sensitivity, storage location, retention period, recipients and deletion procedure for:

- User identity, authentication events and session metadata.
- Original uploads, extracted text/images, chunks, embeddings and graph entities.
- Questions, retrieved passages, prompts, generated answers and feedback.
- Logs, traces, audit records, scan reports, backups and provider-side records.

Treat embeddings and indexes as potentially sensitive derived data. Inventory what leaves the deployment for parsing, embeddings, generation and telemetry. Verify provider retention, training use, subprocessors, location and deletion commitments from the selected service contract.

## Privacy controls an operator must implement

| Requirement | Engineering evidence |
| --- | --- |
| Purpose and data minimization | Document why each field is collected; avoid document bodies in logs |
| Access control | User/tenant/document policy enforced before retrieval and download |
| Retention | Configured deadlines for primary, derived, cached and backup data |
| Deletion | Traceable deletion job covering sources, vectors, graph, cache and replicas |
| Access/export requests | Identity-verified export with scope, format and completion record |
| Backup handling | Document delayed expiry and deletion replay after restore |
| Incident response | Triage, containment, evidence protection and applicable notification workflow |
| Vendor processing | Reviewed contract, region and subprocessors; limited credentials |

For GDPR-related deployments, assess controller/processor roles, lawful basis, transparency, data-subject rights, international transfers, and whether a DPIA or DPO is required. [European Commission guidance](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en) explains the principles; the specific deployment determines applicability.

Do not adopt a universal retention duration or breach-notification deadline from this template. The operator's obligations and record types govern those decisions.

## Healthcare and regulated use

HIPAA applicability depends on whether covered entities/business associates handle protected health information in the arrangement. Cloud processing may require a business associate agreement and a risk-based safeguards program; see [HHS cloud guidance](https://www.hhs.gov/hipaa/for-professionals/special-topics/health-information-technology/cloud-computing/index.html).

FHIR validation checks interoperability and resource conformance. A passing FHIR test, Checkov rule set, Prowler report, or pattern scanner is not a HIPAA compliance determination or an ONC certification.

Before any clinical use, assess patient safety, human review, intended-use restrictions, clinical validation and applicable medical-device rules with qualified specialists. This reference stack is not documented as a validated clinical decision product.

SOC 2 concerns an organization's controls and independent attestation; installing security tools does not produce an attestation. Keep evidence of control ownership, operation, remediation and assessment scope.

## AI governance

Assess whether the deployment is a model provider, system provider, deployer, or another role under applicable AI rules. Open-source status does not settle every obligation. The EU distinguishes general-purpose model obligations and system responsibilities; consult the [Commission's AI Act overview](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) and current implementation guidance.

Document intended use, supported languages, limitations, evaluation datasets, model/provider versions, human escalation, output labeling and foreseeable misuse. Apply additional review to consequential decisions and sensitive populations.

## Content rights and acceptable use

Operators should require users to have authority to process uploaded material, define access and sharing rules, and provide a lawful complaint/removal process. Avoid exposing copyrighted source passages beyond the rights available for that use.

An operator's acceptable-use policy should address unauthorized access, malware uploads, credential theft, abusive automation and unlawful content. Keep enforcement and appeal processes clear. These are hosted-service policy considerations, not additional terms attached to this repository's MIT grant.

## Documents needed before an operator launch

- Privacy notice identifying the actual operator, purposes, recipients, rights and contact route.
- Terms of service or customer agreement where applicable.
- Data-processing/vendor agreements, subprocessors, and residency decisions.
- Retention/deletion schedule and request-response procedure.
- Security incident and legally reviewed notification plan.
- Accessibility requirements and test results appropriate to the users.
- Regulatory applicability assessment and evidence register.
- Verified dependency/model/data licensing inventory.
- Any promised support terms or SLA, with measured indicators and remedies.

Do not publish completed legal templates with invented company names, addresses, compliance status or commitments. This repository supplies the technical readiness map; the operator supplies its verified facts.
