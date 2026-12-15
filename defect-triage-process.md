# Defect Triage Process

A consistent process for assessing, prioritizing, and resolving defects so release decisions are based on shared understanding of risk.

## Severity definitions

Severity describes the impact of the defect on users and the business.

| Severity | Definition | Example |
| --- | --- | --- |
| Blocker | Critical functionality is unusable; no workaround | Users cannot sign in or complete checkout |
| Critical | Major functionality is broken or data is at risk | Incorrect calculations, data loss, security exposure |
| Major | Important functionality is impaired; a workaround may exist | A key workflow fails intermittently |
| Minor | Limited impact on functionality or usability | Cosmetic issues, confusing copy, minor layout problems |

## Priority definitions

Priority describes how urgently the defect should be fixed, considering severity, release timing, and business impact.

| Priority | Meaning |
| --- | --- |
| Urgent | Fix immediately; blocks release or affects production users |
| High | Fix in the current iteration or before the next release |
| Medium | Schedule in an upcoming iteration |
| Low | Fix when convenient; batch with related work |

Severity and priority are related but not identical: a minor defect on a high-visibility page may be high priority, while a severe defect in a rarely used admin path may be scheduled deliberately.

## Reporting a defect

A good defect report includes:

- Clear title summarizing the problem and where it occurs
- Steps to reproduce, expected result, and actual result
- Environment, build/version, and test data used
- Screenshots, logs, or recordings where helpful
- Initial severity assessment and any known workaround

## Triage cadence

- **Daily during active test cycles and release windows** — QA lead, product, and engineering review new defects, confirm severity/priority, and assign owners.
- **Regularly during normal development** — review the backlog, close stale or duplicate defects, and re-prioritize based on current risk.
- **Immediately for production incidents** — blocker and critical defects found in production are triaged as soon as they are reported.

## Response expectations by severity (generic SLA guidance)

Adapt these expectations to your support model and publish the agreed version for your team.

| Severity | Acknowledgement | Resolution expectation |
| --- | --- | --- |
| Blocker | Immediate, during business hours and on-call where applicable | Fix or workaround as the top priority; release is held until resolved or formally risk-accepted |
| Critical | Same business day | Fix before the next release, or earlier via hotfix if production is affected |
| Major | Next triage session | Scheduled in the current or next iteration |
| Minor | Next triage session | Backlog, addressed as capacity allows |

## Escalation path

- QA Lead raises unresolved blocker/critical defects to the QA Manager and engineering lead.
- If a release is at risk, escalate to product leadership with a clear statement of user impact, options, and the QA recommendation.
- Risk acceptance for shipping with known defects is recorded in the [Release Readiness Checklist](release-readiness-checklist.md) sign-offs.
- Production defects follow the incident management process, with QA supporting verification of the fix.

## Closure

- Fixes are verified in a production-like environment before closure.
- Regression tests are added for blocker and critical defects where practical.
- Root cause and prevention actions are noted for recurring defect patterns.
