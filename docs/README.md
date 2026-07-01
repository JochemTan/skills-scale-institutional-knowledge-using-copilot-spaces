# OctoAcme Project Management Docs

This README provides a comprehensive overview of OctoAcme's project management processes and serves as the landing page for all program management documentation. Use this guide to understand our approach, find the process document you need, and contribute improvements.

## Project Management Overview

OctoAcme follows a **structured, customer-first project management approach** organized around five core lifecycle phases: Initiation, Planning, Execution, Release, and Retrospective. Our framework prioritizes iterative delivery, clear ownership, and data-informed decisions.

### Key Principles
- **Customer-first:** Prioritize customer value and usability
- **Iterative delivery:** Deliver small, testable increments
- **Clear ownership:** Each project has a named Project Manager (PM) and Product Manager (PdM)
- **Data-informed decisions:** Measure impact and iterate based on evidence
- **Psychological safety:** Encourage feedback and learning

### Core Roles & Responsibilities
- **Project Manager (PM):** Coordinates delivery, schedules, risk management, and communications
- **Product Manager (PdM):** Defines outcomes, prioritizes the backlog, and measures success
- **Developers:** Implement features, collaborate on design and testability
- **QA/Testing:** Validate quality and acceptance criteria
- **Stakeholders:** Provide inputs and approvals

## Execution & Quality Practices

During execution, OctoAcme maintains a consistent team rhythm:
- **Daily standups** (15 min) — focus on progress, blockers, dependencies
- **Weekly delivery syncs** — show progress, updates, and flagged risks
- **Demos/Reviews** — at the end of each sprint or milestone

Work is tracked on a **GitHub Projects board** with columns: Backlog, Ready, In Progress, In Review, QA, Done.

### Pull Request Workflow
- Keep PRs small (≤400 lines when possible)
- Include issue link and acceptance criteria in PR description
- Run automated tests, linting, and security scanning in CI before requesting review
- Require at least one approval before merging

### Quality Assurance
- Unit tests for new logic
- Integration tests where applicable
- End-to-end smoke tests for critical flows before release
- Security scanning in CI
- Manual QA for feature acceptance when needed

## Risk Management & Communication Strategy

OctoAcme uses a **structured Risk Register** to track issues by ID, description, impact, likelihood, owner, and mitigation plan—reviewed continuously at weekly syncs.

### Escalation Path
- **Level 1:** Team-level triage in daily standup
- **Level 2:** PM escalates to Product Lead and dependent teams
- **Level 3:** Sponsor-level escalation for business-impacting issues

### Stakeholder Communication
- Weekly status updates following a standardized template
- Progress, next steps, risks, and decisions needed
- Cross-team dependencies marked on project board and escalated during weekly syncs

## Continuous Improvement & Release Standards

At the conclusion of each sprint, release, or milestone, OctoAcme conducts **retrospectives** to capture learnings:
- What went well
- What could be improved
- Actionable next steps with assigned owners and due dates

### Release Checklist
- All acceptance criteria met and PRs merged
- Passing CI and security scans
- Release notes drafted
- Rollback/mitigation plan documented
- Smoke tests prepared
- Deploy to staging, verify, then production
- Post-deploy verifications and stakeholder announcement

---

## Process Documentation

Explore the individual process documents below for detailed workflows, templates, and checklists:

### Foundational
- **[Project Management Overview](octoacme-project-management-overview.md)** — Introduction to OctoAcme's approach, roles, artifacts, and lifecycle
- **[Roles & Personas](octoacme-roles-and-personas.md)** — Detailed responsibilities and communication patterns for each role

### Project Phases
- **[Project Initiation Guide](octoacme-project-initiation.md)** — Validate business need, align stakeholders, and approve to planning
- **[Project Planning](octoacme-project-planning.md)** — Break work into increments, estimate scope, identify risks and dependencies
- **[Execution & Tracking](octoacme-execution-and-tracking.md)** — Day-to-day delivery, team rhythm, quality gates, and metrics

### Closing & Delivery
- **[Release & Deployment](octoacme-release-and-deployment.md)** — Standardized release types, pre-release requirements, deployment checklist, and rollback procedures
- **[Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)** — Running retrospectives, tracking action items, and embedding a culture of improvement

### Horizontal
- **[Risk Management & Communication](octoacme-risks-and-communication.md)** — Risk register, escalation paths, and stakeholder communication templates

---

## How to Contribute

We welcome updates and improvements to these process documents. To contribute:

1. **Small updates or clarifications:** Open a pull request with your changes
2. **Larger additions or new sections:** Open an issue using the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) template

When proposing changes, ensure:
- Content aligns with existing process docs
- Updates improve clarity or close documented gaps
- Changes have been reviewed with relevant stakeholders (if needed)

---

## Quick Links

- [GitHub Issue Template: Add/Update Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)
- Main repository: [skills-scale-institutional-knowledge-using-copilot-spaces](https://github.com/JochemTan/skills-scale-institutional-knowledge-using-copilot-spaces)

---

*Last updated: 2026*