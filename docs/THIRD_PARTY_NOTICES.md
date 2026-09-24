# Third-party dependencies and notices

The repository's [MIT license](../LICENSE) applies to repository-authored material. It does not relicense upstream applications, transitive dependencies, models, datasets, fonts or container base images.

This is a dependency review map, not a complete license inventory or SBOM. Before distributing a built deployment, generate an inventory from the exact resolved image digests and installed packages; retain their applicable license/notice texts.

| Component family | Upstream reference | Review scope |
| --- | --- | --- |
| LightRAG | [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) | Application, UI, dependencies and image |
| RAG-Anything | [HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything) | Framework, parsers, OCR and optional extras |
| Nginx | [nginx.org](https://nginx.org/) | Image, modules and configuration compatibility |
| Authelia | [Authelia](https://www.authelia.com/) | Identity application and dependencies |
| Prometheus / Alertmanager | [Prometheus](https://prometheus.io/) | Servers and exporters |
| Grafana / Loki | [Grafana projects](https://grafana.com/oss/) | Selected edition, plugins and redistribution terms |
| Jaeger | [Jaeger](https://www.jaegertracing.io/) | Tracing components and storage |
| SonarQube | [SonarSource](https://www.sonarsource.com/) | Selected edition and plugins |
| Checkov / Trivy / Prowler | [Checkov](https://www.checkov.io/), [Trivy](https://github.com/aquasecurity/trivy), [Prowler](https://github.com/prowler-cloud/prowler) | Scanner packages, rules, data and images |
| OWASP ZAP | [ZAP](https://www.zaproxy.org/) | Scanner and add-ons |
| HAPI FHIR / Inferno | [HAPI](https://hapifhir.io/), [Inferno](https://github.com/onc-healthit/onc-certification-g10-test-kit) | Servers, validators and test-kit dependencies |
| Redis | [Redis](https://redis.io/) | Exact version/distribution license; do not infer from product name |
| Certbot / Restic | [Certbot](https://certbot.eff.org/), [Restic](https://restic.net/) | Certificate and backup tooling |
| Model SDKs / providers | Selected SDK and service terms | SDK license, model license, usage terms and data processing |

## Release inventory fields

Record component, exact version/digest, origin, license identifier where verified, copyright/notice location, direct/transitive status, distribution method, vulnerability status, and review owner.

Do not label the entire assembled runtime “MIT” merely because this repository uses MIT. Check copyleft, attribution, modification, source-offer, trademark and service-specific requirements for the actual artifacts you distribute.

## Contributions and examples

Contributors must have the right to contribute their work and preserve required third-party notices. Use synthetic or appropriately licensed test documents. Do not copy private customer data or proprietary code into examples.
