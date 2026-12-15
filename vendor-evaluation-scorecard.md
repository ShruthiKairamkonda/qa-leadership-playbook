# Vendor Evaluation Scorecard

A criteria table for evaluating QA tools and vendors — test automation platforms, device/browser services, test management tools, AI testing tools, or delivery partners.

## How to use this scorecard

- Agree the criteria and their relative importance with engineering, product, security, and procurement stakeholders before demos begin.
- Score each vendor qualitatively (Strong / Adequate / Weak) with evidence from a hands-on proof of concept, not sales material alone.
- Record risks, assumptions, and total cost of ownership alongside feature fit.

## Evaluation criteria

| Category | Criteria | What to look for | Vendor A | Vendor B | Notes |
| --- | --- | --- | --- | --- | --- |
| Functional fit | Coverage of required testing types (UI, API, mobile, performance, accessibility) | Supports your stack and critical journeys without workarounds | | | |
| Functional fit | Test authoring and maintenance | Readable tests, stable locators, easy refactoring, version control friendly | | | |
| Integration | CI/CD integration | Native integration with your pipeline; quality gate support | | | |
| Integration | Ecosystem fit | Works with your issue tracker, reporting, and observability tools | | | |
| Reliability | Execution stability | Low flakiness, clear failure diagnostics, parallel execution | | | |
| Reliability | Performance and scale | Handles peak suite volume within pipeline time expectations | | | |
| AI capabilities | AI assistance quality | Useful test generation/failure analysis with human review guardrails | | | |
| AI capabilities | Data handling for AI features | Clear policy on prompts, training data, and retention | | | |
| Security & compliance | Data security | Encryption, access controls, SSO, audit logs | | | |
| Security & compliance | Compliance posture | Relevant certifications and data residency options | | | |
| Usability | Learning curve | Time for QA/SDET engineers to become productive | | | |
| Usability | Reporting and insights | Actionable quality reporting for leads and stakeholders | | | |
| Support | Vendor support | Responsiveness, documentation quality, community, roadmap transparency | | | |
| Commercial | Total cost of ownership | Licensing, infrastructure, migration, training, and exit costs | | | |
| Commercial | Contract flexibility | Term length, scaling terms, termination and data export rights | | | |
| Delivery (for services) | Team quality and continuity | Relevant expertise, retention, knowledge transfer practices | | | |
| Delivery (for services) | Governance | Reporting cadence, quality gates, escalation path | | | |

## Proof of concept checklist

- [ ] Pilot on a representative, high-risk user journey — not only a demo app
- [ ] Integrate with the real CI/CD pipeline and quality gates
- [ ] Measure suite stability and maintenance effort qualitatively with the team
- [ ] Security and privacy review completed
- [ ] Exit plan confirmed: tests and data remain portable if you switch tools

## Decision record

- **Decision:** [selected vendor/tool or no change]
- **Rationale:** [summary of scoring and trade-offs]
- **Risks and mitigations:** [list]
- **Review date:** [revisit the decision on a regular cadence]
