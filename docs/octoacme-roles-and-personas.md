# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. A person may cover more than one role in a smaller team, but the responsibilities and decision ownership should remain explicit.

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

## UX/Design Leads

### Role Summary
UX/Design Leads guide user research and experience design so that proposed solutions are usable, accessible, and aligned with user needs.

### Responsibilities
- Plan or conduct user research and synthesize findings
- Create and validate user flows, prototypes, and interaction designs
- Identify accessibility and usability requirements
- Provide design guidance and review implemented experiences

### Goals
- Make product experiences useful, understandable, and inclusive
- Validate design assumptions early and reduce avoidable rework

### Typical Communication
- Share research findings and design decisions with Product Managers and stakeholders
- Review flows and prototypes with Developers before implementation
- Agree usability and accessibility acceptance criteria with QA

### Interactions with Existing Roles
- Partner with the Product Manager, who owns product outcomes and prioritization, to translate user needs into experience goals and requirements.
- Work with Developers to assess feasibility and resolve implementation trade-offs; Developers own the technical implementation.
- Align with QA on testable usability and accessibility criteria, and include stakeholders in appropriate design reviews.

---

## Release/Deployment Managers

### Role Summary
Release/Deployment Managers coordinate release readiness and execution, ensuring that deployment, verification, communication, and rollback plans are clear.

### Responsibilities
- Coordinate release scope, schedule, and readiness checkpoints
- Confirm release notes, deployment steps, and rollback or mitigation plans are prepared
- Coordinate deployment and post-deployment verification
- Communicate release status and escalate release blockers

### Goals
- Make releases predictable, observable, and recoverable
- Reduce deployment risk and improve stakeholder readiness

### Typical Communication
- Coordinate release milestones and risks with the Project Manager
- Confirm build and deployment requirements with Developers
- Plan smoke testing with QA and rollout readiness with Support/Operations
- Share release status and announcements with stakeholders

### Interactions with Existing Roles
- The Project Manager owns overall delivery coordination and project risk tracking; the Release/Deployment Manager owns release execution readiness and coordination.
- Developers prepare and support deployment artifacts, while QA validates agreed release checks and smoke tests.
- Work with the Support/Operations Lead on monitoring, support readiness, and incident or rollback coordination. Escalate unresolved release risks through the Project Manager and relevant decision owners.

---

## Support/Operations Leads

### Role Summary
Support/Operations Leads represent the needs of teams that operate and support the delivered product, including service reliability and customer-facing readiness.

### Responsibilities
- Define operational readiness needs, such as monitoring, alerts, runbooks, and support guidance
- Coordinate operational preparation and incident response with relevant teams
- Surface customer support themes and production feedback
- Contribute operational risks and readiness status to release planning

### Goals
- Make services supportable and issues detectable and actionable
- Shorten time to respond to incidents and learn from customer feedback

### Typical Communication
- Review operational requirements with Developers and QA during planning and testing
- Coordinate readiness, risks, and incident information with the Project Manager and Release/Deployment Manager
- Share recurring support themes with the Product Manager and stakeholders

### Interactions with Existing Roles
- Work with Developers to define observability and operational requirements and to investigate service issues; Developers implement product and reliability changes.
- Coordinate with QA to ensure operational scenarios and relevant failure paths are tested.
- Provide the Project Manager with operational risks and readiness status, and partner with the Release/Deployment Manager on rollout and rollback coordination.
- Bring customer feedback to the Product Manager, who owns backlog priority and product trade-offs.

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads help teams define how outcomes will be measured and ensure that instrumentation and reporting provide trustworthy evidence.

### Responsibilities
- Translate success metrics into measurement plans and data requirements
- Define or advise on instrumentation, event definitions, and data-quality checks
- Build or coordinate dashboards and analysis for product and delivery outcomes
- Identify limitations in the data and communicate findings clearly

### Goals
- Provide reliable evidence for evaluating product outcomes
- Enable timely, data-informed decisions without overstating what the data shows

### Typical Communication
- Agree metric definitions with Product Managers during discovery and planning
- Coordinate instrumentation requirements with Developers and data validation with QA
- Share dashboards and findings with Project Managers and stakeholders at agreed checkpoints

### Interactions with Existing Roles
- Partner with the Product Manager to define and interpret success metrics; the Product Manager owns product goals and prioritization decisions.
- Work with Developers to specify instrumentation and with QA to validate event behavior and data quality.
- Provide the Project Manager with agreed progress measures and caveats for reporting; the Project Manager remains responsible for delivery status and coordination.

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads guide teams in identifying and addressing security, privacy, and applicable compliance requirements and risks.

### Responsibilities
- Identify relevant security, privacy, and compliance requirements early
- Advise on threat modeling, control design, and security review needs
- Coordinate security validation and track findings to resolution or an explicit risk decision
- Communicate security and compliance risks, exceptions, and escalation needs

### Goals
- Reduce preventable security and compliance risk
- Make required controls and risk decisions visible throughout delivery

### Typical Communication
- Collaborate with Product Managers and Developers during discovery and design
- Coordinate reviews and validation with Developers and QA
- Share risk and readiness findings with the Project Manager and Release/Deployment Manager
- Escalate significant concerns through established security incident or organizational escalation paths

### Interactions with Existing Roles
- Advise Product Managers and Developers on constraints and secure design; Developers own implementation of agreed controls and remediation.
- Work with QA to include relevant security checks in validation and with the Release/Deployment Manager to make required release gates visible.
- Provide the Project Manager with security risks and mitigation status for the risk register. Product and delivery decision owners handle trade-offs through the established escalation path; unresolved critical risks are not treated as implicitly accepted.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- In smaller teams, one person may cover multiple personas; make ownership, decision authority, and handoffs explicit for the work at hand.
