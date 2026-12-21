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

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts and Requirements Leads translate business needs into clear, measurable requirements and acceptance criteria.

### Responsibilities
- Gather, analyze, and document business requirements
- Facilitate scope, prioritization, and trade-off discussions
- Define measurable acceptance criteria and traceability
- Identify process impacts and stakeholder needs
- Clarify ambiguous requirements throughout delivery

### Interactions with Existing Roles
- Work with Product Managers to align requirements with product value and roadmap priorities
- Partner with Project Managers to expose scope, dependency, and delivery risks
- Collaborate with Developers on feasibility and implementation details
- Help stakeholders validate that proposed outcomes address the business need

### Owned Artifacts or Decisions
- Approved requirements and traceability records
- Measured acceptance criteria and scope clarifications
- Business process impact assessments

### Escalation Points
- Escalate unresolved scope, priority, or benefit conflicts to the Product Manager and Project Manager
- Escalate blocked stakeholder decisions or changing requirements to the Project Manager for a documented decision

### Lifecycle Collaboration Example
During planning, the Business Analyst facilitates requirement clarification with stakeholders, partners with the Product Manager to confirm value and priority, and hands testable criteria to Developers and QA.

### Goals
- Ensure requirements are complete, testable, and understood
- Reduce rework caused by ambiguity or unclear acceptance criteria
- Maintain traceability from need to delivered outcome

### Typical Communication
- Requirements workshops and backlog refinement
- Business process flows, requirement documents, and acceptance criteria
- Scope and dependency updates in project status meetings

---

## UX Researchers / Designers

### Role Summary
UX Researchers and Designers investigate user needs and turn them into usable, accessible experiences that can be validated and delivered.

### Responsibilities
- Conduct user research and usability testing
- Map journeys, workflows, and content requirements
- Create prototypes, interaction designs, and accessibility guidance
- Evaluate solutions against user and usability outcomes

### Interactions with Existing Roles
- Collaborate with Product Managers to define problems and validate solutions
- Work with Developers to ensure designs are feasible and implemented accurately
- Partner with Project Managers on research, design, and validation schedules
- Include stakeholders in discovery and review when their input represents affected users

### Owned Artifacts or Decisions
- Research plans, findings, and usability recommendations
- Wireframes, prototypes, and interaction specifications
- Accessibility and experience acceptance criteria

### Escalation Points
- Escalate unresolved user needs or conflicting usability evidence to the Product Manager
- Escalate design, accessibility, or validation risks that affect scope or schedule to the Project Manager

### Lifecycle Collaboration Example
During discovery, the UX role tests assumptions with users, reviews findings with the Product Manager, and agrees implementation details with Developers and QA before delivery.

### Goals
- Improve usability, accessibility, and user adoption
- Replace assumptions with evidence from representative users
- Deliver designs that can be implemented consistently

### Typical Communication
- User interviews, testing sessions, and research readouts
- Design reviews and annotated prototypes
- Accessibility and usability acceptance criteria

---

## Technical Leads / Architects

### Role Summary
Technical Leads and Architects guide technical decisions, establish implementation patterns, and manage architectural risk.

### Responsibilities
- Define architecture and technical design approaches
- Identify technical dependencies, constraints, and risks
- Establish implementation and review conventions
- Guide technical spikes and high-impact design decisions

### Interactions with Existing Roles
- Work with Project Managers to plan technical dependencies and delivery sequencing
- Partner with Product Managers to assess trade-offs between product goals and technical constraints
- Mentor and support Developers on implementation decisions
- Coordinate with QA, Security, and operations roles on quality, threat, and reliability requirements
- Keep stakeholders informed of major technical risks or trade-offs

### Owned Artifacts or Decisions
- Architecture and technical design records
- Technical standards and decision records
- Significant technical dependency and risk assessments

### Escalation Points
- Escalate architectural or delivery trade-offs to the Product Manager and Project Manager
- Escalate unresolved cross-team technical ownership or major risk acceptance to project leadership and stakeholders

### Lifecycle Collaboration Example
During planning, the Technical Lead identifies architectural dependencies with the Project Manager, agrees trade-offs with the Product Manager, and establishes implementation guidance for Developers.

### Goals
- Create maintainable and scalable solutions
- Surface architecture risks early
- Keep implementation aligned with agreed technical standards

### Typical Communication
- Technical design documents and architecture reviews
- Estimation and planning discussions
- Dependency and risk updates

---

## QA Leads / Quality Champions

### Role Summary
QA Leads and Quality Champions define quality expectations, test strategy, and release readiness checks across the project lifecycle.

### Responsibilities
- Define test strategy, coverage, and entry and exit criteria
- Coordinate manual, automated, regression, and exploratory testing
- Facilitate defect triage and prioritization
- Promote testability and quality engineering practices

### Interactions with Existing Roles
- Collaborate with Product Managers and Business Analysts to align tests with acceptance criteria
- Partner with Developers on test automation, defect resolution, and reproducible validation
- Work with Project Managers to communicate quality risks and release readiness
- Coordinate with UX roles on usability and accessibility validation

### Owned Artifacts or Decisions
- Test strategy and coverage plans
- Defect severity and triage guidance
- Quality and release readiness reports

### Escalation Points
- Escalate unresolved requirement ambiguities or acceptance conflicts to the Product Manager and Business Analyst
- Escalate critical defects or quality gates that affect the release to the Project Manager and Technical Lead

### Lifecycle Collaboration Example
Before implementation, the QA Lead helps refine acceptance criteria with the Product Manager and Developers, then coordinates validation and release evidence with the Project Manager.

### Goals
- Detect defects early and prevent recurring failures
- Provide clear evidence of release quality
- Improve test automation and maintainable coverage

### Typical Communication
- Test plans and quality dashboards
- Defect triage and readiness reviews
- Test status updates in project reviews

