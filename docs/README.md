# OctoAcme Project Management Docs

Welcome to the OctoAcme Project Management documentation. This folder contains the canonical process documents and guidance for how OctoAcme runs projects, manages teams, and delivers outcomes.

## Project Management Processes Summary

OctoAcme follows a structured, lifecycle-based approach to project management grounded in five core principles: **customer-first delivery**, **iterative development**, **clear ownership**, **data-informed decisions**, and **psychological safety**. 

### The Five-Phase Lifecycle

1. **Initiation**: Define the business need, success criteria, and secure stakeholder alignment. Create a lightweight Project One-pager and confirm team availability before moving to planning.

2. **Planning**: Transform an approved initiative into an actionable roadmap. Break work into shippable increments, identify dependencies, estimate scope, and define acceptance criteria and release milestones.

3. **Execution & Tracking**: Deliver work iteratively through sprints or milestones. Use a consistent team rhythm of daily standups (15 min), weekly syncs, and regular demos. Maintain a GitHub Projects board and keep pull requests small (≤400 lines) with clear acceptance criteria.

4. **Release & Deployment**: Standardize how features reach production. Follow a pre-release checklist to confirm acceptance criteria are met, CI is passing, security scans are clear, and rollback plans are documented. Deploy to staging first, run smoke tests, then deploy to production.

5. **Retrospective & Continuous Improvement**: Capture learnings after each sprint, release, or milestone. Convert action items into improvements and track their impact.

### Key Cross-Cutting Practices

- **Risk Management**: Maintain a risk register (ID, description, impact, likelihood, owner, mitigation). Review and update weekly. Escalate per defined paths: Team → PM → Product Lead → Sponsor.

- **Communication**: Provide regular updates via weekly PM-to-PdM syncs, twice-weekly standups, monthly stakeholder updates, and templated status reports. Use a single source of truth for project status.

- **Quality Assurance**: Unit tests for new logic, integration tests where applicable, end-to-end smoke tests before release, security scanning in CI, and manual QA for feature acceptance.

- **Roles & Ownership**: Each project has a named Project Manager (coordinates delivery, schedules, risks, communications) and Product Manager (defines outcomes, prioritizes backlog, measures success). Developers implement features and collaborate on design. QA/Testing validates quality. Stakeholders provide inputs and approvals.

## Documentation

- **[Project Management Overview](octoacme-project-management-overview.md)** — High-level introduction to OctoAcme's approach, principles, roles, artifacts, and communication cadence.

- **[Project Initiation](octoacme-project-initiation.md)** — How to validate and authorize new work, align stakeholders, and create a lightweight plan. Includes the Project One-pager template and initiation checklist.

- **[Project Planning](octoacme-project-planning.md)** — How to break work into shippable increments, identify dependencies, estimate scope, and create release plans. Includes backlog item and Definition of Done templates.

- **[Execution & Tracking](octoacme-execution-and-tracking.md)** — Guidance for day-to-day execution, team rhythms, PR workflows, quality practices, reporting, and blocker escalation.

- **[Risks & Communication](octoacme-risks-and-communication.md)** — How to identify, assess, mitigate, and monitor risks. Includes risk register template, stakeholder communication templates, and escalation paths.

- **[Release & Deployment](octoacme-release-and-deployment.md)** — Standardized release process, pre-release requirements, deployment checklist, rollback playbook, and release notes template.

- **[Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)** — How to run effective retrospectives, track action items, and embed continuous improvement into the culture.

- **[Roles & Personas](octoacme-roles-and-personas.md)** — Definitions of key personas (Developers, Product Managers, Project Managers) used throughout the process docs and exercises.

## How to Contribute

- **Propose edits via pull requests** to the relevant document in `docs/`.
- **For new process documents**, follow the naming convention `octoacme-<topic>.md` and link it from this README.
- **Use the issue template** `.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml` to request updates or additions to process docs. Include a rationale and suggested content.

## Getting Started

- **New to OctoAcme?** Start with [Project Management Overview](octoacme-project-management-overview.md) for a concise introduction.
- **Starting a new project?** Follow the [Project Initiation](octoacme-project-initiation.md) guide to validate your idea and secure approvals.
- **In the middle of execution?** Reference [Execution & Tracking](octoacme-execution-and-tracking.md) and [Risks & Communication](octoacme-risks-and-communication.md) for day-to-day guidance.
- **Preparing a release?** Use [Release & Deployment](octoacme-release-and-deployment.md) as your checklist.

---

**Last updated**: June 2026 | **Maintained by**: OctoAcme Project Management Community
