# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Delivery Lead

### Role Summary
Delivery Leads oversee end-to-end delivery for a project or program, focusing on schedule, scope management, and cross-team coordination. This role is critical when managing complex, multi-team initiatives or programs.

### Responsibilities
- Maintain the delivery plan and milestone schedule
- Coordinate cross-team dependencies and track service-level agreements (SLAs)
- Drive weekly delivery syncs and surface risks to stakeholders
- Manage scope changes and mitigate schedule impacts
- Track blockers and escalate unresolved issues

### Goals
- Deliver milestones on schedule while maintaining quality
- Reduce cross-team coordination overhead
- Provide transparency into delivery health and risks

### Interactions
- Works with **Project Manager** to align timeline and resource needs
- Collaborates with **Technical Program Manager** on technical sequencing
- Escalates unresolved blockers to **Product Lead** and **Sponsor**
- Partners with **Engineering Manager** on capacity constraints

### Typical Communication
- Delivery sync meetings (weekly or bi-weekly)
- Status dashboards and burndown charts
- Risk and dependency escalation

---

## Technical Program Manager (TPM)

### Role Summary
Technical Program Managers focus on technical coordination across engineering teams and complex integrations. They ensure architectural alignment and manage technical dependencies.

### Responsibilities
- Own technical dependency tracking and integration plans
- Facilitate architecture and design coordination across teams
- Track technical debt and non-functional requirements (performance, scalability, security)
- Identify and mitigate technical risks
- Partner with engineers on sequencing and delivery approach

### Goals
- Reduce technical rework and integration issues
- Ensure architectural alignment across teams
- Accelerate resolution of cross-team technical blockers

### Interactions
- Partners with **Engineering Managers**, **Architects**, and **Developers** to sequence work
- Communicates technical constraints to **Product Manager** and **Project Manager**
- Works with **Security Engineer** on non-functional security and compliance requirements
- Collaborates with **Delivery Lead** on technical sequencing impact to schedule

### Typical Communication
- Architecture review meetings and design docs
- Technical dependency trackers and risk logs
- Cross-team coordination sessions

---

## Engineering Manager

### Role Summary
Engineering Managers are managerial owners for engineering teams, responsible for people development, capacity planning, and ensuring delivery quality. They bridge technical execution and program management.

### Responsibilities
- Manage team capacity, hiring needs, and skill development
- Ensure engineering best practices, code quality, and mentorship
- Coordinate release readiness with QA and Release Manager
- Support career development and technical growth of team members
- Participate in architectural decisions and technical planning

### Goals
- Build high-performing, sustainable engineering teams
- Deliver quality output that meets acceptance criteria
- Reduce burnout and support team growth

### Interactions
- Works with **Project Manager** on resourcing and sprint commitments
- Collaborates with **Developers** on technical estimates and capacity planning
- Partners with **Release Manager** and **QA Lead** on release coordination
- Engages with **Technical Program Manager** on technical dependencies and sequencing

### Typical Communication
- Sprint planning and capacity reviews
- One-on-ones and team retrospectives
- Release readiness and deployment coordination

---

## Product Operations

### Role Summary
Product Operations ensures repeatable product launch and operational processes are in place. This role bridges product, engineering, and go-to-market teams to enable smooth, predictable releases.

### Responsibilities
- Maintain rollout checklists, feature flags, and launch playbooks
- Coordinate with Support, Marketing, and Sales for release announcements
- Track operational runbooks and monitoring ownership
- Manage feature flag rollouts and gradual deployment strategies
- Validate post-launch operational health

### Goals
- Enable fast, safe, repeatable product launches
- Reduce launch-related incidents and customer impact
- Improve cross-functional coordination during releases

### Interactions
- Works with **Product Manager** and **Release Manager** to ensure smooth launches
- Coordinates post-launch feedback with **Data Analyst** and **Support Lead**
- Partners with **Developers** and **Engineering Manager** on feature flag management
- Engages with **Marketing** and **Sales** on go-to-market coordination

### Typical Communication
- Launch checklists and readiness reviews
- Feature flag rollout dashboards
- Post-launch retrospectives and incident reviews

---

## UX Researcher / Designer

### Role Summary
UX Researchers and Designers represent user needs through research, design, and validation. They ensure features are usable and solve real customer problems.

### Responsibilities
- Conduct user research and usability testing
- Provide design artifacts, wireframes, and acceptance criteria
- Validate solution quality and user satisfaction post-release
- Collaborate on accessibility and user experience standards
- Identify and propose UX improvements based on research