---

## DevOps / SRE Leads

### Role Summary
DevOps and Site Reliability Engineering Leads ensure that software can be deployed, observed, operated, and recovered reliably.

### Responsibilities
- Define deployment, environment, and infrastructure approaches
- Establish observability, service-level, and operational readiness checks
- Coordinate release execution and rollback plans
- Participate in incident response and post-incident improvement

### Interactions with Existing Roles
- Partner with Technical Leads on architecture and service requirements
- Work with Developers on build, deployment, monitoring, and operational ownership
- Coordinate with Project Managers on release windows, operational dependencies, and launch readiness
- Support QA and Security roles with environments, testing controls, and remediation evidence

### Owned Artifacts or Decisions
- Deployment and environment standards
- Runbooks, dashboards, alerts, and service-level objectives
- Rollback and incident response plans

### Escalation Points
- Escalate deployment or production risks to the Project Manager and Technical Lead
- Escalate severe incidents or repeated reliability failures to project leadership and the accountable service owner

### Lifecycle Collaboration Example
During release planning, the DevOps/SRE Lead confirms operational dependencies with the Project Manager, validates monitoring with Developers, and executes the rollback-ready deployment.

### Goals
- Enable safe, repeatable releases
- Reduce mean time to detect and recover from incidents
- Maintain sustainable operational standards

### Typical Communication
- Release and rollback plans
- Service dashboards and operational readiness reviews
- Incident updates and post-incident actions

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads identify risks and ensure that project decisions meet security, privacy, and regulatory requirements.

### Responsibilities
- Review threat models and control requirements
- Define compliance evidence and security acceptance criteria
- Assess vulnerabilities and coordinate remediation priorities
- Support security reviews and release gates

### Interactions with Existing Roles
- Advise Technical Leads and Developers on secure design and implementation
- Partner with QA to ensure relevant controls are tested
- Work with Project Managers and Product Managers to escalate risks, deadlines, and trade-offs
- Provide stakeholders with clear summaries of residual risk and required approvals

### Owned Artifacts or Decisions
- Threat models and security or compliance assessments
- Control requirements and remediation plans
- Security or compliance release gate evidence

### Escalation Points
- Escalate unacceptable or unresolved risk to project leadership and accountable stakeholders
- Escalate schedule conflicts caused by required controls to the Project Manager and Product Manager

### Lifecycle Collaboration Example
During design, the Security/Compliance Lead reviews threats with the Technical Lead and Developers, coordinates validation with QA, and records residual risk for go/no-go decisions.

### Goals
- Reduce security and compliance exposure
- Resolve identified risks with accountable owners and timelines
- Make risk decisions visible and auditable

### Typical Communication
- Threat models and control matrices
- Security risk and remediation reviews
- Compliance evidence and release gate updates

---

## Change / Release Managers

### Role Summary
Change and Release Managers coordinate approvals, communications, and execution so releases are adopted safely and with clear ownership.

### Responsibilities
- Maintain the integrated release and change calendar
- Coordinate release approvals and communication plans
- Verify rollback, support, and stakeholder readiness
- Track post-release adoption or operational issues

### Interactions with Existing Roles
- Work with Project Managers on release milestones, scope, and stakeholder coordination
- Coordinate with DevOps/SRE Leads on deployment execution and rollback readiness
- Partner with Product Managers on messaging, feature timing, and customer impact
- Engage stakeholders to prepare affected teams and validate communications

### Owned Artifacts or Decisions
- Integrated release and change calendars
- Approvals, communications, and stakeholder readiness plans
- Release go/no-go and rollback recommendations

### Escalation Points
- Escalate unresolved release readiness or stakeholder impact concerns to the Project Manager and Product Manager
- Escalate failed approvals or operational go/no-go conflicts to project leadership

### Lifecycle Collaboration Example
Before launch, the Change/Release Manager confirms the plan with the Project Manager, coordinates execution with DevOps/SRE, and communicates readiness to affected stakeholders.

### Goals
- Complete releases with predictable timing and controlled risk
- Prepare users and support teams for change
- Maintain clear accountability across release activities

### Typical Communication
- Release plans and change calendars
- Stakeholder and customer communications
- Go/no-go reviews and post-release updates

---

## Customer / Stakeholder Advocates

### Role Summary
Customer and Stakeholder Advocates represent impacted users or organizational groups, helping the team validate needs, outcomes, and adoption concerns.

### Responsibilities
- Surface customer, policy, operational, or organizational needs
- Validate proposed solutions and communicate their impact
- Provide feedback on prioritization and release readiness
- Represent affected groups during decisions and retrospectives

### Interactions with Existing Roles
- Collaborate with Product Managers on needs, prioritization, and outcome validation
- Work with UX roles to participate in research and usability feedback
- Support Project Managers with communication needs and stakeholder dependencies
- Share implementation feedback with Developers and quality issues with QA

### Owned Artifacts or Decisions
- Stakeholder and customer feedback summaries
- User impact and adoption assessments
- Outcome acceptance feedback

### Escalation Points
- Escalate unresolved stakeholder needs or conflicting outcomes to the Product Manager and Project Manager
- Escalate adoption issues or unexpected operational impact for prompt delivery-team action

### Lifecycle Collaboration Example
During validation, the Customer/Stakeholder Advocate gathers affected-user feedback, shares priorities with the Product Manager, and records release concerns for the Project Manager.

### Goals
- Ensure decisions reflect affected users and stakeholder realities
- Improve adoption and reduce surprises from delivery changes
- Create a clear feedback path from stakeholders to delivery teams

### Typical Communication
- Stakeholder workshops and feedback sessions
- Outcome reviews and acceptance demonstrations
- Adoption updates and escalation of unresolved concerns

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

