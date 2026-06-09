# FLOR CNS Constitution v1.0 - README

## Purpose
This folder is the governing architecture package for FLOR CNS. It is intended to be uploaded into Lovable/Cursor/Gemini/Claude before any major build prompt.

FLOR CNS is the operational nervous system for independent primary care, post-acute care, SNF, and related care organizations. It is not merely an EHR, scribe, scheduler, portal, or billing tool. It coordinates people, patient state, workflows, notes, front desk operations, billing, messaging, analytics, integrations, and governed agents.

## How to use this package in Lovable
1. Upload this folder or the compiled PDF.
2. Tell Lovable: "Read the FLOR CNS Constitution first. Do not implement anything that conflicts with it. If existing code conflicts with it, stop and report before changing code."
3. For implementation tickets, require Lovable to cite the relevant constitution document sections in its plan.
4. For every build prompt, include the development guardrails in `11-development-guardrails.md`.

## Canonical service set covered
This package covers the full service map:

1. Workspace Service
2. People Management Service
3. Patient Management Service
4. Patient State Service
5. Ingestion Service
6. Note Generation Service
7. Front Desk Service
8. Workbench/Admin Service
9. Billing Service
10. Messaging Service
11. Patient Portal Service
12. Integration Service
13. Analytics Service
14. Agent/Orchestration Layer

The uploaded service map listed the core business services and described Workspace as the isolation/security/scaling boundary; it also emphasized that everything should be workspace-aware. This constitution makes that rule explicit across all services.

## Non-negotiable architecture rules
- Workspace is the highest business boundary.
- Every major entity is workspace-scoped unless explicitly exempted.
- Person is not Patient.
- Provider is not Workspace.
- Agent is not exempt from membership, permissions, audit, or governance.
- AI may prepare, classify, summarize, route, and draft.
- AI may not become source of truth, sign, prescribe, finalize claims, bypass permissions, or claim success without canonical state.
- State changes are event-backed and auditable.
- High-risk updates are proposals before commits.
- Analytics reads events; analytics is not source of truth.
