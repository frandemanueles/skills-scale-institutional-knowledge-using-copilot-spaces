# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Core Roles

### Developers

#### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

#### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

#### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

#### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

#### Key Interactions
- **With Product Managers**: Clarify acceptance criteria, propose technical trade-offs
- **With QA Lead**: Collaborate on test strategy, provide test coverage reports
- **With DevOps Engineer**: Discuss deployment readiness, CI/CD pipeline improvements
- **With UX Designer**: Review and implement UI/UX specifications
- **With Project Manager**: Report progress, identify blockers

---

### Product Managers

#### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

#### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

#### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

#### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

#### Key Interactions
- **With Developers**: Define requirements, provide acceptance criteria
- **With UX Designer**: Collaborate on user workflows and design validation
- **With Business Analyst**: Align on business requirements and use cases
- **With QA Lead**: Define quality expectations and test scenarios
- **With Project Manager**: Sync on timeline and scope trade-offs

---

### Project Managers

#### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

#### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

#### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

#### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

#### Key Interactions
- **With Product Manager**: Align on scope, timeline, and stakeholder priorities
- **With Developers**: Track progress, manage blockers and dependencies
- **With Release Manager**: Coordinate deployment scheduling and rollout plans
- **With QA Lead**: Monitor testing progress and quality metrics
- **With all roles**: Facilitate communication and escalate blockers

---

## Extended Roles

### QA Lead

#### Role Summary
QA Leads own the testing strategy and quality assurance for a project. They collaborate with developers, product managers, and stakeholders to define quality standards, create test plans, and ensure acceptance criteria are validated before release.

#### Responsibilities
- Define testing strategy and test plans (unit, integration, end-to-end, exploratory)
- Create and maintain test cases and acceptance criteria checklists
- Coordinate manual and automated testing efforts
- Identify quality gaps and blockers
- Work with developers to clarify edge cases and edge conditions
- Report on test coverage and quality metrics
- Participate in release readiness reviews

#### Goals
- Ensure features meet acceptance criteria before release
- Reduce production bugs and customer-impacting issues
- Build confidence in release quality
- Enable faster iteration through clear testing standards

#### Typical Communication
- Test plan reviews with Product Manager and Developers
- Daily standup updates on testing progress
- Test coverage reports and quality dashboards
- Post-release incident debriefs

#### Key Interactions
- **With Developers**: Clarify requirements, provide test feedback, validate edge cases
- **With Product Manager**: Confirm acceptance criteria, prioritize test scenarios
- **With Release Manager**: Ensure all testing complete before go-live
- **With DevOps Engineer**: Collaborate on test environment setup and automation
- **With Project Manager**: Report quality metrics and testing timeline risks

---

### DevOps Engineer

#### Role Summary
DevOps Engineers maintain CI/CD pipelines, deployment infrastructure, and operational excellence. They work with developers and release managers to enable safe, fast deployments and monitor system health.

#### Responsibilities
- Design and maintain CI/CD pipelines and automation
- Manage deployment infrastructure, environment configuration, and secrets
- Implement monitoring, alerting, and observability
- Automate infrastructure provisioning and scaling
- Support incident response and troubleshooting
- Advocate for automation and operational best practices
- Document runbooks and deployment procedures

#### Goals
- Enable safe, frequent deployments with minimal manual steps
- Reduce deployment-related incidents and downtime
- Improve system observability and mean-time-to-recovery (MTTR)
- Reduce operational toil through automation

#### Typical Communication
- CI/CD status and pipeline health updates
- Deployment coordination and verification procedures
- Incident response and post-mortems
- Infrastructure and operational documentation

#### Key Interactions
- **With Developers**: Discuss CI/CD improvements, test automation integration, and deployability
- **With Release Manager**: Coordinate deployment windows, manage release checklist automation
- **With QA Lead**: Collaborate on test environment provisioning and test data
- **With Project Manager**: Communicate on infrastructure and deployment readiness risks
- **With all roles**: Provide observability dashboards and incident playbooks

---

### Release Manager

#### Role Summary
Release Managers plan, coordinate, and oversee the release process from final testing through production deployment. They ensure release readiness, communicate status to stakeholders, and manage rollback scenarios.

#### Responsibilities
- Create and maintain release plans and schedules
- Compile release notes and communicate change summaries to stakeholders
- Coordinate release readiness across QA, DevOps, and development teams
- Manage pre-release and post-release checklists
- Facilitate go/no-go decisions with stakeholders
- Monitor post-deployment health and support incident response
- Document release metrics and lessons learned
- Manage rollback procedures and contingency plans

#### Goals
- Execute predictable, low-risk releases
- Minimize release-day surprises and incidents
- Communicate clearly with customers and support teams
- Build confidence in release quality and timing

#### Typical Communication
- Release readiness status reports and go/no-go communications
- Release notes and customer-facing announcements
- Post-deployment verification and health checks
- Stakeholder release timing and impact discussions

