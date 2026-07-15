# Microsoft SC-100 Cybersecurity Architect Study Guide

Community learning materials for **Exam SC-100: Microsoft Cybersecurity Architect** and the **Microsoft Certified: Cybersecurity Architect Expert** role.

This repository is designed for learners who already have hands-on security experience and want to practise translating business, risk, and compliance requirements into defensible Microsoft security architectures.

Last checked against the Microsoft study guide: **15 July 2026**. The objective weights below reflect the skills measured as of **27 April 2026**.

## What You Will Learn

- Apply Zero Trust, ransomware resilience, MCRA, MCSB, CAF, and Well-Architected guidance.
- Design security operations, identity, privileged access, and compliance capabilities.
- Design secure hybrid and multicloud infrastructure, networks, endpoints, and workloads.
- Design security for applications, data, Microsoft 365, and AI-enabled services.
- Produce architecture decisions that state assumptions, trade-offs, evidence, and residual risk.

## Exam Domains

| Domain | Weight |
|---|---:|
| Design solutions that align with security best practices and priorities | 20–25% |
| Design security operations, identity, and compliance capabilities | 25–30% |
| Design security solutions for infrastructure | 25–30% |
| Design security solutions for applications and data | 20–25% |

Always compare these materials with the [official SC-100 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-100).

## Recommended Prerequisites

- Strong practical skill in at least one Microsoft security domain.
- Working knowledge of Microsoft Entra, Azure, Microsoft 365, Defender, Sentinel, Purview, and hybrid environments.
- Familiarity with identity, network, data, application, cloud, and security-operations fundamentals.
- One qualifying associate certification for the Expert credential; verify the current requirement on the [official certification page](https://learn.microsoft.com/en-us/credentials/certifications/cybersecurity-architect-expert/).

## Repository Map

```text
microsoft-sc-100-study-guide/
├── README.md
├── docs/
│   ├── objective-map.md
│   └── six-week-study-plan.md
├── labs/
│   ├── 01-zero-trust-and-resilience.md
│   ├── 02-operations-identity-compliance.md
│   ├── 03-infrastructure-architecture.md
│   └── 04-applications-data-ai.md
├── practice/
│   └── architecture-scenarios.md
├── templates/
│   └── architecture-decision-record.md
├── checklists/
│   └── exam-readiness.md
└── resources/
    └── official-links.md
```

## How to Use This Repository

1. Assess yourself with the [objective map](docs/objective-map.md).
2. Follow the [six-week study plan](docs/six-week-study-plan.md).
3. Complete each design lab using diagrams and decision records; implementation is optional unless needed to validate an assumption.
4. Work through the [architecture scenarios](practice/architecture-scenarios.md).
5. Use the [architecture decision record](templates/architecture-decision-record.md) to make trade-offs explicit.
6. Complete the [readiness checklist](checklists/exam-readiness.md).

## Architect Mindset

For every recommendation, be ready to explain:

- Business objective and critical assets.
- Threats, compliance requirements, and assumptions.
- Current-state gap and target capability.
- Control placement across identity, device, app, network, data, and operations.
- Dependencies, licensing, cost, user impact, and delivery sequence.
- Monitoring, validation, rollback, residual risk, and accountable owner.

## Integrity Notice

These are original learning notes and architecture exercises. They do not contain leaked questions, exam dumps, proprietary courseware, employer designs, or confidential material. Microsoft Learn remains the authoritative source.

