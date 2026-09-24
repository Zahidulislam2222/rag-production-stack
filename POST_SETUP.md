# Deployment acceptance checklist

Use this after the [setup preflight](docs/GETTING_STARTED.md). This is a checklist to execute, not a record of completed deployment tests.

## Before exposing the deployment

- [ ] Resolve the integration gaps in [Verification](docs/VERIFICATION.md).
- [ ] Validate the selected identity schema, ingress domain and certificate paths.
- [ ] Confirm model/provider settings, embedding compatibility and approved spend limits.
- [ ] Review all bind mounts and scanner targets.
- [ ] Validate Compose privately without printing interpolated secrets.
- [ ] Record the intended Git revision, image digests and rollback artifact.
- [ ] Compare deployed files/artifacts against local and resolve unexpected drift.

## Application and access

- [ ] Default services start and remain healthy.
- [ ] Anonymous requests to protected routes are denied or redirected appropriately.
- [ ] Authentication, MFA, logout, expiry and recovery behave as intended.
- [ ] UI assets and API requests work through the configured subpath.
- [ ] Direct backend ports are restricted to the intended trust boundary.
- [ ] A synthetic document can be ingested and queried with correct citations.
- [ ] An unauthorized identity cannot access the document or derived answers.
- [ ] Deletion removes retrievability and invalidates relevant caches.
- [ ] Failure/cancellation behavior is visible and bounded.
- [ ] Default administrator credentials are replaced.

## Operations

- [ ] Metrics targets return valid metrics.
- [ ] Logs arrive without sensitive content and retention is effective.
- [ ] Trace spans appear for an actual representative request.
- [ ] Dashboards load the intended provisioned data sources.
- [ ] A test alert reaches a real operator and resolves.
- [ ] Certificate renewal and service reload are exercised.
- [ ] Full backup coverage and off-host recovery are tested.
- [ ] Recovery point/time and known omissions are recorded.
- [ ] Local and deployed hashes match for changed files.

## Operator readiness

- [ ] Security/privacy ownership and incident contacts are established.
- [ ] Applicable legal/vendor/license review is complete for this deployment.
- [ ] Availability indicators, error budget, quotas and cost alarms are configured.
- [ ] Load and quality results are published with their scope and limitations.
- [ ] Missing checks block the relevant capability claim.

See [Operations](docs/OPERATIONS.md), [Reliability](docs/RELIABILITY.md), [Testing](docs/TESTING.md), and [Legal readiness](docs/LEGAL_AND_PRIVACY.md).
