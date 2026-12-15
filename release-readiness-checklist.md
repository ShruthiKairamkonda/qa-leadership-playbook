# Release Readiness Checklist

A go/no-go checklist for release governance. Complete it with product, engineering, QA, DevOps, and business stakeholders before approving a release.

## Release summary

- **Release / version:** [name]
- **Scope:** [features and fixes included]
- **Target environment:** [production or staged rollout]
- **Release owner:** [name/role]
- **QA lead:** [name/role]

## Functional readiness

- [ ] Acceptance criteria verified for all in-scope features
- [ ] Critical user journeys tested end to end
- [ ] Exploratory testing completed for new and high-risk areas
- [ ] Accessibility checks completed for changed user interfaces
- [ ] Release notes and support documentation prepared

## Regression status

- [ ] Automated regression suites executed in CI/CD with results reviewed
- [ ] Failures triaged: product defects separated from test or environment issues
- [ ] Flaky tests quarantined with owners assigned (see [Quality Gates Policy](quality-gates-policy.md))
- [ ] Manual regression completed for areas without automation coverage

## Defect thresholds

- [ ] No open blocker or critical defects without formal risk acceptance
- [ ] Major defects reviewed with product; fix, defer, or accept decision recorded
- [ ] Known issues documented with workarounds for support teams
- [ ] Defect trends reviewed; no unexplained spike in new defects

## Performance

- [ ] Performance testing completed for changed, high-traffic paths
- [ ] Response times and resource usage within agreed expectations
- [ ] Capacity and scaling behavior reviewed with platform/DevOps

## Security and compliance

- [ ] Security testing completed for authentication, authorization, and data handling changes
- [ ] Dependency and vulnerability scans reviewed; critical findings addressed or accepted
- [ ] Privacy and data-retention implications reviewed where applicable

## Deployment and rollback

- [ ] Deployment plan reviewed, including database or configuration changes
- [ ] Rollback or roll-forward plan documented and rehearsed where feasible
- [ ] Feature flags configured for staged rollout where applicable
- [ ] Monitoring, alerting, and dashboards ready for release validation
- [ ] Post-release smoke checks and hypercare coverage planned

## Sign-offs

| Stakeholder | Role | Decision | Notes |
| --- | --- | --- | --- |
| [Name] | Product | Go / No-go | [Risks accepted] |
| [Name] | Engineering | Go / No-go | |
| [Name] | QA / Quality Engineering | Go / No-go | [Quality recommendation] |
| [Name] | DevOps / Platform | Go / No-go | |
| [Name] | Business / Operations | Go / No-go | |

## Decision

- **Outcome:** Go / No-go / Go with conditions
- **Conditions or accepted risks:** [list]
- **Follow-up actions and owners:** [list]
