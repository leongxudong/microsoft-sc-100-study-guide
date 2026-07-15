# SC-100 Objective Map

Rate each capability:

- **0 — Unfamiliar:** cannot explain it.
- **1 — Aware:** can describe products and concepts.
- **2 — Guided:** can design with documentation and review.
- **3 — Independent:** can compare options, defend the design, validate it, and manage residual risk.

## 1. Align with Security Best Practices and Priorities — 20–25%

| Capability | Architecture Evidence | Score |
|---|---|---:|
| Ransomware and business resilience | Critical-asset map, BCDR priorities, protected backup design | 0–3 |
| Microsoft Cybersecurity Reference Architectures | Current-to-target capability map | 0–3 |
| Microsoft Cloud Security Benchmark | Control gap and responsibility mapping | 0–3 |
| Tenant and privileged administration | Administrative tiering and secure-workstation design | 0–3 |
| CAF and Well-Architected security | Landing-zone guardrails and workload review | 0–3 |
| Regulatory compliance | Requirement-to-control traceability | 0–3 |

Questions to answer:

- Which assets must recover first, and which identities could defeat recovery controls?
- Which responsibilities belong to platform, workload, security operations, data owners, and third parties?
- Which controls are preventive, detective, corrective, or recovery-focused?

## 2. Security Operations, Identity, and Compliance — 25–30%

| Capability | Architecture Evidence | Score |
|---|---|---:|
| Security operations | Telemetry, detection, incident, automation, and ownership model | 0–3 |
| XDR and SIEM integration | Data-source and incident-flow diagram | 0–3 |
| Identity strategy | Workforce, workload, guest, partner, and customer identity model | 0–3 |
| Zero Trust access | Signal, policy, enforcement, session, and review design | 0–3 |
| Privileged access | PIM, PAW, JIT, break-glass, and monitoring pattern | 0–3 |
| Compliance and privacy | Purview/Priva capability map and evidence model | 0–3 |

## 3. Infrastructure Security — 25–30%

| Capability | Architecture Evidence | Score |
|---|---|---:|
| Hybrid and multicloud posture | Defender for Cloud, Arc, CSPM, and workload-protection design | 0–3 |
| Exposure management | Attack-path and external-attack-surface process | 0–3 |
| Network and Security Service Edge | Segmentation, ingress/egress, Private Access, and Internet Access design | 0–3 |
| Endpoints and servers | Intune, Defender for Endpoint, hardening, and privileged endpoint design | 0–3 |
| Platform governance | Management groups, policy, landing zones, and exception process | 0–3 |
| Resilience and recovery | Secure backup, restore testing, and administrative separation | 0–3 |

## 4. Applications and Data — 20–25%

| Capability | Architecture Evidence | Score |
|---|---|---:|
| Secure development and DevSecOps | Threat model, pipeline gates, secrets, and dependency controls | 0–3 |
| Workload identities and APIs | Authentication, authorisation, consent, and gateway pattern | 0–3 |
| Cloud application security | Defender and posture-management integration | 0–3 |
| Microsoft 365 security | Secure Score, Defender, Intune, and collaboration control design | 0–3 |
| Data security | Classification, DLP, encryption, retention, and insider-risk model | 0–3 |
| AI and Copilot security | Data exposure, prompt risk, plugin/agent, identity, monitoring, and governance design | 0–3 |

## Completion Standard

A strong architecture package contains:

1. Requirements and assumptions.
2. Current-state and target-state diagrams.
3. Threats and compliance mappings.
4. Options considered and trade-offs.
5. Selected controls and control owners.
6. Implementation sequence and dependencies.
7. Validation, telemetry, and assurance evidence.
8. Exceptions, rollback, and residual risk acceptance.

