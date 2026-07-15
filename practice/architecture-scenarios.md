# SC-100 Architecture Scenarios

These original scenarios exercise design judgement. Use the [architecture decision record](../templates/architecture-decision-record.md) for each answer.

## Scenario 1 — Ransomware and Recovery Authority

A single group can administer production, identity, backups, and security tools. Backups exist but restore tests are irregular.

Design:

- Privileged-access separation.
- Secure administration and emergency access.
- Protected backup and restore architecture.
- Detection, escalation, communications, and testing.

## Scenario 2 — Multicloud Posture Without Ownership

Azure and AWS teams receive thousands of posture findings, but asset criticality and remediation ownership are unclear.

Design:

- Asset inventory and business context.
- CSPM and workload-protection integration.
- Attack-path prioritisation.
- Exception and risk-acceptance process.
- Metrics that do not rely on one score alone.

## Scenario 3 — Partner and Vendor Access

Multiple vendors have persistent administrative access to cloud resources and SaaS applications.

Design:

- External identity and lifecycle.
- PIM/JIT, approval, Conditional Access, and session controls.
- PAW or secure access path.
- Monitoring, evidence, contract expectations, and offboarding.

## Scenario 4 — Global Microsoft 365 Data Protection

The organisation must support collaboration across regions while meeting privacy, retention, investigation, and data-residency obligations.

Design:

- Classification and labelling.
- DLP, retention, audit, eDiscovery, and insider-risk capabilities.
- Identity and device conditions.
- Regional/legal stakeholder model.
- Evidence and exception handling.

## Scenario 5 — Internet-Facing API Platform

Development teams deploy APIs rapidly with inconsistent identity, secrets, dependency, and monitoring practices.

Design:

- Threat modelling and secure design review.
- Workload identities, OAuth consent, secrets, and Key Vault.
- API gateway, WAF, network, and DDoS controls.
- Pipeline scanning, policy gates, and supply-chain controls.
- Runtime posture, detection, and incident response.

## Scenario 6 — Copilot and Agent Rollout

Business units want Copilot and custom agents immediately, but sensitive SharePoint sites are broadly accessible and third-party plugins are unassessed.

Design:

- Data exposure discovery and remediation.
- Identity, consent, agent, and plugin governance.
- Purview and Defender controls.
- Monitoring, human oversight, acceptable use, and rollback.
- Phased rollout and risk acceptance.

## Response Rubric

A strong answer:

1. States business priorities, assumptions, and critical assets.
2. Identifies threats and compliance drivers.
3. Compares at least two viable approaches.
4. Connects controls across domains instead of naming one product.
5. Includes delivery sequence, owners, dependencies, and licensing/cost considerations.
6. Defines validation, telemetry, exception handling, rollback, and residual risk.

