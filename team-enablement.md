# Team Enablement

How QA/SDET teams onboard, build automation, review each other's work, and grow. The goal is a team that improves quality outcomes, not just test counts.

## Onboarding plan for QA/SDET engineers

### Getting started

- Access to repositories, environments, test data, and tooling arranged before day one where possible.
- A named buddy or mentor for questions and pair testing/programming.
- Product walkthrough focused on critical user journeys and known risk areas.

### Early contributions

- Shadow exploratory testing sessions and defect triage.
- Pick up a small, well-scoped automation task with review support.
- Learn the CI/CD pipeline: how gates work, how to read failures, and how to report flaky tests.

### Growing ownership

- Own a feature area's test strategy, automation, and quality reporting.
- Present quality risks and release readiness updates to stakeholders.
- Contribute improvements to frameworks, standards, or this playbook.

## Automation standards

- **Test at the lowest effective level.** Prefer unit and API tests; reserve UI tests for critical journeys.
- **Readable tests.** Tests describe behavior in plain language; page objects or screen abstractions hide UI mechanics.
- **Independent and repeatable.** Tests create or reset their own data and can run in any order, in parallel.
- **Stable locators.** Prefer user-facing or test-specific locators over brittle structural selectors.
- **No arbitrary waits.** Wait for conditions and events, not fixed delays.
- **Meaningful assertions.** Assert on user-visible outcomes and business rules, not implementation details.
- **Clean failure output.** Failures include context, screenshots/logs where relevant, and a clear message.

## Code review practices

- Every automation change is reviewed by a peer before merge; framework changes get senior review.
- Reviewers check: Does the test protect against a real risk? Is it stable, readable, and at the right level? Does it follow team standards?
- Keep pull requests small and focused; link the requirement, defect, or risk being covered.
- Feedback is kind, specific, and about the code — not the person. Authors respond to or resolve every comment.
- AI-assisted code (including agentic workflows) follows the same review standards, with the author accountable for what merges.

## Mentoring approach

- Regular one-to-one conversations focused on growth goals, not only status.
- Pair testing and pair programming for complex or high-risk areas.
- Stretch assignments matched to career goals: strategy, framework design, performance, accessibility, or AI adoption.
- Internal knowledge sharing: demos, lunch-and-learns, and written guides so expertise is not siloed.
- Clear career paths for QA engineers, SDETs, and quality leaders, with expectations shared openly.

## AI adoption in QA

- Introduce AI tools (such as coding assistants, MCP integrations, and agentic workflows) for test design, test generation, failure analysis, and documentation.
- Guardrails: human review of generated tests, no sensitive data in prompts, and verification that generated tests actually fail when behavior breaks.
- Share prompts, patterns, and lessons learned with the team so adoption is consistent and safe.
