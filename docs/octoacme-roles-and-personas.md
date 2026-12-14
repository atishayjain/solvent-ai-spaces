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

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters and Delivery Leads facilitate delivery ceremonies, protect the team's focus, and help remove impediments. They coach the team in sustainable delivery practices and reinforce clear ownership.

### Responsibilities
- Facilitate sprint planning, reviews, retrospectives, and daily team rituals
- Identify and remove delivery blockers or escalate them through the Project Manager
- Improve team workflow, predictability, and continuous improvement
- Help the team maintain realistic commitments based on capacity
- Coordinate with the Project Manager on dependencies and delivery risks

### Goals
- Maintain a healthy, predictable delivery cadence
- Reduce cycle time and recurring impediments
- Build team self-management and accountability

### Typical Communication
- Daily standups and planning, review, and retrospective sessions
- Delivery impediment lists and team capacity updates
- Coordination with Product Managers on backlog readiness and priorities

---

## Business Analysts

### Role Summary
Business Analysts clarify business needs, analyze workflows and data, and translate stakeholder requirements into detailed, testable work.

### Responsibilities
- Gather and validate requirements with stakeholders
- Document business rules, workflows, dependencies, and process impacts
- Translate approved needs into acceptance criteria and supporting specifications
- Identify ambiguities or conflicting requirements early
- Support traceability from problem statement through implementation and validation

### Goals
- Improve requirement clarity and completeness
- Reduce rework caused by misunderstood or conflicting needs
- Ensure solutions reflect real business and user processes

### Typical Communication
- Requirements workshops and stakeholder interviews
- Backlog refinement and acceptance-criteria reviews with Product Managers
- Feasibility and testability discussions with Developers and QA/Test Leads

---

## QA / Test Leads

### Role Summary
QA and Test Leads own the test strategy and quality risk assessment. They ensure that acceptance criteria are testable and that release readiness is supported by appropriate evidence.

### Responsibilities
- Define test scope, approaches, environments, and quality gates
- Review acceptance criteria for testability and completeness
- Coordinate unit, integration, end-to-end, regression, and exploratory testing
- Track defects, quality trends, and unresolved release risks
- Advise Project Managers on quality milestones and blockers

### Goals
- Prevent defects and detect issues early
- Provide reliable evidence that work meets acceptance criteria
- Improve test coverage and reduce release uncertainty

### Typical Communication
- Test planning and defect reviews
- Acceptance-criteria workshops with Product Managers
- Implementation and debugging sessions with Developers
- Release-readiness reviews with Release Managers and Project Managers

---

## UX / Design Leads

### Role Summary
UX and Design Leads represent users throughout discovery and delivery. They lead research and design work that makes product behavior understandable, usable, and consistent.

### Responsibilities
- Plan and conduct user research and usability validation
- Create and maintain interaction, content, and visual design guidance
- Translate product outcomes into accessible, testable user experiences
- Communicate design decisions and constraints to delivery teams
- Validate implemented experiences against agreed designs and usability goals

### Goals
- Improve usability and customer outcomes
- Reduce design ambiguity and implementation churn
- Ensure accessibility and consistency across experiences

### Typical Communication
- Discovery and design reviews with Product Managers and stakeholders
- Design handoffs and feasibility discussions with Developers
- Usability acceptance reviews with QA/Test Leads

---

## Technical Leads / Architects

### Role Summary
Technical Leads and Architects set technical direction and help the team make maintainable, scalable, and secure implementation choices.

### Responsibilities
- Define or guide architectural decisions and engineering standards
- Identify technical, scalability, integration, and operational risks
- Review significant designs and implementation approaches
- Help Developers decompose complex work and estimate technical effort
- Coordinate technical tradeoffs with Product Managers and Project Managers

### Goals
- Maintain a reliable, secure, and evolvable system
- Reduce architectural risk and avoid avoidable rework
- Improve technical consistency and engineering quality

### Typical Communication
- Technical design and code reviews
- Architecture and dependency planning with Developers
- Risk and estimate reviews with Project Managers
- Scope and tradeoff discussions with Product Managers

---

## Release Managers / DevOps Leads

