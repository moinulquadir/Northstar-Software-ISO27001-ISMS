# Northstar Software Labs — ISO/IEC 27001:2022 ISMS Portfolio Project

## Portfolio Scenario
Northstar Software Labs is a fictional 180-person B2B SaaS company headquartered in New York with a remote workforce and an AWS-hosted workflow platform.

A self-directed practice project: an end-to-end ISO/IEC 27001:2022 Information Security Management System (ISMS) implementation exercise, including governance, scope, asset management, risk assessment and treatment, Statement of Applicability, policies, procedures, operational records, internal audit, corrective actions, management review, and certification readiness.

> **Important:** Northstar Software Labs, its assets, incidents, suppliers, evidence, audit results, and metrics are fictional/simulated for a cybersecurity GRC portfolio. This repository is not evidence that any organization is ISO 27001 certified.

## ISMS Lifecycle
1. Initiation and business context
2. ISMS scope and boundaries
3. Asset and information inventory
4. Risk assessment
5. Risk treatment and acceptance
6. Statement of Applicability
7. Control implementation
8. Evidence and operational records
9. Internal audit
10. Corrective and preventive action (CAPA)
11. Management review
12. Certification readiness and continual improvement

## Portfolio Sections
- `01-ISMS-Governance/` — scope, context, roles, project planning
- `02-Risk-Management/` — methodology, risk register, requirements
- `03-Policies/` — condensed policy statements (one-page summaries, not full policy documents)
- `04-Procedures/` — operational procedures
- `05-Asset-Management/` — asset inventory and ownership
- `06-Control-Implementation/` — access and control records
- `07-Security-Operations/` — incidents, vulnerabilities, changes, backup testing
- `08-Secure-SDLC/` — code review and security testing
- `09-Supplier-Security/` — supplier register and due diligence
- `10-Business-Continuity/` — disaster recovery testing
- `11-Audit-and-Assurance/` — audit checklist, findings, CAPA, risk acceptance
- `12-Management-Review/` — management review evidence
- `13-ISO-27001-Core-Documents/` — SoA, control implementation plan, evidence register, audit report, closure and readiness

## Framework Alignment
The project is designed around ISO/IEC 27001:2022 concepts and Annex A control themes. It demonstrates how a GRC practitioner can connect risks to controls, controls to policies/procedures, and procedures to operational evidence.

## Audit Results (simulated)
The September 2026 internal audit found **one minor nonconformity** (a policy missing its review date) and **two observations** (outdated DR runbook for DNS; supplier evidence stored in several places). Four corrective actions are tracked in the [CAPA register](11-Audit-and-Assurance/CAPA-Register.csv). See the [internal audit report](13-ISO-27001-Core-Documents/11-internal-audit-report.md) and [audit checklist](11-Audit-and-Assurance/Internal-Audit-Checklist.csv).

## Limitations
- Policies are short statements of intent; a real ISMS would need full policies with roles, exceptions and review history.
- Records (access reviews, incidents, DR tests) are invented examples with small sample sizes.
- Not evidence of certification; no external audit was performed.
