# Six-Week SC-100 Study Plan

This plan assumes 8–10 focused hours per week and prior hands-on experience. SC-100 preparation should connect products into architectures rather than memorise feature lists.

## Before Week 1

- Read the official study guide and certification prerequisites.
- Download or bookmark the current MCRA, MCSB, Zero Trust, CAF, and Well-Architected guidance.
- Choose one fictional organisation to use consistently across the design labs.
- Take the official Practice Assessment as a baseline, if available.

## Week 1 — Zero Trust, MCRA, MCSB, and Resilience

Study:

- Zero Trust principles and architecture pillars.
- MCRA capabilities and security integration.
- MCSB control domains and responsibility mapping.
- Ransomware resilience, critical assets, BCDR, and secure administration.

Practice:

- Complete [Lab 01](../labs/01-zero-trust-and-resilience.md).
- Draw a current-state and target-state capability map.
- Explain how identity compromise could affect backups and recovery.

## Week 2 — Security Operations Architecture

Study:

- Microsoft Defender XDR, Microsoft Sentinel, Defender for Cloud, exposure management, threat intelligence, and automation.
- Telemetry coverage, incident ownership, retention, and evidence requirements.

Practice:

- Design a signal-to-incident-to-recovery flow.
- Compare centralised and federated security-operations models.
- Identify safe versus high-impact automation actions.

## Week 3 — Identity, Privilege, and Compliance

Study:

- Workforce, workload, external, partner, and customer identity.
- Conditional Access, PIM, identity governance, access reviews, PAWs, and emergency access.
- Purview, Priva, classification, DLP, retention, audit, insider risk, and eDiscovery concepts.

Practice:

- Complete [Lab 02](../labs/02-operations-identity-compliance.md).
- Build a requirement-to-control evidence matrix.

## Week 4 — Hybrid and Multicloud Infrastructure

Study:

- Defender for Cloud, Arc, CSPM, workload protection, EASM, attack paths, and exposure management.
- Network segmentation, private access, Internet access, SSE, firewalls, WAF, and DDoS.
- Endpoint and server security with Intune and Defender for Endpoint.

Practice:

- Complete [Lab 03](../labs/03-infrastructure-architecture.md).
- Document the trade-off between central guardrails and workload-team autonomy.

## Week 5 — Applications, Data, Microsoft 365, and AI

Study:

- Threat modelling, DevSecOps, workload identities, API security, secrets, dependencies, and supply chain.
- Microsoft 365 security posture, Defender, Intune, Purview, and collaboration protection.
- Data and AI security, Copilot controls, overexposure, agents/plugins, monitoring, and governance.

Practice:

- Complete [Lab 04](../labs/04-applications-data-ai.md).
- Review an architecture for data minimisation, least privilege, and monitoring gaps.

## Week 6 — Integrated Scenarios and Review

Practice:

- Complete all [architecture scenarios](../practice/architecture-scenarios.md).
- Write one decision record per scenario using the [template](../templates/architecture-decision-record.md).
- Retake the official Practice Assessment.
- Review incorrect and uncertain answers against Microsoft documentation.

Checkpoint: You can justify an end-to-end architecture and explain dependencies, sequencing, validation, and residual risk.

## Final 48 Hours

- Review decision patterns and weak domains.
- Stop adding unrelated products.
- Confirm exam logistics and identity requirements.
- Complete the [readiness checklist](../checklists/exam-readiness.md).

