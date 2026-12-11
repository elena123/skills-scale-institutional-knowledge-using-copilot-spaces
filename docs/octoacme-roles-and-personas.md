# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

Roles may be combined or shared in smaller projects, but each responsibility and decision should have a clear owner. The personas below describe common contributions, not mandatory staffing for every project.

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

## QA / Test Engineers

### Role Summary
QA / Test Engineers help the team prevent and detect defects and verify that a product meets agreed acceptance criteria and quality expectations.

### Responsibilities
- Define a risk-based test approach and identify test coverage needs
- Validate acceptance criteria through appropriate manual and automated testing
- Record, prioritize, and communicate defects and quality risks
- Contribute to release readiness by reporting test results and unresolved quality concerns

### Goals
- Give the team timely, reliable evidence about product quality
- Find important issues before release and reduce regressions
- Make quality expectations and gaps visible

### Typical Communication
- Test plans, test results, and defect reports
- Acceptance-criteria reviews with the Product Manager
- Release-readiness updates with the Project Manager and Release / Operations Owner

### Interactions with Existing Roles
- Work with Developers to make features testable, automate checks, and investigate and fix defects
- Clarify acceptance criteria and expected behavior with the Product Manager
- Coordinate test scope, timing, blockers, and quality risks with the Project Manager
- Share verification results and remaining concerns with the Release / Operations Owner before deployment

---

## UX / Product Designers and Researchers

### Role Summary
UX / Product Designers and Researchers investigate user needs and shape usable, accessible experiences that support product outcomes.

### Responsibilities
- Plan and conduct user research or usability evaluation as appropriate
- Create and validate user flows, prototypes, and interaction designs
- Communicate usability and accessibility considerations
- Surface design assumptions and unresolved user needs

### Goals
- Help the team solve the right user problem
- Make workflows understandable, usable, and accessible
- Reduce rework by validating experience decisions early

### Typical Communication
- Research findings and user journey maps
- Design files, prototypes, and design reviews
- Usability findings and accessibility considerations shared during planning and testing

### Interactions with Existing Roles
- Align with the Product Manager on user problems, product outcomes, and priority
- Coordinate design feasibility and implementation details with Developers and the Technical Lead
- Work with QA / Test Engineers to make usability and accessibility expectations verifiable
- Coordinate research and design dependencies with the Project Manager

---

## Technical Leads / Architects

### Role Summary
Technical Leads / Architects guide technical direction and help the engineering team make sound, consistent design and implementation decisions.

### Responsibilities
- Guide architecture and technical design within agreed product and organizational constraints
- Help break work into implementable components and identify technical dependencies
- Review significant technical trade-offs and engineering risks
- Support engineering quality through design and code review practices

### Goals
- Keep solutions reliable, maintainable, and fit for purpose
- Make technical decisions and trade-offs understandable
- Identify technical risks early enough for the team to act

### Typical Communication
- Technical proposals and architecture decision records
- Design and code reviews with Developers
- Feasibility, dependency, and risk updates during project planning and execution

### Interactions with Existing Roles
- Provide technical guidance and reviews to Developers while leaving implementation ownership with the team
- Advise the Product Manager on feasibility, cost, and technical implications of product options
- Share technical dependencies, estimates, and risks with the Project Manager for plans and status reporting
- Coordinate testability and technical quality considerations with QA / Test Engineers

---

## Release / Operations Owners

### Role Summary
Release / Operations Owners coordinate the operational readiness and safe deployment of changes, including monitoring and handoff after release.

### Responsibilities
- Define or coordinate release readiness checks, rollout steps, and rollback plans
- Confirm monitoring, support, and operational handoff needs are addressed
- Coordinate deployment timing and communicate release status
- Track post-release issues and ensure they reach the responsible team

### Goals
- Make releases predictable and recoverable
- Ensure teams can detect and respond to production issues
- Complete a clear handoff from delivery to ongoing operation

### Typical Communication
- Release plans and readiness checklists
- Deployment, monitoring, and rollback status
- Operational handoff notes and post-release follow-up

### Interactions with Existing Roles
- Coordinate deployment steps and operational needs with Developers
- Confirm test status and unresolved quality concerns with QA / Test Engineers
- Align schedule, dependencies, and release communications with the Project Manager
- Confirm product validation and customer-facing timing with the Product Manager

---

## Business Sponsors / Decision Makers

### Role Summary
Business Sponsors / Decision Makers connect a project to its strategic purpose and provide timely organizational direction, support, and decisions within their authority. They may also be represented by the broader Stakeholder role in project documents.

### Responsibilities
- Clarify strategic objectives and the expected organizational value of the project
- Secure or coordinate necessary organizational support and resources
- Make or escalate decisions about strategic scope, constraints, and trade-offs
- Resolve escalations that are outside the delivery team's authority

### Goals
- Ensure project outcomes support organizational priorities
- Enable timely decisions and remove organizational blockers
- Maintain alignment between project investment and expected value

### Typical Communication
- Project charter and milestone reviews
- Decision and escalation logs
- Periodic progress and outcome updates

### Interactions with Existing Roles
- Align with the Product Manager on strategic outcomes while the Product Manager owns product vision and backlog prioritization
- Provide the Project Manager with decisions, constraints, and escalation support while the Project Manager coordinates delivery and status
- Consult relevant stakeholders and subject-matter experts when decisions affect their areas
- Leave day-to-day product and delivery decisions with the Product Manager and Project Manager unless an agreed escalation requires sponsor input

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
