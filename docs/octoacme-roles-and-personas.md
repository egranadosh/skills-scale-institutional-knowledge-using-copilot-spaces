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

### Interactions with Other Roles
- Work with **Product Managers** to clarify priorities, acceptance criteria, and trade-offs.
- Coordinate with **Project Managers** on estimates, dependencies, delivery status, and risks.
- Collaborate with **QA Engineers / Quality Champions**, **UX/UI Designers**, **Security/Compliance Leads**, and **Release/Operations Managers** on quality, usability, security, and release readiness.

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

### Interactions with Other Roles
- Align **Developers** on requirements and feasible implementation.
- Work with **Project Managers** on scope, priorities, dependencies, and delivery decisions.
- Incorporate input from **Customer/Stakeholder Representatives**, **UX/UI Designers**, **QA Engineers / Quality Champions**, and **Security/Compliance Leads**.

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

### Interactions with Other Roles
- Coordinate delivery plans and risks with **Developers**.
- Translate priorities and trade-offs with **Product Managers**.
- Include **QA**, **UX/UI**, **Security/Compliance**, **Release/Operations**, and customer or stakeholder perspectives in plans, reviews, escalations, and retrospectives.

---

## QA Engineer / Quality Champion

### Role Summary
QA Engineers and Quality Champions define and maintain the test strategy, quality gates, and evidence needed to verify that solutions meet requirements and quality standards.

### Responsibilities
- Define test strategy, coverage, quality gates, and verification evidence
- Coordinate test planning and defect triage
- Support automation and exploratory testing
- Validate acceptance criteria and identify quality risks

### Goals
- Prevent defects and reduce release risk
- Ensure test coverage reflects user and business risk
- Provide objective quality status and evidence

### Typical Communication
- Test plans and quality reports
- Defect triage and release readiness reviews
- Acceptance criteria reviews and regression updates

### Interactions with Other Roles
- Partner with **Developers** on testability, defect fixes, and automation.
- Help **Product Managers** turn requirements into measurable acceptance criteria and clarify quality trade-offs.
- Coordinate with **Project Managers** on testing dependencies, quality risks, and release status.
- Work with **Release/Operations Managers** to validate rollout and rollback readiness.

---

## UX/UI Designer

### Role Summary
UX/UI Designers lead user research, interaction design, accessibility, and usability validation so proposed solutions meet user needs and can be implemented consistently.

### Responsibilities
- Conduct or synthesize user research
- Create interaction flows, prototypes, and design specifications
- Advocate for usability, accessibility, and design consistency
- Validate designs and implementations against user needs

### Goals
- Improve usability and accessibility
- Reduce rework caused by unclear or unsuitable designs
- Ensure the delivered experience matches the validated design

### Typical Communication
- Design reviews and critiques
- Research findings and usability test reports
- Design specifications and implementation guidance

### Interactions with Other Roles
- Collaborate with **Product Managers** to understand customer needs, prioritize research, and align success measures.
- Work with **Developers** on feasible implementation, interaction details, and design review.
- Coordinate with **Project Managers** on design dependencies, reviews, and delivery timelines.
- Seek feedback from **Customer/Stakeholder Representatives** and validate quality with **QA Engineers / Quality Champions**.

---

## Security/Compliance Lead

### Role Summary
Security/Compliance Leads establish control requirements, assess security and regulatory risks, and support safe, auditable project delivery.

### Responsibilities
- Identify security, privacy, and compliance requirements
- Review threats, controls, exceptions, and residual risk
- Support audit evidence and required approvals
- Advise teams on secure implementation and operational practices

### Goals
- Reduce security and compliance exposure
- Make control requirements clear and actionable
- Demonstrate readiness for audit and review

### Typical Communication
- Risk assessments and control reviews
- Security findings and remediation plans
- Exception requests and approval records

### Interactions with Other Roles
- Advise **Developers** on secure design and implementation and review remediation work.
- Help **Product Managers** evaluate product trade-offs and privacy or compliance constraints.
- Work with **Project Managers** to track security dependencies, approvals, and escalation decisions.
- Coordinate with **Release/Operations Managers** on deployment controls and monitoring.

---

## Release/Operations Manager

### Role Summary
Release/Operations Managers plan and coordinate deployments, environments, operational readiness, monitoring, and rollback across the delivery lifecycle.

### Responsibilities
- Plan release windows and deployment activities
- Coordinate environments, configuration, and release artifacts
- Verify monitoring, support, and rollback readiness
- Facilitate operational reviews and incident follow-up

### Goals
- Complete releases safely and predictably
- Minimize downtime and unresolved operational risk
- Improve observability and recovery capabilities

### Typical Communication
- Release plans and go/no-go checklists
- Deployment status and operational readiness reports
- Incident reviews and rollback procedures

### Interactions with Other Roles
- Work with **Developers** on release artifacts, configuration, observability, and recovery fixes.
- Coordinate release scope and customer communication with **Product Managers**.
- Align release schedules, dependencies, risks, and stakeholder updates with **Project Managers**.
- Partner with **QA Engineers / Quality Champions** on evidence and with **Security/Compliance Leads** on operational controls.

---

## Customer/Stakeholder Representative

### Role Summary
Customer/Stakeholder Representatives provide domain context, validate priorities, and represent affected users or business units throughout planning and delivery.

### Responsibilities
- Share customer, business, or operational needs
- Provide domain expertise and representative scenarios
- Review priorities, proposed solutions, and outcomes
- Surface concerns and feedback to delivery teams

### Goals
- Keep solutions grounded in real needs
- Improve stakeholder alignment and adoption
- Reduce the risk of solving the wrong problem

### Typical Communication
- Discovery and prioritization sessions
- Reviews of demos, prototypes, and outcomes
- Feedback summaries and stakeholder updates

### Interactions with Other Roles
- Work with **Product Managers** to clarify needs, validate priorities, and measure outcomes.
- Provide realistic scenarios and feedback to **Developers** and **UX/UI Designers**.
- Coordinate decisions and communications with **Project Managers**.
- Participate with **QA Engineers / Quality Champions** in acceptance and usability validation where appropriate.

---

## Role Assignment and Accountability

One person may perform more than one role, and some roles may be shared across team members or specialists. Assignments should be explicit for each project, while the responsibility remains focused on outcomes rather than job titles. Existing roles remain accountable for delivery: Developers deliver the solution, Product Managers own product direction and priorities, and Project Managers coordinate delivery. The additional personas clarify supporting ownership and reduce gaps in quality, usability, compliance, operations, and stakeholder input.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Use the role interactions and accountability boundaries to clarify handoffs in planning, execution, release, and retrospectives.
