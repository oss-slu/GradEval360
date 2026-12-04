# Checkpoint Artifact Submission - Strategy Draft

## Artifact Identification

Checkpoint Catalog Item: **Strategy Draft**

Primary Artifact: **Product Strategy Draft and Community Strategy Draft** for GradEval360

## Submitted Files

- [Product Strategy Draft](../strategy/product-strategy.md)
- [Community Strategy Draft](../strategy/community-strategy.md)

## Rationale

We selected the Strategy Draft checkpoint because GradEval360 has moved from a greenfield setup into a defined Milestone 2 annual evaluation workflow. At this stage, the team needs more than implementation tickets: we need a shared product direction that explains which users the system serves, what workflow outcomes matter most, and which tradeoffs should guide future development.

This checkpoint also contributes directly to the project's community strategy. GradEval360 will likely continue across future teams, so the project needs durable strategy documents that help contributors understand the product purpose, user groups, near-term priorities, and onboarding needs. Drafting these strategies now makes the final product easier to complete because it turns current implementation decisions into reusable project memory and gives future contributors a clearer path into meaningful work.

## Product Strategy Summary

The product strategy aligns GradEval360 with the SLU GA Performance Portal vision: a centralized, single-sign-on platform that standardizes the annual Graduate Assistant evaluation process across units while allowing flexibility in evaluation instruments.

**Completed this semester:**
- Full 8-step annual evaluation workflow (`AwaitingExpectationSetting` through `AwaitingMentorFinalization` and `FinalEvaluated`) with role-scoped actions for GAs, mentors, and unit administrators.
- Okta SSO integration via Better Auth (with unit-scoped authorization via `user_units`) and in-app workflow notifications.
- Admin oversight tools, including role-scoped dashboard progress tiles, the Visualizations page (by academic year and unit), the GA Roster view, and Audit Logs.

**Future work for next semester:**
- **Mid-year check-in (Checkpoint B)** with student self-checks, mentor quick ratings, meeting confirmation, and guided improvement plans.
- **Confidential mentor feedback channel** stored separately and restricted strictly to the Dean's Office / Central Grad Ed.
- **Expanded 5-role permissions** (separating Program Directors, Dean's Office / Central Grad Ed, and System Admins) and university-wide reporting dashboards.
- **Template library & unit-specific forms**, goal libraries, artifact uploads, and `Unsatisfactory` rating safeguards.
- **Email alerts/reminders, Banner/Workday HR sync (or CSV import), and PDF/CSV exports.**

## Community Strategy Summary

The community strategy focuses on reducing contributor friction while the project is still early. Rather than treating community building as broad outreach first, the draft prioritizes onboarding, scoped issues, durable documentation, and user feedback loops. This matches the project's current maturity: contributors need clear setup, boundaries, and review expectations before the project can scale participation.

Key community priorities include:

- Maintain clear setup, contribution, architecture, and testing documentation.
- Use issue and PR templates to make contribution intake more consistent.
- Create curated `good first issue` work for new contributors.
- Gather feedback from GAs, mentors, and administrators to guide product decisions.
- Keep checkpoint artifacts in the repository so class deliverables also support future handoff.

## Feedback Plan

These drafts are intended to be reviewed before final strategy submission. Useful feedback should focus on:

- Whether the product goals match the client's highest-priority workflow needs.
- Whether the current workflow reflects real GA, mentor, and admin responsibilities.
- Which roadmap items should be prioritized before final delivery.
- Whether contributor onboarding is clear enough for future teams.
- Whether user feedback should change the product or community strategy before final polish.

## Evaluation Alignment

This artifact demonstrates substantive engagement with the Strategy Draft checkpoint by producing both required strategy drafts and tying them to the current state of the project. The documents are specific to GradEval360's implemented workflow, role model, testing strategy, and contributor needs, so they can directly inform final product development and future community handoff.
