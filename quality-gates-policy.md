# Quality Gates Policy

Quality gates are automated checks in the CI/CD pipeline that must pass before code merges or a release proceeds. Gates protect users from regressions while keeping feedback fast for developers.

## Principles

- Gates should be fast, reliable, and owned by the team that maintains the code.
- A failing gate means stop and investigate — not retry until green.
- Gate thresholds are agreed with engineering and product leadership and reviewed regularly.
- Every gate failure should be actionable: clear output, logs, and an owner.

## Gate types

### Unit test gate

- Unit tests run on every pull request and must pass before merge.
- New business logic is expected to arrive with unit tests.

### API and contract test gate

- API and contract tests validate service behavior and backward compatibility.
- Breaking contract changes require explicit review from consuming teams.

### UI and end-to-end test gate

- A lean suite covering critical user journeys runs before merge or before release, depending on pipeline design.
- UI tests focus on journeys that cannot be validated at lower levels.

### Static analysis and security gate

- Linting, type checks, and dependency/vulnerability scans run on every pull request.
- Critical security findings block merge until fixed or formally accepted.

### Code coverage gate (concept)

- Coverage is a signal, not a goal. Use it to spot untested areas, not to chase a number.
- Teams agree a coverage floor appropriate to the codebase and prevent coverage from regressing on changed code.
- Review coverage alongside test quality: meaningful assertions matter more than lines executed.

## Flaky-test quarantine policy

- A test that passes and fails without code changes is treated as a defect in the test suite.
- Flaky tests are quarantined promptly: removed from the blocking gate, clearly labeled, and assigned an owner.
- Quarantined tests still run in a non-blocking mode so their behavior stays visible.
- Owners fix, rewrite, or delete quarantined tests; long-quarantined tests are reviewed in suite health checks and removed if they no longer protect against real risk.
- Retrying a failed gate without investigation is discouraged; retries should be visible in reporting.

## Gate override process

Overrides are exceptions, not a routine path around failing checks.

- The person requesting an override documents the failing gate, the reason, and the risk of proceeding.
- Approval comes from the QA lead and the engineering lead (or their delegates).
- The override, approvers, and follow-up actions are recorded on the pull request or release record.
- A follow-up task is created to fix the root cause before the next release.
- Repeated overrides of the same gate trigger a review of the gate itself: fix the tests, the pipeline, or the threshold.

## Ownership and review

- QA/SDET engineers own gate design and suite health; developers own the tests for their code.
- Review gate performance, flakiness, and override frequency in regular quality reviews.
- Retire gates that no longer catch real defects; add gates where escaped defects show a gap.