### Role Summary
Release Managers and DevOps Leads coordinate safe, repeatable releases and production operations. They ensure deployment and rollback processes are prepared before changes reach users.

### Responsibilities
- Maintain release plans, deployment automation, and rollback procedures
- Verify deployment readiness with QA, Developers, and operational stakeholders
- Coordinate release windows and post-deployment verification
- Manage release status and communicate schedule or operational risks
- Support production handoff and incident readiness

### Goals
- Reduce deployment risk and recovery time
- Increase release reliability and observability
- Make deployments repeatable and reversible

### Typical Communication
- Pre-release readiness reviews
- Deployment scheduling with Project Managers
- Handoff and verification coordination with Developers and QA/Test Leads
- Operational runbook reviews with Support / Operations Leads

---

## Security Leads

### Role Summary
Security Leads establish security requirements and guidance for project work. They help teams identify, prioritize, and mitigate security and compliance risks.

### Responsibilities
- Conduct or guide threat assessments and security reviews
- Define relevant security controls and compliance requirements
- Triage vulnerabilities and coordinate remediation priorities
- Participate in design and release gates for high-risk changes
- Help QA/Test Leads plan security and abuse-case testing

### Goals
- Reduce exposure to exploitable vulnerabilities
- Embed security into design and delivery decisions
- Maintain documented compliance and residual-risk decisions

### Typical Communication
- Threat modeling and security reviews with Technical Leads and Developers
- Vulnerability triage and remediation tracking with Project Managers
- Security test planning with QA/Test Leads

---

## Support / Operations Leads

### Role Summary
Support and Operations Leads represent operational readiness and customer support needs. They carry production insights and recurring issues back into delivery planning.

### Responsibilities
- Define support, monitoring, runbook, and on-call requirements
- Prepare support teams for releases and known operational changes
- Coordinate incident response, handoffs, and post-incident follow-up
- Aggregate customer feedback and recurring support trends
- Help Developers prioritize operational fixes and reliability improvements

### Goals
- Improve production supportability and recovery
- Reduce repeat incidents and support burden
- Keep customer and operational insights visible in prioritization

### Typical Communication
- Operational readiness and release handoffs with Release Managers
- Incident coordination and root-cause follow-up with Developers
- Customer and reliability feedback with Product Managers
- Scheduling and escalation updates with Project Managers

---

## Stakeholders / Sponsors

### Role Summary
Stakeholders and Sponsors provide business context, funding, priority, and formal decisions. They remain accountable for the value and constraints of the organization.

### Responsibilities
- Confirm business need and success expectations
- Approve major scope, priority, budget, and milestone decisions
- Provide timely domain context and remove organizational barriers
- Participate in governance and milestone reviews
- Accept or escalate material risks and unresolved tradeoffs

### Goals
- Protect business value and strategic alignment
- Enable timely decisions and resource availability
- Maintain accountability for outcomes and approved constraints

### Typical Communication
- Milestone reviews and executive or sponsor status updates
- Outcome and tradeoff discussions with Product Managers
- Escalations, risk reviews, and decision requests from Project Managers

---

## Responsibility and Interaction Guide

| Activity | Accountable or leading role | Key collaborators |
| --- | --- | --- |
| Business need and outcome | Product Manager | Stakeholder / Sponsor, Business Analyst |
| Delivery plan and risk coordination | Project Manager | Scrum / Delivery Lead, Technical Lead, QA / Test Lead |
| Backlog and acceptance criteria | Product Manager | Business Analyst, UX / Design Lead, QA / Test Lead |
| Architecture and technical direction | Technical Lead / Architect | Developers, Security Lead, Project Manager |
| User experience and usability | UX / Design Lead | Product Manager, Developers, QA / Test Lead |
| Quality strategy and release evidence | QA / Test Lead | Developers, Product Manager, Release Manager |
| Deployment and rollback readiness | Release Manager / DevOps Lead | Developers, QA / Test Lead, Support / Operations Lead |
| Security and compliance decisions | Security Lead | Technical Lead, Developers, QA / Test Lead |
| Operational support and incidents | Support / Operations Lead | Release Manager, Developers, Project Manager |
| Major scope, funding, and sponsor decisions | Stakeholder / Sponsor | Product Manager, Project Manager |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

