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

## Additional Personas

These personas may be assigned as dedicated roles or shared by existing team members. Projects should add the roles that match their scope, risk, and operational needs; for a small project, identify a named accountable person for each applicable responsibility.

## Release Managers / Delivery Leads

### Role Summary
Release Managers or Delivery Leads coordinate release readiness, deployment activities, rollback planning, and release communication. They provide a clear owner for the transition from validated work to production.

### Responsibilities
- Maintain release readiness checks and deployment schedules
- Coordinate staging and production deployments
- Document rollback and mitigation plans
- Communicate release status and impacts to stakeholders and support teams
- Track unresolved release risks and escalation decisions

### Goals
- Deploy changes safely and predictably
- Reduce production incidents and recovery time
- Ensure all delivery and operational stakeholders are prepared

### Typical Communication
- Release go/no-go reviews
- Deployment plans and release notes
- Handoff summaries for Operations and Support

### Interactions with Existing Roles
- Align release scope and timing with Project Managers and Product Managers
- Confirm implementation and test readiness with Developers and QA/Testing
- Coordinate operational verification with the Site Reliability / Operations Lead
- Communicate changes and known issues to Support Leads and stakeholders

---

## UX / Design Leads

### Role Summary
UX / Design Leads turn customer needs and product intent into usable, consistent experiences. They clarify interaction, accessibility, and design quality expectations.

### Responsibilities
- Define workflows, prototypes, and interaction patterns
- Incorporate accessibility and usability requirements
- Facilitate design decisions and trade-offs
- Define experience acceptance considerations for delivery
- Review implemented experiences for design and usability

### Goals
- Improve usability and accessibility
- Deliver consistent customer experiences
- Reduce rework caused by late or unclear design decisions

### Typical Communication
- Product and design reviews
- Prototypes and interaction specifications
- Usability findings and acceptance notes

### Interactions with Existing Roles
- Work with Product Managers on customer outcomes and prioritized scenarios
- Partner with Developers on feasibility and implementation details
- Provide QA/Testing with experience acceptance criteria
- Resolve scope or timeline impacts with Project Managers

---

## Business Analysts

### Role Summary
Business Analysts translate stakeholder and customer needs into clear requirements, dependencies, and acceptance criteria. They help teams ensure that delivery reflects intended business outcomes.

### Responsibilities
- Gather, clarify, and document requirements
- Identify process, system, and stakeholder dependencies
- Define and refine acceptance criteria
- Trace requirements to planned and delivered work
- Facilitate requirement decisions and issue resolution

### Goals
- Improve requirement quality and traceability
- Reduce ambiguity and rework
- Keep delivery aligned with business and customer needs

### Typical Communication
- Requirement workshops and backlog refinement
- Requirement and dependency maps
- Clarification logs and acceptance criteria

### Interactions with Existing Roles
- Work with Product Managers to translate outcomes into requirements
- Coordinate scope, dependencies, and timelines with Project Managers
- Clarify behavior and edge cases with Developers
- Help QA/Testing define and validate acceptance scenarios
- Confirm stakeholder needs and decisions with relevant stakeholders

---

## Security and Compliance Leads

### Role Summary
Security and Compliance Leads identify security and regulatory risks, define required controls, and ensure those requirements are addressed throughout delivery.

### Responsibilities
- Identify security and compliance threats and obligations
- Define security and compliance controls
- Participate in design and release reviews
- Coordinate remediation of findings and exceptions
- Define evidence needed for audits and release approval

### Goals
- Prevent avoidable security and compliance exposure
- Make control and evidence requirements explicit
- Resolve high-risk findings before release

### Typical Communication
- Security and compliance reviews
- Risk assessments and control evidence
- Exception and remediation plans

### Interactions with Existing Roles
- Advise Developers on secure design and implementation
- Coordinate validation and evidence collection with QA/Testing
- Record risks, owners, mitigations, and escalations with Project Managers
- Help Product Managers assess customer and business impact
- Escalate unresolved risks to stakeholders or security incident paths

---

## Site Reliability / Operations Leads

### Role Summary
Site Reliability / Operations Leads define operational readiness, observability, supportability, and incident response expectations for running services in production.

### Responsibilities
- Define service-level expectations and monitoring needs
- Review production architecture and capacity
- Establish alerting, logging, and runbooks
- Participate in operational testing and readiness reviews
- Coordinate incident response and recovery improvements

### Goals
- Improve reliability and observability
- Reduce operational risk and time to recovery
- Ensure services can be supported after release

### Typical Communication
- Operational readiness reviews
- Dashboards, alerts, runbooks, and capacity plans
- Incident summaries and follow-up actions

### Interactions with Existing Roles
- Align observability and operational requirements with Developers
- Coordinate operational test scenarios with QA/Testing
- Work with Release Managers / Delivery Leads on deployment and rollback readiness
- Provide incident and reliability context to Project Managers and stakeholders
- Collaborate with Support Leads on recurring customer and operational issues

---

## Support Leads

### Role Summary
Support Leads represent customer impact and operational feedback. They ensure support teams can diagnose issues and communicate changes effectively.

### Responsibilities
- Analyze customer-impact trends and recurring issues
- Prepare support guidance and escalation paths
- Validate readiness for customer-facing releases
- Route customer feedback and incidents to delivery teams
- Communicate known issues and workarounds

### Goals
- Improve customer response and resolution
- Reduce avoidable support demand
- Ensure customers receive accurate release and incident communication

### Typical Communication
- Support readiness reviews
- Known-issue lists and escalation procedures
- Customer-impact summaries and incident updates

### Interactions with Existing Roles
- Share customer needs and feedback with Product Managers
- Provide detailed reproduction and impact information to Developers
- Coordinate release communications and incident handling with Release Managers / Delivery Leads
- Escalate service issues and readiness gaps with Site Reliability / Operations Leads
- Inform Project Managers and stakeholders of risks affecting customer commitments

---

## Data Analysts / Data Stewards

### Role Summary
Data Analysts / Data Stewards define, validate, and interpret success metrics and project data. They help the team make evidence-based decisions and maintain trustworthy reporting.

### Responsibilities
- Define metrics and measurement requirements
- Validate data quality, definitions, and reporting
- Analyze product, delivery, and operational outcomes
- Maintain data documentation and stewardship practices
- Communicate findings and limitations to decision-makers

### Goals
- Improve confidence in success and risk measurements
- Make outcomes observable and comparable
- Support evidence-based prioritization and improvement

### Typical Communication
- Metric definitions and data-quality reviews
- Dashboards and analysis reports
- Measurement plans and experiment findings

### Interactions with Existing Roles
- Partner with Product Managers to define success measures and evaluate outcomes
- Work with Developers on instrumentation, event definitions, and data availability
- Help QA/Testing validate critical reporting and measurement behavior
- Provide Project Managers with delivery and risk indicators
- Explain findings, assumptions, and limitations to stakeholders

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

