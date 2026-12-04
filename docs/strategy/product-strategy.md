# Product Strategy Draft

## Product

GradEval360 (GA Performance Portal) is a centralized, single-sign-on performance management platform for Saint Louis University Graduate Assistants. Designed as institutional infrastructure rather than a single-unit tool, it standardizes the annual GA evaluation lifecycle while preserving flexibility for different units and GA roles (teaching, research, administrative, and mixed appointments).

## Problem

SLU's Graduate Assistants play critical roles across teaching, research, and administrative functions, yet evaluation practices vary widely across units. Without a central platform, the Associate Provost for Graduate Education, deans, and program directors lack visibility into completion rates, mentoring consistency, and documentation gaps—creating inequitable student experiences and institutional risk. Mentors, GAs, and administrators need a shared workflow to set clear expectations, exchange structured feedback, and maintain auditable evaluation records.

## Target Users

- **Graduate Assistants (GAs)** who need to review job expectations, add personal SMART goals, complete self-evaluations, acknowledge final evaluations, and (in future phases) submit mid-year check-ins and confidential mentor feedback.
- **Mentors / Supervisors** who need to establish work plans and expected hours, finalize expectations and end-of-year timelines, conduct evaluations, and document support or improvement plans.
- **Program Directors / Graduate Coordinators & Unit Administrators** who need program- and unit-level visibility into completion status, GA rosters, audit trails, flagged concerns, and final sign-off control.
- **Dean's Office / Central Graduate Education** (future phase) who need school/college and university-wide completion dashboards, aggregated outcome reporting, and exclusive access to confidential mentor feedback.
- **System Administrators & Future Project Teams** who need configurable templates, role/unit mappings, and a maintainable codebase that can scale across semesters.

## Product Goals

- Standardize the university-wide annual GA evaluation process while allowing unit- and role-specific form flexibility.
- Establish clear expectations and documented work plans (duties, weekly hours, expected outputs, and SMART goals) at the start of each appointment.
- Support structured, development-focused mentoring across start-of-appointment, mid-year check-in, and end-of-year evaluation checkpoints.
- Provide transparent, role-appropriate visibility and centralized reporting dashboards at unit, school/college, and university levels.
- Enable confidential, non-retaliatory feedback channels for GAs to share mentoring experiences with the Dean's office.
- Keep shared schemas, workflow transitions, and tests stable enough for future teams to extend cleanly.

## Completed Work (This Semester)

The current implementation delivers the core Milestone 2 annual evaluation foundation:

- **End-to-End 8-Step Annual Workflow**:
  `AwaitingExpectationSetting -> ExpectationSet -> AwaitingMentorFinalization -> AwaitingSelfEvaluation -> SelfEvaluationCompleted -> MentorEvaluationCompleted -> AwaitingSignOff -> FinalEvaluated`
- **Role-Based Access & Okta SSO**:
  - University Okta single sign-on via Better Auth, keeping auth tables separate from app-domain `users` and unit-scoped `user_units`.
  - Role-scoped views and permissions for `GA`, `Mentor`, and unit-scoped `Admin`.
- **Expectation Setting & Self/Mentor Evaluation**:
  - Mentor expectation setting with job category, weekly hours, responsibilities, expected outputs, SMART goals, and expectations meeting date.
  - GA review and acknowledgment with 1–3 personal goals and optional comments.
  - Mentor finalization of expectations and scheduling of the `endOfYearStartDate` gate for self-evaluation.
  - GA self-evaluation (goal progress, strengths, challenges, additional comments) and mentor evaluation (1–5 ratings across Communication, Dependability, Initiative, and Quality of work, narrative feedback, overall summary, and final meeting date).
  - Two-step administrator sign-off preparation (decision and notes) and final acknowledgment to `FinalEvaluated`.
- **Dashboards, Reporting & Oversight**:
  - Role-scoped dashboard with summary tiles (appointments in scope, completed evaluations, completion percentage), status breakdown, and pending queues.
  - Admin **Visualizations** page with academic year and unit filters, progress tiles, and an Appointments by Status chart.
  - Admin **GA Roster** view and endpoint for tracking GAs within scope.
  - Admin **Audit Logs** page recording key workflow actions (up to 200 recent entries) with search, user, and date-range filtering.
- **In-App Notifications & Documentation**:
  - In-app `NotificationBell` for workflow transitions.
  - Comprehensive user guide, status enum reference, threat model, Okta smoke test guide, and contributor onboarding docs.

## Strategic Decisions

