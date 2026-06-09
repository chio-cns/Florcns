# 12 - Platform Roadmap

## Strategic Direction
FLOR CNS should move from strong vertical modules to a governed platform spine.

Current pattern:

```text
strong vertical modules + weak orchestration spine
```

Target pattern:

```text
canonical objects -> events -> workflows -> governance -> agents -> integrations
```

## Phase -1: Constitution and Contract
Deliverables:

- this constitution package
- domain model
- workspace model
- person/patient/provider model
- service boundaries
- event contracts
- workflow registry
- guardrails

No code required.

## Phase 0: Platform Spine Foundation
Build first. No autonomy expansion.

Deliverables:

- canonical Person model hardening
- Patient creation transaction
- Provider aggregate
- Workspace role/permission model
- Service ownership manifest in repo
- Patient State reducer contract
- MRN generation
- duplicate candidate workflow

## Phase 1: Unified Event Backbone
Deliverables:

- platform_events table
- emitPlatformEvent helper
- event registry/types
- legacy event bridge
- analytics consumption from events
- event tests

Events to start with:

- patient.created
- document.uploaded
- note.signed
- appointment.booked
- task.closed
- claim.ready
- message.received

## Phase 2: Workflow Registry Skeleton
Deliverables:

- workflow_definitions
- workflow_instances
- workflow_steps
- workflow_events
- deterministic state transitions

Start with five workflows:

1. Patient Intake
2. Appointment Scheduling
3. Note Finalization
4. Document Ingestion to Patient Match
5. Task Lifecycle

## Phase 3: Missing Canonical Objects
Add/harden:

- Claim
- Payment
- Prior Auth
- unified Message
- unified Referral
- canonical Form
- canonical Document
- platform-wide Task
- Signature Request

## Phase 4: Governance and Analytics Closure
Deliverables:

- platform autonomy policy
- cross-service permission map
- AI safety metrics
- workflow performance metrics
- service health dashboard
- quality/care gap analytics

## Phase 5: Agentic Service Loops
After spine is stable, build agentic loops:

- Signature Center
- Medication Renewal Center
- Billing Handoff Center
- Referral Center
- Records Request Center
- Prior Authorization Center

Pattern:

```text
Agent observes/extracts/prepares
Human reviews/approves where required
FLOR commits state
Events/analytics update
```

## Phase 6: Integration Backbone
Build one integration backbone, many adapters.

Priority:

- Stripe
- clearinghouse adapter
- fax/email adapter
- Metriport/FHIR
- telephony/messaging
- EHR adapters

## Phase 7: Orchestrator
Only after:

- canonical objects are stable
- events are standardized
- workflow registry exists
- permissions are enforced
- patient state reducer exists

## What Not To Do Next
Do not expand:

- voice autonomy
- new dashboards
- new integrations
- new agents
- broad UI rewrites

until platform spine is stable.

## Beachhead
Independent SNF/post-acute groups remain the strongest first wedge because:

- workflows are repetitive
- documentation burden is high
- billing handoffs matter
- staff is limited
- provider ownership/routing is important
- signatures, renewals, referrals, records, and admissions are daily pain
