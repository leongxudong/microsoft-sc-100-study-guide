# Lab 04 — Applications, Data, Microsoft 365, and AI Security

## Goal

Design security controls for an application and AI-enabled collaboration use case from development through operations and data lifecycle.

## Scenario

A business team wants an internal AI assistant that summarises documents from Microsoft 365 and calls an Azure-hosted API. The solution uses third-party components and must protect sensitive information.

## Deliverables

1. Data-flow and trust-boundary diagram.
2. Threat model for user, agent, plugin, API, model, data source, and administrative paths.
3. Workload identity, consent, secrets, and API authorisation design.
4. DevSecOps controls for code, dependencies, images, infrastructure as code, and release approval.
5. Purview classification, DLP, retention, audit, insider-risk, and overexposure controls.
6. AI governance controls for approved use, grounding data, prompt/instruction risk, output validation, monitoring, and human oversight.
7. Incident and rollback plan.

## Design Prompts

- What data can the assistant retrieve, and how is access trimmed to the user and task?
- Which identities represent the user, application, agent, and deployment pipeline?
- How are third-party models, plugins, APIs, and components assessed and monitored?
- How will sensitive prompts, outputs, and logs be classified, retained, and investigated?
- What is the safe failure mode when identity, grounding, or model controls fail?

## Validation Plan

- Test access with authorised and unauthorised users.
- Test a document with a restrictive sensitivity label.
- Simulate excessive permissions and identify the attack path.
- Review logs for prompt, data, plugin, identity, and policy events.
- Tabletop data leakage through an AI interaction.

## Success Criteria

The design applies least privilege and data minimisation across humans and workloads, validates AI-specific failure modes, and supports monitoring, investigation, and rollback.