- Use a status-driven workflow so each actor only sees actions that match the current stage and role.
- Keep validation rules in shared Zod schemas (`shared/`) so client and server contracts stay aligned.
- Separate Better Auth identity tables from application-domain `users` and `user_units` to support clean SSO and unit-level authorization.
- Store flexible evaluation payloads in JSONB while keeping appointment ownership, unit scope, and status as structured relational fields.
- Keep workflow transformation logic in testable `.logic.ts` helpers instead of burying business rules inside Express handlers or React components.

## Future Work (Next Semester Roadmap)

Guided by the SLU GA Performance Portal specification, next semester's priorities expand the MVP into a full university-wide platform:

1. **Mid-Year Check-In & Improvement Plans (Checkpoint B)**:
   - Add the mid-year progress review (Dec/Jan) with a GA short self-check (goal progress, successes/challenges, Likert items on workload, clarity, and support) and mentor progress note with quick rating (`On track` / `Some concerns` / `Significant concerns`).
   - Add check-in meeting confirmation, "At risk / Needs review" dashboard flags, and a guided improvement plan workflow (goals, supports, timeline) with automatic Program Director notification.
2. **Confidential Mentor Feedback Channel**:
   - Build an optional post-sign-off feedback prompt for GAs stored in a separate database table/channel decoupled from the main evaluation record.
   - Restrict access strictly to the Dean's Office / Central Grad Ed (never visible to mentors or program directors), include Likert and open-text items plus non-retaliation and Title IX/HR/Ombuds links, and provide a Dean dashboard for aggregated patterns and intervention review.
3. **Expanded 5-Role Permissions & Oversight Dashboards**:
   - Evolve the current `Admin` role into distinct **Program Director / Graduate Coordinator**, **Dean's Office / Central Grad Ed**, and **System Admin** roles.
   - Add school/college side-by-side program comparisons and Associate Provost / Provost year-over-year trend dashboards.
4. **Template Library & Unit-Specific Evaluation Forms**:
   - Support "Process Consistency + Form Flexibility" with ready-to-use templates by GA category/level (teaching, research, admin, doctoral vs. master's), unit-customizable forms, goal libraries, and UI best-practice guidance sidebars.
5. **Enhanced End-of-Year Safeguards & Artifacts**:
   - Support GA artifact uploads/links (e.g., teaching evals, reports, posters, manuscripts), core GA competency ratings, and structured overall outcomes (`Satisfactory`, `Satisfactory with noted areas for improvement`, `Unsatisfactory`) with renewal/non-renewal recommendations.
   - Enforce `Unsatisfactory` safeguards (required documentation of prior concerns or late-emerging explanation, confirmation that the student was informed, and PD/Dean escalation) plus post-meeting student sign-off comments acknowledging receipt.
6. **Email Alerts, Data Feeds & Exports**:
   - Upgrade from in-app-only notifications to automated email reminders and overdue/escalation alerts.
   - Add Banner/Workday HR appointment data sync (with interim CSV upload by Grad School/HR for term setup).
   - Enable PDF export of evaluations for personnel files and CSV export for Audit Logs.
7. **Workflow Polish & Technical Debt**:
   - Support draft saving before final step submission, resolve or remove the placeholder "Final evaluation" option in the start-appointment menu, and expand end-to-end test coverage.

## Risks and Open Questions

- **Stakeholder Validation**: The 8-step workflow and upcoming mid-year/unsatisfactory rules should be validated with representative GAs, mentors, program directors, and the Associate Provost's office.
- **JSONB vs. Structured Reporting**: JSONB payloads enable rapid iteration, but cross-unit outcome distributions, competency analytics, and year-over-year Provost reporting may require promoting key fields to relational columns.
- **Privacy & Governance for Confidential Feedback**: Strict access controls, audit logging, and data separation are critical so confidential mentor feedback cannot be inferred or exposed to mentors or program directors.
- **HR/SSO Integration Dependencies**: Nightly Banner/Workday feeds and institutional group-based role mapping depend on SLU IT coordination; CSV import provides an interim bridge.
- **Unit-Level Variation**: Final sign-off and form customization requirements may differ across schools and colleges and must be configurable without fragmenting the core workflow.

## Success Measures

- All 8 current workflow statuses operate reliably end-to-end with automated test coverage and Okta SSO.
- Next semester delivers the mid-year check-in, confidential feedback channel, 5-role permissions, and PDF/CSV exports.
- GAs, mentors, program directors, and deans can identify next actions and completion status without external instructions.
- Units can adopt standard templates or approved unit-specific instruments without losing university-wide reporting consistency.
- Future contributors can set up the project, follow existing `.logic.ts` and Zod patterns, and ship changes safely.
