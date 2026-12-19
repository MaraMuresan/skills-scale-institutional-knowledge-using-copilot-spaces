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

## Scrum Master / Delivery Lead

### Role Summary
The Scrum Master or Delivery Lead facilitates team ceremonies, improves delivery flow, and helps remove impediments that block the team's commitments.

### Responsibilities
- Facilitate team-level delivery ceremonies such as standups, sprint planning, reviews, and retrospectives
- Identify and remove delivery blockers or escalate unresolved dependencies
- Promote healthy team practices, transparency, and continuous improvement
- Help the team maintain a sustainable pace and consistent Definition of Done

### Goals
- Improve delivery predictability and reduce avoidable cycle time
- Create an environment where risks and impediments are raised early
- Strengthen team ownership and learning

### Interactions with existing roles
- Works with the Project Manager to align schedules, dependencies, and delivery risks; the Project Manager retains kickoff and cross-project facilitation.
- Helps Developers and QA raise blockers, then coordinates escalation with dependent teams.
- Partners with the Product Manager to resolve priority or scope conflicts without undermining outcome ownership.

---

## UX / Design Lead

### Role Summary
The UX / Design Lead ensures that solutions are understandable, accessible, and valuable to users.

### Responsibilities
- Lead user research, journey mapping, information architecture, and interaction design
- Define and validate prototypes and design patterns
- Incorporate accessibility and usability requirements into acceptance criteria
- Maintain alignment across flows and releases

### Goals
- Improve usability and accessibility
- Reduce rework caused by unclear or unvalidated experiences
- Build a consistent, evidence-based product experience

### Interactions with existing roles
- Partners with Product Managers to translate customer needs and success metrics into validated design directions.
- Works with Developers during implementation to clarify behavior, states, and edge cases.
- Coordinates with QA/Testing on accessibility and usability acceptance criteria.

---

## Technical Lead / Architect

### Role Summary
The Technical Lead / Architect provides technical direction and identifies architectural risk across services, components, and integrations.

### Responsibilities
- Establish implementation patterns and technical standards
- Assess architectural options, dependencies, and trade-offs
- Support estimates and technical planning
- Review major designs and promote maintainable, observable solutions

### Goals
- Deliver reliable and maintainable systems
- Reduce cross-component risk and avoid premature or costly rework
- Build shared technical understanding across the team

### Interactions with existing roles
- Advises the Project Manager on technical dependencies and feasibility.
- Collaborates with Product Managers and stakeholders on trade-offs that affect scope or outcomes.
- Provides guidance and reviews to Developers, and coordinates with QA on testability and observability.

---

## Release / DevOps Lead

### Role Summary
The Release / DevOps Lead owns deployment readiness and the operational mechanics of reliable releases.

### Responsibilities
- Maintain CI/CD pipelines, deployment automation, and rollback procedures
- Coordinate release windows and operational readiness
- Improve monitoring, alerting, and release verification
- Support incident response and production recovery

### Goals
- Reduce deployment risk and recovery time
- Make releases repeatable, reversible, and observable
- Improve the handoff between development and operations

### Interactions with existing roles
- Works with Developers on build, deployment, instrumentation, and production diagnostics.
- Coordinates with QA/Testing on smoke tests and release acceptance.
- Partners with the Project Manager on release plans and stakeholder communications, and with Security on secure deployment controls.

---

## QA / Test Lead

### Role Summary
The QA / Test Lead defines quality strategy and coordinates testing activities across the project.

### Responsibilities
- Define test scope, priorities, environments, and ownership
- Coordinate unit, integration, end-to-end, accessibility, and regression testing
- Track quality risks and defect trends
- Confirm release readiness against acceptance criteria

### Goals
- Detect defects early and reduce escaped defects
- Make quality expectations clear and measurable
- Improve confidence in acceptance and release decisions

### Interactions with existing roles
- Partners with Developers on testability, automated coverage, and defect prevention.
- Works with the UX / Design Lead and Product Manager to validate usability and acceptance criteria.
- Provides quality signals to the Project Manager and supports go/no-go decisions with stakeholders.

---

## Security Lead

### Role Summary
The Security Lead identifies security and compliance requirements and advises the team on threat mitigation.

### Responsibilities
- Facilitate threat modeling and security reviews
- Define security acceptance criteria and secure implementation guidance
- Coordinate vulnerability scanning and remediation
- Support incident response and security communications

### Goals
- Reduce vulnerability exposure and compliance risk
- Integrate security decisions earlier in the delivery lifecycle
- Enable timely, responsible incident and remediation actions

### Interactions with existing roles
- Advises Developers and the Technical Lead on secure design and implementation.
- Works with the Release / DevOps Lead on deployment controls, scanning, and production safeguards.
- Raises material risks to the Project Manager and Product Manager for trade-off and escalation decisions.

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead turns project outcomes into measurable indicators and actionable insights.

### Responsibilities
- Define data requirements and instrumentation plans for success metrics
- Validate event and reporting accuracy
- Support experiment design and outcome analysis
- Identify trends and evidence that informs backlog decisions

### Goals
- Make outcome measurement reliable and actionable
- Shorten the cycle between delivery, observation, and iteration
- Improve data-informed prioritization

### Interactions with existing roles
- Partners with the Product Manager, who owns the outcome and success metrics, to instrument and interpret them.
- Works with Developers and the Technical Lead on telemetry, data quality, and privacy requirements.
- Shares findings with the Project Manager and stakeholders for decision-making and reporting.

---

## Support / Operations Lead

### Role Summary
The Support / Operations Lead represents operational and customer-support needs before and after release.

### Responsibilities
- Prepare support documentation, knowledge articles, and escalation paths
- Assess release impact on customers and support capacity
- Coordinate support readiness and post-release feedback
- Feed recurring customer issues and operational gaps into improvement work

### Goals
- Reduce support burden and time to resolve customer issues
- Improve operational readiness and customer communications
- Connect production experience back to product priorities

### Interactions with existing roles
- Coordinates with the Release / DevOps Lead on readiness, monitoring, and incident handling.
- Provides customer-impact feedback to the Product Manager for backlog and roadmap decisions.
- Works with the Project Manager on release communications and with Developers on known issues or defect resolution.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

