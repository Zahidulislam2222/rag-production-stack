# Public documentation

This handbook describes the source-defined baseline and the engineering plan for a larger service. Proposed targets are accompanied by implementation and validation gates.

| Document | Questions it answers |
| --- | --- |
| [Getting started](GETTING_STARTED.md) | What must I configure and verify before startup? |
| [Architecture](ARCHITECTURE.md) | Where do the frontend, backend, identity, and data boundaries sit? |
| [Configuration](CONFIGURATION.md) | Which settings are required, and where are they owned? |
| [API and client integration](API_AND_CLIENTS.md) | How should a browser or service integrate with this version? |
| [Security design](SECURITY_DESIGN.md) | What threats, controls, and security tests matter? |
| [Legal and privacy readiness](LEGAL_AND_PRIVACY.md) | Which obligations and operator decisions need review? |
| [Scalability](SCALABILITY.md) | How is 1M+ simultaneous-user capacity designed and tested? |
| [Reliability](RELIABILITY.md) | How are uptime, error budgets, and recovery defined? |
| [Operations](OPERATIONS.md) | How are deployment, observability, incidents, and backups handled? |
| [Testing and evaluation](TESTING.md) | What makes a release or capacity claim acceptable? |
| [Roadmap](ROADMAP.md) | What changes first, and what evidence unlocks each phase? |
| [Verification](VERIFICATION.md) | What was checked, and what remains unresolved? |
| [Third-party notices](THIRD_PARTY_NOTICES.md) | How should upstream licenses and dependencies be reviewed? |

Repository policies: [Security reporting](../SECURITY.md), [Contributing](../CONTRIBUTING.md), [Support](../SUPPORT.md), [License](../LICENSE), [Changelog](../CHANGELOG.md).

## Reading paths

- **Evaluator:** root README → Architecture → Verification → Roadmap.
- **Operator:** Getting started → Configuration → deployment checklist → Operations → Reliability.
- **Developer:** API and clients → Security design → Testing → Contributing.
- **Product, privacy, or procurement reviewer:** Legal and privacy → Third-party notices → Reliability → Scalability cost model.

## Documentation maintenance

Use source paths and dated test evidence for present capabilities. For future features, specify the responsible role, dependency, acceptance test, and required evidence. Update the relevant document and changelog together when behavior changes. Keep credentials, private assessments, personal data, and internal deployment details out of public examples.