#### Key Interactions
- **With Project Manager**: Align on release timing and dependencies
- **With QA Lead**: Confirm testing complete, approve release readiness
- **With DevOps Engineer**: Coordinate deployment execution and monitoring
- **With Developers**: Track final fixes and hotfix approval process
- **With stakeholders**: Communicate release plan, timing, and customer impact
- **With Support Lead**: Share release notes, coordinate customer communication

---

### UX Designer

#### Role Summary
UX Designers ensure that product requirements are translated into intuitive, usable interfaces that delight customers. They collaborate across product, development, and user research to validate design decisions.

#### Responsibilities
- Conduct user research and define user workflows
- Create wireframes, prototypes, and detailed design specifications
- Collaborate on design trade-offs and usability improvements
- Review implementation against design specifications
- Advocate for usability best practices and accessibility standards
- Participate in usability testing and user feedback loops
- Document design systems and interaction patterns

#### Goals
- Deliver interfaces that are intuitive and delightful to use
- Reduce user friction and support burden through good design
- Ensure consistent user experience across features
- Build products customers love to use

#### Typical Communication
- Design reviews and feedback sessions
- User research findings and insights
- Usability testing results and recommendations
- Design system and pattern documentation

#### Key Interactions
- **With Product Manager**: Align on user needs, validate design trade-offs
- **With Developers**: Review implementation, collaborate on technical constraints
- **With QA Lead**: Define UI test scenarios and acceptance criteria
- **With Support Lead**: Incorporate user feedback into design improvements
- **With Project Manager**: Communicate design timeline and dependencies

---

### Business Analyst

#### Role Summary
Business Analysts bridge business stakeholders and delivery teams by clarifying requirements, mapping business processes, and ensuring solutions align with business objectives.

#### Responsibilities
- Gather and document business requirements from stakeholders
- Analyze current processes and identify improvement opportunities
- Define use cases and user stories
- Create business requirements documentation
- Validate solution design against business objectives
- Communicate business context to technical teams
- Track alignment with business goals throughout delivery

#### Goals
- Ensure solutions solve actual business problems
- Reduce rework due to unclear or misaligned requirements
- Enable better decision-making through clear business context
- Maximize business value delivered

#### Typical Communication
- Business requirements documentation and use cases
- Stakeholder interviews and validation sessions
- Process mapping and impact analysis documents
- Regular alignment with Product Manager and Project Manager

#### Key Interactions
- **With Product Manager**: Clarify business objectives and prioritization
- **With Project Manager**: Ensure scope aligns with business needs
- **With Developers**: Provide business context for technical decisions
- **With Stakeholders**: Gather requirements and validate solutions
- **With Support Lead**: Identify support implications of business changes

---

### Support Lead

#### Role Summary
Support Leads monitor user feedback, customer support channels, and product health. They escalate critical issues, identify common problems, and provide frontline intelligence to shape product and process improvements.

#### Responsibilities
- Monitor support tickets, user feedback, and community channels
- Identify patterns in user issues and escalate critical problems
- Communicate product changes and release notes to support teams
- Work with Product Manager and Developers to clarify issues
- Document known issues and workarounds
- Provide user feedback to inform product roadmap
- Coordinate customer communications during incidents

#### Goals
- Reduce customer frustration through fast issue resolution
- Identify product gaps and usability issues early
- Enable support team to help customers effectively
- Inform product improvements based on real user needs

#### Typical Communication
- Support metrics and issue trend reports
- Escalation of critical issues and incidents
- Release notes and customer announcement coordination
- User feedback summaries and feature requests

#### Key Interactions
- **With Product Manager**: Share user feedback, identify support trends
- **With Developers**: Provide customer context for bug reports, clarify issues
- **With Release Manager**: Understand release changes to support customers
- **With QA Lead**: Identify edge cases and untested scenarios from production
- **With Project Manager**: Communicate customer impact of blockers or delays

---

## How These Personas Work Together

### Example: Feature Release Workflow

1. **Product Manager** defines the feature goal and success metrics
2. **Business Analyst** clarifies business requirements and use cases
3. **UX Designer** creates user workflows and interface designs
4. **Developers** implement the feature collaborating with UX on design details
5. **QA Lead** creates test plan based on acceptance criteria
6. **DevOps Engineer** ensures CI/CD pipeline is ready and test environment provisioned
7. **Developers** and **QA Lead** iterate on quality until acceptance criteria met
8. **Release Manager** prepares release notes and coordinates readiness
9. **Release Manager**, **QA Lead**, and **DevOps Engineer** execute release
10. **Support Lead** coordinates customer communication and monitors for issues
11. **Support Lead** feeds back user experience to **Product Manager** for next iteration

### Example: Issue Escalation

1. **Support Lead** or **QA Lead** identifies a critical production issue
2. **Project Manager** coordinates incident response and communication
3. **Developers** and **DevOps Engineer** diagnose and remediate
4. **Release Manager** manages rollback if needed
5. **Product Manager** and **Business Analyst** assess business impact
6. All roles participate in post-incident retrospective to prevent recurrence

---

## How These Personas Are Used in the Exercise

- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Reference the "Key Interactions" sections to understand collaboration points and potential communication gaps.
- Use the role responsibilities to design processes and checklists that clarify accountability.
