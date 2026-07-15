# Lab 03 — Hybrid and Multicloud Infrastructure Security

## Goal

Design a governed hybrid and multicloud platform that balances central security guardrails with workload delivery.

## Scenario

The organisation operates Azure subscriptions, on-premises servers, selected AWS workloads, internet-facing applications, remote users, and several outsourced platforms.

## Deliverables

1. Management-group, subscription, and landing-zone model.
2. Policy and exception architecture.
3. Defender for Cloud, Arc, CSPM, workload-protection, EASM, and exposure-management capability map.
4. Network architecture covering segmentation, ingress, egress, private access, remote access, and SSE.
5. Endpoint and server architecture using Intune, Defender for Endpoint, and hardened privileged endpoints.
6. Responsibility matrix for central platform, workload, security operations, and vendors.

## Design Prompts

- Which controls must be inherited and which can vary by workload risk?
- How are policy exemptions approved, time-limited, monitored, and retired?
- Which attack paths cross identity, endpoint, network, cloud, and third-party boundaries?
- Where are Internet Access, Private Access, firewall, WAF, DDoS, and private endpoints appropriate?
- How will multicloud findings be normalised and prioritised?

## Validation Plan

- Test one policy guardrail and one justified exemption.
- Trace one external exposure to its asset owner and remediation path.
- Validate remote user access to a private application.
- Review one attack path and document the control sequence that breaks it.

## Success Criteria

The architecture creates consistent guardrails, visible exceptions, prioritised exposure reduction, and clear operating responsibility across environments.

