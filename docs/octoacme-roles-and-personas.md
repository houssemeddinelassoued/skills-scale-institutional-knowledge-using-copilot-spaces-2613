# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

Roles are assigned based on project scope and team size; not every project needs a separate person for each role. A person may cover multiple roles, but teams should make ownership and decision-making responsibilities explicit.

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

## Technical Leads / Engineering Leads

### Role Summary
Technical Leads guide engineering decisions and coordinate the technical approach needed to deliver the agreed product outcomes.

### Responsibilities
- Set or recommend architecture and implementation direction
- Identify technical risks, constraints, and dependencies
- Support design reviews, code quality, and engineering standards
- Coordinate technical work and help resolve engineering blockers

### Goals
- Keep the solution secure, reliable, maintainable, and fit for purpose
- Make technical trade-offs visible early enough to inform planning

### Typical Communication
- Technical designs and architecture decision records
- Engineering planning, reviews, and dependency discussions
- Risk and feasibility updates with product and project leads

### Collaboration with Existing Roles
- Partner with the Product Manager (PdM) to assess feasibility and explain technical trade-offs without taking over product prioritization.
- Guide Developers through implementation and review while enabling shared ownership of code quality.
- Work with the Project Manager (PM) to identify technical dependencies, estimates, and delivery risks; keep the PM informed of material changes.
- Coordinate with QA/Testing on testability and technical quality risks, and with Stakeholders when technical decisions affect commitments or constraints.

---

## UX/UI Designers and User Researchers

### Role Summary
UX/UI Designers and User Researchers investigate user needs and shape usable, accessible experiences. Depending on the team, design and research may be separate responsibilities or combined in one role.

### Responsibilities
- Plan and conduct user research or usability evaluation
- Create user flows, interaction designs, and prototypes
- Document design rationale and accessibility considerations
- Validate designs with users and incorporate evidence into iterations

### Goals
- Ensure solutions address user needs and are understandable and accessible
- Reduce usability risks before and after implementation

### Typical Communication
- Research findings and design reviews
- User flows, prototypes, and design specifications
- Usability feedback with product, engineering, and QA/Testing

### Collaboration with Existing Roles
- Work with the PdM to connect user needs and research evidence to product goals and priorities.
- Coordinate with Developers and Technical Leads to assess feasibility and preserve design intent during implementation.
- Partner with QA/Testing to define usability and accessibility checks, and with the PM to plan research and design milestones.
- Share relevant findings with Stakeholders while the PdM remains accountable for product decisions.

---

## Business Analysts

### Role Summary
Business Analysts clarify business needs and translate them into actionable requirements, process descriptions, and acceptance criteria.

### Responsibilities
- Elicit and document stakeholder needs and business rules
- Map workflows, clarify terminology, and identify gaps or exceptions
- Help define requirements and acceptance criteria with the product team
- Trace requirements to planned work and flag scope changes or dependencies

### Goals
- Reduce ambiguity and rework by making needs and assumptions explicit
- Ensure delivered work can be assessed against agreed requirements

### Typical Communication
- Requirements and process documentation
- Workshops and stakeholder interviews
- Backlog refinement and acceptance-criteria reviews

### Collaboration with Existing Roles
- Partner with the PdM to ensure requirements support product outcomes; the PdM retains prioritization and product-scope decisions.
- Work with Stakeholders to understand needs and confirm shared understanding.
- Clarify requirements with Developers and QA/Testing so implementation and verification are aligned.
- Coordinate with the PM to surface scope impacts, dependencies, and decisions that could affect the plan.

---

## Delivery Facilitators / Scrum Masters (where applicable)

### Role Summary
Delivery Facilitators help teams use effective planning and collaboration practices, and make blockers visible. This role may be useful for teams using Scrum or another structured delivery cadence.

### Responsibilities
- Facilitate planning, standups, retrospectives, and other agreed team ceremonies
- Help the team identify and address blockers and process friction
- Encourage clear work intake, collaboration, and continuous improvement
- Track agreed improvement actions and raise unresolved impediments

### Goals
- Support a sustainable, predictable team cadence
- Help the team resolve impediments and improve how it works

### Typical Communication
- Team ceremonies and working agreements
- Blocker and improvement-action tracking
- Coordination with the PM on delivery cadence and escalations

### Collaboration with Existing Roles
- Coordinate with the PM on schedules, dependencies, and escalation paths; facilitation does not transfer the PM's delivery, risk, or stakeholder-accountability responsibilities.
- Help Developers and QA/Testing coordinate work and surface blockers without directing technical or quality decisions.
- Work with the PdM to prepare clear, prioritized work for team planning.
- Support team retrospectives and communicate relevant actions to Stakeholders through the PM or agreed channels.

---

## Release / DevOps Engineers

### Role Summary
Release / DevOps Engineers support the automation, environments, and operational practices needed to deliver software safely and reliably.

### Responsibilities
- Build and maintain deployment automation and delivery pipelines
- Support environment readiness, configuration, and release procedures
- Improve deployment observability, reliability, and recovery practices
- Document operational readiness requirements and rollback steps

### Goals
- Make releases repeatable, observable, and recoverable
- Reduce deployment risk and improve delivery flow

### Typical Communication
- CI/CD pipeline and environment documentation
- Release-readiness and deployment coordination
- Operational risks, monitoring, and rollback plans

### Collaboration with Existing Roles
- Work with Developers and Technical Leads on pipeline changes, environment needs, and operational design.
- Coordinate with QA/Testing on environment readiness and release verification; QA/Testing retains responsibility for its validation activities.
- Partner with the PM on release timing, dependencies, and escalation of deployment risks.
- Share operational constraints with the PdM and Stakeholders so release decisions and expectations are informed; product and project decision ownership remains with the PdM and PM respectively.

---

## Support / Operations Representatives

### Role Summary
Support / Operations Representatives bring customer-support and live-service needs into planning, release readiness, and post-release learning.

### Responsibilities
- Identify support workflows, service expectations, and operational requirements
- Review user-facing guidance, support documentation, and escalation paths
- Help prepare teams for launch and communicate known issues or changes
- Share recurring customer issues and operational feedback for follow-up

### Goals
- Make new or changed services supportable and understandable
- Shorten the path from customer feedback or incidents to appropriate follow-up

### Typical Communication
- Support-readiness reviews and runbooks
- Release notes, known-issue updates, and escalation procedures
- Customer feedback and post-release operational reviews

### Collaboration with Existing Roles
- Work with the PdM and Stakeholders to communicate customer impact and identify feedback relevant to product outcomes.
- Coordinate with Developers and QA/Testing on supportability, known issues, runbooks, and verification of operational scenarios.
- Partner with the PM on launch readiness, communications, and incident follow-up, and raise service risks through agreed escalation paths.
- Provide operational evidence to the team without taking over product prioritization or the PM's coordination responsibilities.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Select and assign personas according to project needs; when roles are combined, explicitly retain ownership for their responsibilities and decisions.
