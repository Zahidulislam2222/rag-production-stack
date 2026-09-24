# Contributing

Contributions are welcome through issues and pull requests. This is an MIT-licensed open-source reference stack; infrastructure and model usage for your own testing remain your responsibility.

## Before changing code

1. Check [Verification](docs/VERIFICATION.md) and [Roadmap](docs/ROADMAP.md).
2. Describe the problem and acceptance criteria or a failing reproduction.
3. Keep one coherent change per branch.
4. Identify configuration, privacy, compatibility and migration implications.
5. Use synthetic test data and explicitly approved provider/cloud budgets.

## Configuration and security

Keep secrets in private environment/secret-store inputs. Put deployment settings in reviewed configuration and maintained prompts/data in separate validated files. New application configuration should flow through a central typed settings boundary rather than scattered defaults.

Do not embed provider model names, endpoint defaults, prices, tenant limits or machine paths in business logic. Stable protocol syntax can remain in a dedicated protocol module. See [Configuration](docs/CONFIGURATION.md) for existing debt.

Never bypass a security finding with scanner suppression to make a build green. Fix it or explain the unresolved gate and block the affected release.

## Validation expectations

Run relevant tests, static/type/lint checks, security analysis and builds. Exercise the actual user flow for behavior changes. Report missing gates explicitly. Obtain independent review for nontrivial changes.

The [security workflow](.github/workflows/security.yml) checks history secrets, Python security and Semgrep rules. It uses standard GitHub-hosted runners for public repositories; paid model review is disabled.

The repository currently lacks a complete application test/type/build pipeline. Add meaningful regression coverage when implementing runtime fixes; see [Testing](docs/TESTING.md).

## Documentation

Update the affected component README and handbook pages with each behavior change. Mark proposals as proposed and attach dated evidence to measured claims. Preserve links and avoid duplicated configuration defaults.

Never submit private operational notes, credentials, local publications, scanner reports or real document corpora.

## Pull request checklist

- Problem and resulting behavior are clear.
- Acceptance criteria and verification evidence are included.
- Relevant docs and migration/rollback notes are updated.
- New dependencies exist upstream and have license/advisory review.
- Secret and source scans pass; limitations are reported.
- Screenshots and logs are scrubbed.
- Maintainer review is requested.

By contributing, you represent that you have the right to submit the work for distribution under this project's license. Preserve upstream attribution and applicable notices. No separate contributor license agreement is currently supplied.
