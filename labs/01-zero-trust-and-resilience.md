# Lab 01 — Zero Trust and Ransomware Resilience Architecture

## Goal

Design a target architecture that protects business-critical assets and preserves recovery capability during identity compromise or ransomware.

## Fictional Scenario

A healthcare and social-service organisation operates Microsoft 365, Azure workloads, on-premises Active Directory, SaaS applications, and third-party managed services. It must protect sensitive data while maintaining critical services.

## Deliverables

1. Critical-asset and dependency map.
2. Current-state trust-boundary diagram.
3. Target-state Zero Trust control map across identity, devices, applications, network, data, and infrastructure.
4. Ransomware-resilience architecture covering privileged access, secure backups, restore testing, isolation, and communication.
5. MCSB or equivalent requirement-to-control matrix.
6. Phased implementation roadmap.

## Design Prompts

- Which identities and management planes can modify or delete backups?
- How are privileged administrators separated from daily-use accounts and devices?
- Which services require offline, immutable, or logically isolated recovery copies?
- How will third-party administrative access be governed, time-limited, and monitored?
- Which controls must work if the primary identity or monitoring platform is unavailable?

## Validation Plan

- Tabletop a compromised global administrator.
- Tabletop a ransomware event affecting endpoints and file collaboration.
- Test restoration of one representative service.
- Verify emergency-access and communications procedures.
- Record recovery objectives, evidence, owner, and unresolved risk.

## Success Criteria

The design prioritises critical services, prevents one identity plane from defeating every recovery control, and provides testable restoration and decision procedures.