### Goals
- Ensure features are usable and solve real customer problems
- Reduce rework due to poor UX
- Build empathy for user needs across the team

### Interactions
- Partners with **Product Manager** to define success metrics and user personas
- Works with **Developers** on implementation details and design feasibility
- Collaborates with **QA Lead** on acceptance criteria and user testing
- Engages with **Support Lead** to gather user feedback and pain points

### Typical Communication
- Design reviews and feedback sessions
- User research findings and reports
- Usability testing results and recommendations

---

## Security Engineer

### Role Summary
Security Engineers ensure the project meets security and compliance requirements. They identify risks early and validate that security controls are implemented correctly.

### Responsibilities
- Conduct threat modeling and security reviews of designs
- Define security acceptance criteria and remediation steps
- Verify security fixes and validate test coverage
- Ensure CI/CD security scanning and dependency checks are in place
- Track and escalate critical security issues

### Goals
- Prevent security vulnerabilities from reaching production
- Build security practices into the development workflow
- Maintain compliance with relevant standards

### Interactions
- Reviews designs with **Technical Program Manager** and **Engineering Manager** to provide security acceptance criteria
- Escalates critical security risks to **Security on-call** and **Project Manager**
- Works with **Developers** on secure coding practices and remediation
- Partners with **Product Manager** on security-related user-facing changes

### Typical Communication
- Security review meetings and threat models
- Security acceptance criteria in issue descriptions
- Incident escalation and post-incident reviews

---

## Data Analyst

### Role Summary
Data Analysts own data instrumentation and measurement for success metrics. They provide insights to validate product decisions and guide iterations.

### Responsibilities
- Define event tracking, dashboards, and measurement plans
- Validate metric calculations and report key performance signals
- Support experiments and A/B testing analysis
- Provide post-release impact analysis and insights
- Identify data-driven optimization opportunities

### Goals
- Enable data-driven decision making
- Validate that features deliver expected business impact
- Accelerate learning cycles through rapid insights

### Interactions
- Works with **Product Manager** to define success metrics and OKRs
- Partners with **Developers** on event tracking implementation
- Provides insights to **Product Manager** and stakeholders on feature performance
- Collaborates with **Product Operations** on post-launch analysis

### Typical Communication
- Metrics definition and dashboarding sessions
- Data analysis reports and insights briefings
- Experiment design and result reviews

---

## Release Manager

### Role Summary
Release Managers coordinate the release lifecycle and runbook execution. They ensure releases are predictable, safe, and well-communicated.

### Responsibilities
- Own release checklist, rollback plan, and contingency procedures
- Schedule deployment windows and coordinate stakeholder communication
- Validate post-deploy verifications and health metrics
- Manage release notes and documentation
- Facilitate incident response and post-release retrospectives

### Goals
- Ensure releases are executed safely with minimal downtime
- Reduce release-related incidents and customer impact
- Maintain transparency into release status

### Interactions
- Works with **Engineering Manager**, **QA Lead**, **Product Operations**, and **Support Lead** during release
- Communicates release status and timelines to **Project Manager** and **Sponsor**
- Coordinates with **Data Analyst** for post-release metrics validation
- Partners with **Product Operations** on feature flag rollouts

### Typical Communication
- Release status meetings and coordination calls
- Release checklists and readiness reviews
- Post-release retrospectives and incident reports

---

## Support Lead

### Role Summary
Support Leads represent customer-facing support and ensure operational readiness. They bridge product/engineering and customers, providing critical feedback on product quality and usability.

### Responsibilities
- Prepare support playbooks, triage guidance, and FAQ documentation
- Coordinate knowledge transfer and on-call coverage for release
- Track post-release incidents, trends, and customer feedback
- Feed critical customer issues to Product Manager for prioritization
- Support incident response and blameless retrospectives

### Goals
- Minimize customer impact and escalations
- Provide early feedback on product quality
- Build strong customer relationships through responsive support

### Interactions
- Works with **Product Operations** and **Release Manager** for launch readiness
- Feeds customer issues and trends to **Product Manager** for prioritization
- Collaborates with **Developers** on troubleshooting and bug reproduction
- Partners with **UX Researcher** to gather user feedback and pain points

### Typical Communication
- Release readiness and knowledge transfer sessions
- Incident response and escalation
- Customer feedback reports and trend analysis

---

## How these personas are used in the exercise

- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Refer to interaction sections to understand cross-functional dependencies and communication patterns.
- Use the responsibilities and goals to guide accountability during planning, execution, and incidents.
