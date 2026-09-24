# Security design and threat model

## Assets and trust boundaries

Protect original documents, derived indexes, questions, outputs, identity state, provider credentials, audit records and backups.

Relevant boundaries are browser→ingress, ingress→identity/application, application→tenant data, parser→untrusted upload, application→model provider, operators→control plane, and CI→repository/dependencies. The baseline is a reference configuration; controls need end-to-end testing.

## Threats and required controls

| Threat | Control to implement or verify | Test |
| --- | --- | --- |
| Unauthorized document access | Enforce document/tenant policy before retrieval, downloads, citations and cache hits | Cross-user and cross-tenant negative tests |
| Prompt injection in documents | Treat retrieved text as untrusted data; separate instructions; restrict tools and outbound actions | Malicious-document evaluation set |
| Sensitive prompt/log leakage | Minimize provider payloads; redact logs; scope retention and access | Canary data absent from logs and unrelated responses |
| Unsafe rendered answers | Escape/sanitize content, restrict links and active HTML | Script/HTML payloads in sources and generated answers |
| Parser exploitation | Isolated workers, non-root runtime, file limits, patching and quarantine | Malformed files, archive bombs, oversized pages |
| SSRF and remote ingestion | Allowlisted schemes/destinations, private-address blocking, redirect validation | Internal-address and redirect bypass cases |
| Model resource exhaustion | Authenticated quotas, token limits, deadlines, bounded queues and budget controls | Burst, long-input and cancellation tests |
| Supply-chain compromise | Reviewed versions/digests, dependency inventory, provenance and scanning | Reproducible build and advisory review |
| Credential exposure | Private secret injection, rotation, history/tree scanning | Deliberate fake-secret test in an isolated fixture |
| Auth bypass through alternate route | Restrict published ports, trusted headers, internal auth path | Direct-port and forged-header tests |

The [OWASP GenAI project](https://genai.owasp.org/initiative/owasp-top-10-for-llm-and-genai/) informs the AI-specific risk categories. An authentication proxy alone does not provide document-level authorization.

## Controls visible in source

Nginx defines TLS protocol policy, security headers, an IP request limit, and protected locations. Authelia examples express deny-by-default access and a two-factor rule. Most core application ports bind to loopback. Nginx drops capabilities and adds a limited set back.

These controls are not uniform across every container. The source does not establish all-container read-only filesystems, mandatory MFA on every route, production secret rotation, or verified tenant isolation.

## Deployment hardening gate

1. Verify HTTPS certificate trust, renewal and redirect behavior.
2. Exercise login, logout, expiry, revocation, MFA and recovery.
3. Deny access to protected routes when identity is unavailable.
4. Verify application authorization independently of proxy authorization.
5. Restrict admin interfaces to the intended operators.
6. Validate file sizes/types, timeouts, outbound destinations and parser isolation.
7. Use least-privilege filesystem and cloud permissions.
8. Verify dependency advisories and supported versions before release.
9. Test alert delivery and secret-redacted incident evidence.
10. Verify encrypted, access-controlled off-host recovery.

Use synthetic assessment data. Cloud and active API scanners must target only resources the operator is authorized to assess. A read-only Docker socket mount does not make the Docker API read-only; treat socket access as highly privileged.

## Secrets and publication

Never place credentials, identity databases, private keys, generated reports, backup contents or real documents in the public repository. Scan both the proposed tree and Git history. No scan proves the absence of every sensitive value.

If exposure is suspected, revoke/rotate affected credentials first, identify consumers, and coordinate history cleanup as required. GitHub's [sensitive-data removal guide](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) explains why deleting a current file does not remove older copies.

## Coordinated reporting

Use [SECURITY.md](../SECURITY.md). Keep exploit details and personal data out of public issues. Security support is community-maintained; no response-time guarantee is established by this repository.
