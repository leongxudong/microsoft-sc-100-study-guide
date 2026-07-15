# Lab 02 — Security Operations, Identity, Privilege, and Compliance

## Goal

Design an integrated operating model for identities, privileged access, telemetry, incidents, compliance, and evidence.

## Scenario

The organisation has separate Microsoft 365, Azure, endpoint, application, and vendor teams. Incidents are handled inconsistently, access reviews are manual, and audit evidence is difficult to assemble.

## Deliverables

1. Identity model for workforce, guests, partners, customers, applications, services, and agents.
2. Privileged-access architecture covering PIM, JIT, PAW, emergency access, approval, and monitoring.
3. Signal-to-incident diagram across Defender XDR, Defender for Cloud, Sentinel, and service logs.
4. Incident ownership and escalation matrix.
5. Compliance capability map using Purview, Priva, policy, audit, and evidence repositories.
6. Safe automation catalogue with approval boundaries.

## Design Prompts

- Which system is authoritative for identity lifecycle events?
- How are high-risk sign-ins, devices, sessions, and workload identities evaluated?
- Which telemetry must be centralised, and which can remain with domain teams?
- What evidence proves that access, DLP, retention, and incident controls operate effectively?
- Which automated responses are reversible and safe without human approval?

## Validation Plan

- Simulate a risky administrator sign-in.
- Simulate suspicious data sharing.
- Trace an incident from alert through triage, containment, recovery, and closure.
- Produce an evidence pack for one compliance requirement.

## Success Criteria

The design links identity signals, privilege, data controls, monitoring, incident actions, and audit evidence with clear ownership.

