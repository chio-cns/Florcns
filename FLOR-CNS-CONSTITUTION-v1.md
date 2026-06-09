# FLOR CNS Constitution v1.0

Compiled architecture package for Lovable/Cursor/AI build sessions.



---

<!-- SOURCE: 00-README.md -->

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


---

<!-- SOURCE: 01-platform-principles.md -->

# 01 - Platform Principles

## Mission
FLOR CNS exists to coordinate healthcare operations through governed workflows, patient state, operational memory, and agent-assisted execution.

FLOR should reduce the burden of independent practice without becoming another siloed EHR clone.

## Principle 1 - Workspace First
Workspace is the highest business boundary.

Every major object must answer:

- Which workspace owns this?
- Which actor created this?
- Which policy governs this?
- Which services may read or write this?

No patient, document, appointment, task, claim, message, note, agent, workflow, or analytic metric may cross workspace boundaries unless an explicit, audited sharing workflow exists.

## Principle 2 - Person Before Patient
Person is human identity.
Patient is a clinical relationship inside a workspace.
Provider, staff member, caregiver, healthcare proxy, and contact are roles or relationships, not separate human identities.

Wrong:

```text
Patient John Smith
Provider John Smith
Caregiver John Smith
```

Correct:

```text
One Person
Multiple roles/relationships
```

## Principle 3 - Deterministic Before AI
AI is a worker, not the truth.

AI may:

- classify
- summarize
- draft
- route
- extract
- prepare
- recommend next actions

AI may not:

- bypass RLS
- bypass workspace boundaries
- directly commit clinical truth
- sign documents
- prescribe medications
- finalize claims
- finalize billing
- claim that an operational action succeeded unless canonical state proves success

## Principle 4 - Events Record History
Events are append-only records of what happened.

State may be derived from events. History must not be destroyed or silently overwritten.

## Principle 5 - Governance Before Autonomy
Every autonomous or agent-assisted action must have:

- workspace_id
- actor identity
- actor type
- target object
- timestamp
- source event
- audit trail
- permission check
- failure state
- reversal or amendment path where applicable

## Principle 6 - Proposals Before Commit for High-Risk Data
High-risk updates must be proposed before they are committed.

Examples:

- medication changes
- allergy changes
- diagnosis/problem list changes
- DOB/name changes
- insurance conflicts
- billing submission
- referrals/orders/scripts
- portal clinical interpretation

## Principle 7 - Services Own Work; Core Owns Truth
Subprojects and modules may own specific workflows, but FLOR Core owns shared truth:

- workspace
- person
- patient
- provider
- patient state
- audit
- events
- permissions

## Principle 8 - Build One Spine, Many Adapters
Integrations should be adapters. Vendors should never become the brain.

FLOR owns:

- canonical state
- workflow state
- governance
- audit
- analytics
- canonical objects

External systems provide transport, data, payments, claims, communications, and device signals.


---

<!-- SOURCE: 02-domain-model.md -->

# 02 - Canonical Domain Model

## Purpose
This document defines the canonical objects of FLOR CNS. No service should invent new core objects without updating the constitution.

Each object must have:

- owner service
- workspace scope
- primary key
- lifecycle
- source of truth
- related events
- related services

## Identity Layer

### Workspace
Business and security boundary for a practice, provider group, organization, or operating unit.

- Primary key: `workspace_id`
- Owner service: Workspace Service
- Scope: top-level boundary
- Lifecycle: draft, active, suspended, archived

### Person
A human identity known to FLOR.

- Primary key: `person_id`
- Owner service: People Management Service
- Workspace relation: a person may have one or more workspace relationships
- Lifecycle: created, active, inactive, merged, deceased, archived
- Important rule: Person is never the same as Patient.

### User
Authenticated login identity.

- Primary key: `user_id`
- Owner service: Workspace/Identity boundary
- May map to person_id
- May represent human or system actor

### Provider
Clinical actor role associated with a person and workspace.

- Primary key: `provider_id`
- Owner service: Workspace + People Management
- Related: person_id, workspace_id, NPI, DEA, credentials, specialties, licenses, availability, template preferences

### Staff Member
Operational role associated with a person and workspace.

- Primary key: `workspace_member_id` or `staff_member_id`
- Owner service: Workspace Service
- Related: role, permissions, assigned tasks

### Agent
Digital actor.

- Primary key: `agent_id`
- Owner service: Workspace Service / Agent Governance
- Rule: Agents are members or system actors with explicit permissions. Agents are not exempt from governance.

## Clinical Layer

### Patient
Clinical relationship between a person and a workspace.

- Primary key: `patient_id`
- Required: person_id, workspace_id, MRN
- Owner service: Patient Management Service
- Lifecycle: draft, active, inactive, deceased, archived

### MRN
Human-facing medical record number.

- Owner service: Patient Management Service
- Rule: MRN is not person_id, patient_id, user_id, or workspace_member_id
- Required properties: workspace-scoped, unique, immutable, server-generated, never reused
- Recommended format: `MRN-YYYYMMDD-XXXXXX`

### Encounter
Clinical interaction or visit event.

- Owner service: Note Generation / Patient Management boundary
- Examples: SNF admission, SNF follow-up, regulatory note, primary care follow-up, AWV, ACP, TCM, CCM

### Note
Clinical documentation artifact.

- Owner service: Note Generation Service
- Lifecycle: drafted, edited, saved, signed, amended, voided
- Rule: signed notes are immutable; amendments create new versions

### Patient State Event
Append-only update to patient memory.

- Owner service: Patient State Service
- Created from approved proposals or trusted deterministic events
- Never destroyed except by retention policy

### Patient Snapshot
Current derived view of patient state.

- Owner service: Patient State Service
- Rule: derived, not manually edited

### Medication, Allergy, Problem, Vital, Lab Result
Structured clinical state components.

- Owner service: Patient State Service
- Rule: updates require source and provenance; conflicts require review

## Operational Layer

### Appointment
Scheduled visit or service event.

- Owner service: Front Desk Service
- Lifecycle: requested, pending, confirmed, checked_in, ready, in_progress, completed, cancelled, no_show
- Rule: appointment state is operational and should not automatically pollute the clinical timeline

### Task
Operational work item.

- Owner service: Workbench/Admin Service or shared platform task service
- Lifecycle: created, assigned, in_progress, blocked, completed, cancelled
- Required: workspace_id, source_event, owner/assignee, status, priority

### Message / Communication Event
Communication across SMS, email, portal, voice, fax, chat, or agent channel.

- Owner service: Messaging Service
- Rule: every communication becomes an event; messages do not directly update patient state

### Document / Source Artifact
Uploaded, received, or generated artifact.

- Owner service: Ingestion Service for raw source; Workbench/Documentation for generated artifacts
- Rule: original preserved; extracted data never replaces original

### Workflow
Defined sequence of states and gates.

- Owner service: Orchestration Layer
- Rule: workflow definitions must state trigger, inputs, steps, owners, permissions, human review gates, completion criteria, and emitted events

## Administrative Layer

### Referral
Request and execution workflow for external or internal referral.

- Owner service: Workbench/Admin Service
- Lifecycle: requested, prepared, sent, scheduled, completed, closed

### Prior Authorization
Authorization workflow for medication, procedure, imaging, DME, or payer approval.

- Owner service: Workbench/Admin Service
- Lifecycle: requested, prepared, submitted, pending, approved, denied, expired, closed

### Signature Request
Document/order/script/certification requiring signature.

- Owner service: Workbench/Admin Service or Signature Center subproject
- Lifecycle: created, classified, matched, prepared, ready_for_review, ready_to_sign, signed, sent, completed, rejected, failed
- Rule: AI prepares. Human signs.

### Form / Form Submission
Structured data capture and signature artifact.

- Owner service: Patient Portal / Workbench boundary
- Rule: form submissions create events and may create patient-state proposals

### Records Request
Request to prepare and release records.

- Owner service: Workbench/Admin Service
- Rule: must be permissioned and audited

## Financial Layer

### Billing Candidate
Prepared billing object generated from signed note/encounter.

- Owner service: Billing Service
- Rule: AI may suggest; human/billing review required before claim submission

### Claim / Claim Package
Internal claim object converted by clearinghouse adapters.

- Owner service: Billing Service
- Rule: FLOR owns internal claim_package; clearinghouse adapters convert externally

### Payment / Invoice / Fee Schedule
Financial objects for insurance and self-pay workflows.

- Owner service: Billing Service
- Integration: Stripe or other rail is not financial truth; FLOR ledger/payment event is canonical


---

<!-- SOURCE: 03-workspace-model.md -->

# 03 - Workspace Model

## Purpose
Defines workspace as the highest business, security, governance, and multi-tenant boundary in FLOR CNS.

The uploaded service map describes Workspace as the isolation boundary, security boundary, ownership boundary, and multi-tenant scaling boundary. This document makes that a platform rule.

## Core Rule
Nothing operational exists outside workspace scope unless explicitly exempted.

Every object should answer:

```text
Which workspace owns this?
```

Examples that must be workspace-scoped:

- patient
- provider
- task
- note
- document
- appointment
- claim
- payment
- message
- referral
- form
- analytics
- agent
- workflow

## Workspace Service Owns

- workspace
- workspace settings
- workspace membership
- roles
- permissions
- invitations
- workspace policies
- provider assignment rules
- workspace resources
- workspace subscription and usage
- workspace agent management

## Workspace Loops

### Loop 1 - Workspace Creation
Trigger: new organization signs up.

Outputs:

- workspace_id
- workspace settings
- subscription/plan if applicable
- owner membership
- audit event

### Loop 2 - Workspace Configuration
Configuration includes:

- practice name
- address
- phone/fax
- timezone
- specialties
- branding/logo
- default templates
- scheduling rules
- autonomy policy
- billing rules
- notification rules
- retention rules

### Loop 3 - Workspace Membership
Member types may include:

- owner
- admin
- provider
- NP/PA
- nurse
- MA
- scheduler
- billing
- front desk
- staff
- agent
- read-only

Lifecycle:

- invited
- pending
- active
- suspended
- removed

Events:

- member.invited
- member.accepted
- member.removed
- role.changed

### Loop 4 - Provider Management
A workspace may have many providers.

Provider object includes:

- provider_id
- person_id
- workspace_id
- NPI
- DEA if applicable
- credentials
- specialties
- state licenses
- rendering status
- availability
- template preferences

Rule: provider_id is not workspace_id.

### Loop 5 - Role and Permission Management
Permissions must be role-based and scope-aware, not hardcoded.

Examples:

- Scheduler can view and create appointments, but cannot sign notes.
- Provider can view assigned patients and sign notes, but cannot modify subscription.
- Billing can view billing queues and claims, but not unrestricted clinical data unless policy permits.
- Agent can only use explicit tools/actions.

### Loop 6 - Multi-Provider Coordination
Patients may have:

- primary provider
- supervising provider
- covering provider
- facility/provider assignment
- shared pool assignment

Tasks, notes, messages, calls, results, and scheduling should route accordingly.

### Loop 7 - Workspace Resources
Shared assets include:

- templates
- forms
- protocols
- policies
- prompt libraries
- referral lists
- provider lists
- facility lists
- fee schedules

### Loop 8 - Workspace Analytics
Analytics Service owns metrics. Workspace controls visibility.

Examples:

- Provider sees own productivity.
- Admin sees practice-wide productivity.
- Owner sees full operations and revenue.

### Loop 9 - Workspace Billing and Subscription
Workspace subscription may include:

- plan
- seats
- provider count
- storage
- calls
- messages
- AI usage
- integrations

### Loop 10 - Workspace Agent Management
Agents become governed actors.

Examples:

- Front Desk Agent
- Documentation Agent
- Billing Agent
- Referral Agent
- Quality Agent

Rules:

- agent has identity
- agent has role
- agent has permissions
- agent has audit trail
- agent cannot bypass governance

### Loop 11 - Workspace Governance
Workspace owns policies for:

- autonomy
- scheduling
- approval requirements
- security
- retention
- notifications
- billing review
- patient portal access

### Loop 12 - Enterprise / Multi-Workspace
Future support for workspace groups:

- shared analytics
- shared providers
- shared agents
- shared resources

while preserving patient isolation.

## Governance Rules

1. Everything belongs to one workspace unless explicitly exempted.
2. Workspace isolation is mandatory.
3. Providers are not workspaces.
4. Providers belong to workspaces.
5. Agents are not special; they are governed actors.
6. Permissions are role-based, not hardcoded.
7. Ownership and assignment are explicit, never inferred.
8. Cross-workspace sharing requires explicit workflow and audit.


---

<!-- SOURCE: 04-person-patient-provider-model.md -->

# 04 - Person / Patient / Provider Model

## Purpose
Prevent identity fragmentation by clearly separating Person, Patient, Provider, User, Member, Contact, Caregiver, Proxy, and Agent.

## Core Principle
Every human starts as Person. Everything else is a role, relationship, or workspace membership.

```text
Person
├── Patient
├── Provider
├── Staff Member
├── Workspace Member
├── Caregiver
├── Healthcare Proxy
├── Family Member
├── Emergency Contact
├── Referring Provider
├── Facility Contact
└── Billing Contact
```

Digital actors follow the same governance pattern:

```text
Actor
└── Agent
```

## Person
Master identity.

Minimum fields:

- person_id
- legal_name
- preferred_name
- DOB when known
- sex/gender fields where relevant and legally appropriate
- phones
- emails
- addresses
- identifiers

Rules:

- person is never deleted without retention policy
- person may be inactive, merged, deceased, or archived
- person may hold multiple roles
- duplicate prevention must happen before creating a new person

## Patient
Clinical role inside a workspace.

Required:

- patient_id
- person_id
- workspace_id
- MRN
- status

Patient contains or relates to:

- demographics snapshot
- insurance
- primary provider
- facility
- care team
- patient state
- portal status

Rule: person_id is not patient_id.

## Provider
Clinical actor role inside workspace.

Required:

- provider_id
- person_id
- workspace_id
- credential/role

Optional/expected:

- NPI
- DEA
- state licenses
- specialties
- rendering status
- billing identifiers
- availability
- note template preferences

Rule: provider is not workspace. Provider belongs to workspace.

## Staff Member / Workspace Member
Operational actor inside workspace.

Examples:

- owner
- admin
- MA
- scheduler
- biller
- front desk
- clinical staff
- read-only

Rule: access is role + permission + scope.

## Caregiver / Proxy / Contact
Relationship-based roles.

Examples:

- spouse
- daughter
- son
- healthcare proxy
- POA
- guardian
- caregiver
- emergency contact
- attorney

Rules:

- relationship must be explicit
- authority must be documented
- proxy access must be scoped and auditable
- caregiver access must not imply full clinical access

## Relationship Graph
Relationships are objects.

Example:

```json
{
  "relationship_id": "...",
  "workspace_id": "...",
  "person_a_id": "...",
  "person_b_id": "...",
  "relationship_type": "daughter",
  "authority_type": "healthcare_proxy",
  "status": "active"
}
```

## MRN Rules
MRN is patient-only.

MRN must not equal:

- person_id
- patient_id
- user_id
- workspace_member_id

Recommended pattern:

```text
MRN-YYYYMMDD-XXXXXX
```

MRN must be:

- workspace-scoped
- unique
- immutable
- server-generated
- never reused

## Identity Resolution
Duplicate prevention uses:

- legal name
- DOB
- phone
- email
- MRN
- insurance member ID
- external IDs

If possible duplicate exists:

- do not auto-merge
- create duplicate candidate/review
- require human review for merge

## Corrections Current FLOR Must Support

- reliable manual patient creation
- DOB in patient creation
- address/phone in demographics
- subscriber/member ID in insurance
- emergency contacts
- caregiver/proxy model
- multi-provider support
- provider/patient ownership
- identity resolution


---

<!-- SOURCE: 05-service-boundaries.md -->

# 05 - Service Boundaries

## Purpose
Defines what each FLOR service owns, emits, consumes, and is forbidden to own.

Every canonical object has exactly one owner. Many services may read it or react to it, but only one service is authoritative.

## Complete Service Set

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

## Workspace Service
Owns:

- workspace
- workspace_member
- role
- permission
- invitation
- workspace_settings
- workspace_policy
- workspace_resources
- workspace_subscription
- agent membership

Emits:

- workspace.created
- workspace.updated
- member.invited
- member.joined
- role.changed
- policy.updated

Forbidden to own:

- patient state
- note content
- claim adjudication
- clinical documents

## People Management Service
Owns:

- person
- person identifiers
- relationships
- contact methods
- demographic identity fields
- authority/proxy relationships

Emits:

- person.created
- person.updated
- relationship.created
- contact_method.updated
- authority.documented

Forbidden to own:

- patient clinical state
- provider scheduling rules
- billing claims

## Patient Management Service
Owns:

- patient
- MRN
- patient demographics snapshot
- insurance objects
- patient attribution
- patient chart shell

Emits:

- patient.created
- patient.updated
- mrn.assigned
- demographics.updated
- insurance.added
- insurance.updated

Consumes:

- intake.submitted
- document.extracted
- call.caller_matched
- portal.profile_submitted

Forbidden to own:

- signed notes
- claim submission
- communication delivery

## Patient State Service
Owns:

- patient_state_event
- patient_state_proposal
- patient_snapshot
- clinical/admin/quality state projections

Emits:

- patient_state.proposed
- patient_state.approved
- patient_state.rejected
- patient_snapshot.updated

Consumes:

- note.signed
- document.extracted
- lab.received
- message.classified
- portal.form_submitted

Forbidden to own:

- raw source artifact
- signed note truth
- billing ledger

## Ingestion Service
Owns:

- ingestion_item
- source_artifact
- extraction_job
- classification_job
- structured_facts
- patient_match_candidate
- provenance

Emits:

- document.received
- document.classified
- document.extracted
- ingestion.failed
- structured_facts.created
- patient_match.proposed

Consumes:

- files/uploads/fax/email/portal/Metriport/FHIR/messages/calls

Forbidden to own:

- final patient state
- claims
- appointments

## Note Generation Service
Owns:

- encounter
- draft_note
- note_template
- signed_note
- note_version
- note_source_context

Emits:

- note.drafted
- note.saved
- note.signed
- note.amended
- billing_candidate.requested
- patient_state.proposal_requested
- admin_action.detected

Consumes:

- patient_snapshot.updated
- document.extracted
- appointment.completed
- provider.dictation_received

Forbidden to own:

- claim submission
- final patient state commit
- referral execution

## Front Desk Service
Owns:

- incoming_item
- appointment_request
- appointment
- callback_request
- check_in_status
- scheduling workflow
- escalation

Emits:

- call.received
- incoming_item.created
- intent.detected
- appointment.requested
- appointment.booked
- appointment.cancelled
- callback.created
- escalation.created

Consumes:

- message.received
- portal.request_submitted
- patient/provider availability
- workspace scheduling policy

Forbidden to own:

- patient clinical truth
- billing ledger
- clinical interpretation

## Workbench/Admin Service
Owns:

- admin_action
- signature_request
- referral_case
- prior_auth_case
- records_request
- document_packet
- order_candidate
- portal_task
- external_portal_link

Emits:

- admin_action.created
- signature.requested
- signature.completed
- referral.created
- referral.sent
- prior_auth.created
- records_request.completed
- packet.generated

Consumes:

- note.signed
- admin_action.detected
- front_desk.task_created
- document.extracted
- patient_snapshot.updated

Forbidden to own:

- patient state truth
- signed clinical note truth
- claim adjudication

## Billing Service
Owns:

- billing_candidate
- charge
- service_line
- claim
- claim_line
- claim_package
- invoice
- payment
- denial
- fee_schedule

Emits:

- billing_candidate.created
- claim.created
- claim.validated
- claim.submitted
- claim.paid
- claim.denied
- invoice.sent
- invoice.paid
- payment.received

Consumes:

- note.signed
- encounter.completed
- insurance.updated
- payment.webhook_received

Forbidden to own:

- clinical note content
- patient state truth
- clearinghouse network routing beyond adapter

## Messaging Service
Owns:

- communication_event
- conversation
- message
- notification
- delivery_receipt
- campaign
- participant

Emits:

- message.received
- message.sent
- message.delivered
- message.failed
- notification.created
- campaign.sent

Consumes:

- workflow.notification_requested
- portal.message_submitted
- front_desk.outbound_requested

Forbidden to own:

- patient state mutation
- claim creation
- clinical interpretation

## Patient Portal Service
Owns:

- portal_user
- portal_session
- portal_access
- portal_request
- trusted_device
- portal_preferences

Emits:

- portal.signup_started
- portal.form_submitted
- portal.message_submitted
- portal.payment_started
- portal.document_uploaded
- portal.access_granted

Consumes:

- patient_snapshot.updated
- appointment.status_changed
- invoice.sent
- message.sent

Forbidden to own:

- clinical truth
- claim truth
- appointment truth outside Front Desk policy

## Integration Service
Owns:

- integration_connection
- integration_credential_reference
- external_identifier
- webhook_event
- sync_job
- sync_result
- integration_mapping
- integration_error

Emits:

- integration.webhook_received
- integration.event_validated
- integration.sync_completed
- external_data.received
- payment.webhook_received

Consumes:

- approved exports from Billing, Workbench, Messaging, Ingestion

Forbidden to own:

- canonical clinical state
- direct patient state mutation
- ungoverned credentials

## Analytics Service
Owns:

- analytics_event
- metric_definition
- metric_snapshot
- dashboard_card
- goal
- reward_event
- ai_performance_event

Emits:

- metric.snapshot_created
- insight.generated
- alert.generated

Consumes:

- all platform events

Forbidden to own:

- source-of-truth data
- patient state truth
- billing ledger truth

## Agent/Orchestration Layer
Owns:

- workflow_definition
- workflow_instance
- workflow_step
- workflow_policy
- tool_contract
- agent_action_request
- agent_action_result

Emits:

- workflow.started
- workflow.step_completed
- workflow.blocked
- workflow.completed
- agent_action.proposed
- agent_action.executed
- agent_action.rejected

Consumes:

- platform events
- service policies
- tool results

Forbidden to own:

- clinical truth
- billing truth
- identity truth
- workspace truth


---

<!-- SOURCE: 06-event-contracts.md -->

# 06 - Event Contracts

## Purpose
Events are the nerve signals of FLOR CNS. This document defines how events should be named, scoped, structured, stored, and consumed.

## Universal Event Shape
Every platform event should include:

```json
{
  "event_id": "uuid",
  "event_name": "domain.action",
  "event_version": 1,
  "workspace_id": "uuid",
  "actor_id": "uuid-or-system",
  "actor_type": "user|provider|staff|agent|system|patient|external_system",
  "source_service": "front_desk",
  "target_type": "patient|note|claim|task|message|document|workflow",
  "target_id": "uuid",
  "person_id": "uuid|null",
  "patient_id": "uuid|null",
  "provider_id": "uuid|null",
  "correlation_id": "string|null",
  "causation_id": "event_id|null",
  "payload": {},
  "metadata": {},
  "created_at": "timestamp"
}
```

## Event Rules
1. All major events are workspace-scoped.
2. Events are append-only.
3. Events do not contain raw secrets.
4. Events should avoid raw PHI where possible; store references to source objects.
5. Events must be versioned.
6. Events must identify producer service.
7. Events should identify consumers or intended next services.
8. Event names use `domain.action` format.

## Core Event Domains

### Workspace Events
- workspace.created
- workspace.updated
- workspace.suspended
- workspace.archived
- member.invited
- member.joined
- member.removed
- role.changed
- policy.updated

### People Events
- person.created
- person.updated
- relationship.created
- relationship.updated
- contact_method.added
- contact_method.verified
- authority.documented
- duplicate_candidate.created

### Patient Events
- patient.created
- patient.updated
- mrn.assigned
- demographics.update_proposed
- demographics.updated
- demographics.conflict_detected
- insurance.added
- insurance.updated
- insurance.conflict_detected
- billing_readiness.updated

### Patient State Events
- patient_state.proposed
- patient_state.approved
- patient_state.rejected
- patient_snapshot.rebuilt
- diagnosis.added
- medication.added
- allergy.added
- social_history.updated
- functional_status.updated
- quality_gap.detected

### Ingestion Events
- ingestion.received
- document.uploaded
- document.classified
- document.extracted
- document.patient_match_proposed
- document.patient_matched
- structured_facts.created
- ingestion.failed
- ingestion.retry_requested

### Note Events
- encounter.created
- note.drafted
- note.saved
- note.signed
- note.amended
- note.voided
- billing_candidate.requested
- patient_state.proposal_requested
- admin_action.detected

### Front Desk Events
- incoming_item.created
- call.received
- caller.matched
- intent.detected
- appointment.requested
- appointment.booked
- appointment.cancelled
- appointment.checked_in
- appointment.completed
- callback.created
- escalation.created

### Workbench/Admin Events
- task.created
- task.assigned
- task.completed
- admin_action.created
- signature.requested
- signature.ready_for_review
- signature.signed
- referral.created
- referral.sent
- prior_auth.created
- records_request.created
- packet.generated

### Billing Events
- billing_candidate.created
- billing_candidate.reviewed
- claim.created
- claim.validated
- claim.submitted
- claim.accepted
- claim.denied
- claim.paid
- invoice.created
- invoice.sent
- invoice.paid
- payment.received
- refund.issued

### Messaging Events
- communication.received
- message.received
- message.sent
- message.delivered
- message.failed
- notification.created
- conversation.created
- campaign.sent

### Portal Events
- portal.signup_started
- portal.access_granted
- portal.form_submitted
- portal.document_uploaded
- portal.message_submitted
- portal.payment_started
- portal.agent_request_created

### Integration Events
- integration.connected
- integration.webhook_received
- integration.event_validated
- external_data.received
- external_identifier.mapped
- sync.started
- sync.completed
- sync.failed
- payment.webhook_received

### Analytics Events
- analytics_event.created
- metric.snapshot_created
- insight.generated
- ai_performance.updated
- quality_gap.closed

### Agent/Workflow Events
- workflow.started
- workflow.step_started
- workflow.step_completed
- workflow.blocked
- workflow.completed
- workflow.failed
- agent_action.proposed
- agent_action.executed
- agent_action.rejected
- agent_claim_without_execution.detected

## Event Promotion Rules
Not every event belongs on the patient timeline.

### Operational event only
- appointment.checked_in
- message.delivered
- claim.submitted
- task.assigned

### Candidate for patient timeline
- admission started
- note signed
- clinical document attached
- medication reconciliation completed
- referral sent
- records released

### Always audit, not timeline
- permission changed
- agent action rejected
- failed webhook
- billing claim denied

## Analytics Rule
If a workflow matters, emit an event. Analytics should measure real events, not summaries.

## Future `platform_events` Table
A future platform_events table should normalize all service events without immediately deleting legacy service-specific event tables.

Recommended migration approach:

1. Keep legacy event/audit tables.
2. Add platform_events append-only table.
3. Add helpers to emit both legacy and platform events.
4. Build analytics from platform_events.
5. Slowly migrate consumers.


---

<!-- SOURCE: 07-workflow-registry.md -->

# 07 - Workflow Registry

## Purpose
Defines how FLOR workflows should be described before they are implemented. Workflows are the repeatable loops that turn events into outcomes.

## Universal Workflow Template
Each workflow definition must include:

- workflow_name
- owner_service
- trigger_event
- input objects
- required workspace scope
- actor types
- steps
- state transitions
- human review gates
- output objects
- emitted events
- completion criteria
- failure states
- rollback/amendment plan
- analytics metrics

## Workflow States
Common lifecycle:

```text
created
started
waiting_for_input
in_progress
needs_review
blocked
completed
cancelled
failed
archived
```

## Priority Workflows for Platform Spine
Start with these five before broad orchestration:

1. Patient Intake
2. Appointment Scheduling
3. Note Finalization
4. Document Ingestion to Patient Match
5. Task Lifecycle

## Workflow 1 - Patient Intake
Trigger:

- new patient call
- manual create patient
- portal intake
- CSV upload
- facility admission
- document upload

Inputs:

- legal name
- DOB
- sex
- phone
- address
- email
- insurance
- primary provider if known
- facility if applicable

Steps:

1. scope to workspace
2. create/find person
3. duplicate check
4. create patient role in workspace
5. generate MRN
6. save demographics
7. save insurance candidate or active insurance
8. create patient_state_event
9. emit patient.created
10. show in census/chart

Human review gates:

- duplicate candidate
- conflicting identity
- conflicting insurance
- missing required fields

Completion:

- active patient record exists with MRN and workspace scope

## Workflow 2 - Appointment Scheduling
Trigger:

- patient/caregiver call
- portal request
- outbound outreach
- follow-up task

Steps:

1. identify caller/person
2. identify patient or create appointment_request if uncertain
3. classify scheduling intent
4. validate non-urgent nature
5. validate patient/provider/workspace policy
6. collect reason and preferred window
7. check availability
8. book appointment or create request
9. emit appointment.booked or appointment.requested
10. send confirmation or staff task

Hard rule:
The agent may only say appointment is booked if canonical appointment state equals booked.

## Workflow 3 - Note Finalization
Trigger:

- provider creates draft
- AI generates draft
- provider saves/signs note

Steps:

1. select workspace/patient/provider/encounter
2. gather patient snapshot and source context
3. generate draft
4. provider edits
5. save edited content as draft
6. provider signs
7. lock signed version
8. create billing candidate
9. create patient_state_proposals
10. detect admin_action_candidates
11. emit note.signed

Human review:

- signing provider must approve final note
- billing candidate reviewed before claim
- patient state proposals reviewed if new/conflicting

## Workflow 4 - Document Ingestion to Patient Match
Trigger:

- PDF/image/fax/email/upload/portal document received

Steps:

1. store original source artifact
2. assign workspace_id
3. classify document
4. extract text/data
5. create structured facts
6. attempt patient match
7. if match uncertain, create review task
8. attach to patient if approved
9. create patient_state_proposals if relevant
10. route to notes/workbench/billing/front desk as appropriate

Rule:
Uncertain match must never silently attach to patient.

## Workflow 5 - Task Lifecycle
Trigger:

- front desk interaction
- note-to-admin detection
- workbench action
- billing issue
- quality gap
- integration failure

Steps:

1. create task with workspace_id and source_event
2. assign owner/role/provider/team
3. set priority and due date
4. work begins
5. blocked/completed/cancelled state changes
6. emit task events
7. analytics updates

Rule:
Tasks must have explicit ownership. Never infer silently.

## Future Workflows

### Medication Renewal
Request received -> patient/medication/pharmacy matched -> renewal candidate created -> provider review -> signed/transmitted/recorded -> audit/event.

### Signature Center
Document/order/script/certificate received -> classified -> patient/provider matched -> packet prepared -> provider signs -> sent/stored -> event emitted.

### Billing Handoff
Signed note -> billing candidate -> claim package -> review -> clearinghouse adapter -> status updates -> revenue analytics.

### Referral
Referral need detected -> referral case -> packet prepared -> approval -> send/fax/API -> status tracking -> completion.

### Prior Authorization
Need detected -> prior_auth_case -> support packet -> approval -> submission -> status tracking.

### Records Request
Request received -> authorization verified -> packet generated -> approval/release -> audit.

## Orchestration Rule
The orchestrator may start workflows and move them through states. It may not bypass owner service permissions or commit prohibited actions.


---

<!-- SOURCE: 08-patient-state-specification.md -->

# 08 - Patient State Specification

## Purpose
Patient State is FLOR's living memory of the patient. It is the canonical longitudinal representation that other services consume.

Patient State is not:

- a note
- a PDF
- a fax
- a lab
- a diagnosis list alone
- a chatbot summary

Patient State is:

- continuously updated
- append-only
- reviewable
- auditable
- structured
- derived from approved events and trusted deterministic sources

## Core Concepts

### Patient Timeline
Historical record of selected visible events.

### Patient State
Current governed truth about the patient.

### Patient State Event
Append-only update to patient memory.

### Patient State Proposal
Suggested update awaiting validation/review.

### Patient Snapshot
Derived current view.

## Patient State Sections

### Identity State
- name
- DOB
- sex/gender where relevant
- MRN
- contact information
- preferred language

### Clinical State
- active diagnoses
- problem list
- allergies
- PMH
- PSH
- family history
- social history
- functional status
- cognitive status
- behavioral status

### Medication State
- active medications
- recent medication changes
- discontinued medications
- high-risk medications
- reconciliation status

### Care State
- primary provider
- supervising provider
- covering provider
- facility
- consultants
- pharmacy
- caregivers
- healthcare proxy
- emergency contacts

### Administrative State
- insurance
- billing readiness
- portal status
- consent status
- advance directives
- records release status

### Quality State
- BP screening
- A1C
- depression screening
- fall risk
- vaccines
- breast cancer screening
- colon cancer screening
- AWV status
- ACP status

## Universal Patient State Loop

```text
source arrives
-> extraction/classification
-> patient match
-> state update proposal
-> review if needed
-> approved patient_state_event
-> snapshot rebuild
-> downstream services consume snapshot
```

## What Feeds Patient State

- ingestion service: PDFs, fax, email, uploads, Metriport, FHIR, labs
- notes: admission, follow-up, regulatory, primary care, AWV, TCM, ACP
- front desk: phone/address/insurance/caregiver updates
- portal: forms, questionnaires, patient-reported history
- messaging: structured patient updates
- workbench: records, referrals, forms, signed documents
- billing: insurance and financial readiness state
- devices/wearables: signals and trends as proposals

## What Consumes Patient State

- note generation
- front desk
- billing
- analytics
- workbench/admin
- patient portal
- messaging
- integration adapters
- future agents

## Governance Rules

1. Nothing directly updates Patient State without an event or approved deterministic process.
2. Most extracted facts become proposals first.
3. Every update has a source.
4. Every update is reversible by new event/amendment, not destructive overwrite.
5. Snapshot is derived, not manually edited.
6. Conflicting information requires review.
7. Low-confidence AI extraction requires review.
8. Patient State is workspace-scoped.
9. Patient State never crosses workspace boundaries without explicit sharing governance.
10. Source provenance is mandatory.

## Example Event

```json
{
  "event_name": "patient_state.proposed",
  "workspace_id": "...",
  "patient_id": "...",
  "source_type": "hospital_discharge_pdf",
  "source_id": "...",
  "changes": [
    {"type": "diagnosis_added", "value": "CHF", "confidence": 0.86},
    {"type": "medication_added", "value": "Lasix", "confidence": 0.82},
    {"type": "allergy_added", "value": "Penicillin", "confidence": 0.91}
  ],
  "status": "needs_review"
}
```

## Required Tests

- approved diagnosis updates snapshot
- rejected proposal does not update snapshot
- source is preserved
- snapshot rebuild is deterministic
- conflicting medication requires review
- workspace isolation prevents leakage
- note signed creates proposal, not direct mutation
- document extraction creates proposal, not direct mutation


---

<!-- SOURCE: 09-agent-governance.md -->

# 09 - Agent Governance

## Purpose
Defines how AI agents may operate inside FLOR CNS.

Agents are workers inside governed workflows. They are not the source of truth.

## Core Agent Rule
AI may prepare. Humans and deterministic services commit when required.

## Agent Actor Model
Every agent must have:

- agent_id
- workspace_id or system scope
- role
- permissions
- allowed tools
- forbidden tools/actions
- audit trail
- owner/responsible human or service

## Allowed Agent Actions
Agents may:

- classify messages/documents
- summarize source artifacts
- extract structured facts
- propose patient-state updates
- draft notes
- prepare referrals/prior auths/packets
- create task candidates
- route work
- call deterministic tools within scope
- explain status from canonical state

## Forbidden Agent Actions
Agents may not:

- diagnose autonomously
- prescribe autonomously
- sign documents
- sign notes
- finalize claims
- submit claims without policy approval
- change medications directly
- silently update patient state
- bypass RLS
- bypass workspace boundaries
- bypass role permissions
- claim success without canonical state

## Voice/Front Desk Anti-Hallucination Rule
The voice agent is not allowed to generate final operational success language on its own.

Allowed only if canonical state proves success:

- "You are scheduled..." requires appointment.status = booked.
- "Your request was sent..." requires appointment_request/task exists.
- "A staff member will follow up..." requires escalation/task exists or fallback task created.

If no canonical state exists, agent must say a safe fallback.

## Agent Tool Contract Rules
Every tool call must include:

- workspace_id
- correlation_id
- actor/agent identity
- tool name
- validated args
- deterministic schema
- rejection path
- audit event

Rejected tool calls must create PHI-safe rejection audit.

## Agent Output Classes

### Safe without review
- summary for staff
- classification label
- task draft
- missing info request
- non-clinical status update

### Requires human review
- medication renewal candidate
- referral packet
- prior auth packet
- clinical patient-state proposal
- billing candidate
- records release packet

### Prohibited without explicit advanced governance
- diagnosis
- treatment decision
- prescription transmission
- claim submission
- clinical result interpretation to patient

## Agent Events
- agent_action.proposed
- agent_action.executed
- agent_action.rejected
- agent_tool.invoked
- agent_tool.rejected
- agent_claim_without_execution.detected
- agent_boundary_violation.detected

## Agent-to-Agent Rules
Future agent-to-agent communication must still follow:

- identity
- workspace scope
- permissions
- event logging
- tool contract
- human review gates
- no bypass of FLOR governance

## Testing Requirements
Every agentic workflow must test:

- allowed path succeeds
- forbidden action rejected
- missing workspace fails closed
- cross-workspace access blocked
- rejection audit created
- no raw PHI/secrets in logs
- hallucinated success detected or impossible by design
- no writer called on invalid args


---

<!-- SOURCE: 10-permissions-matrix.md -->

# 10 - Permissions Matrix

## Purpose
Defines default role capabilities. Final implementation may be workspace-configurable, but must not be weaker than this governance baseline.

## Roles

- Owner
- Admin
- Provider
- NP/PA
- Clinical Staff
- Front Desk / Scheduler
- Billing Staff
- Workbench/Admin Staff
- Read Only
- Patient
- Caregiver / Proxy
- Agent
- External System

## Permission Concepts

Actions:

- create
- read
- update
- delete/archive
- assign
- approve
- sign
- submit
- export
- message
- view analytics

Scopes:

- workspace-wide
- assigned patients
- assigned provider panel
- task-owned objects
- self/patient portal scope

## Baseline Matrix

| Object/Action | Owner | Admin | Provider | Clinical Staff | Front Desk | Billing | Workbench | Patient/Proxy | Agent |
|---|---|---|---|---|---|---|---|---|---|
| Workspace settings | Full | Manage | View | No | No | No | No | No | No |
| Members/roles | Full | Manage limited | No | No | No | No | No | No | No |
| Patient demographics | Full | Manage | Manage assigned | Update limited | Update limited | Read billing fields | Read/update task fields | Submit proposals | Propose only |
| Patient state | Full | Read/manage workflow | Review/approve assigned | Propose | Propose | Read billing-relevant | Propose | View allowed/propose | Propose only |
| Notes | Full | View per policy | Create/sign assigned | Draft/support | No | Read billing summary | Read task-linked | No | Draft only |
| Appointments | Full | Manage | Manage assigned | View/update limited | Manage | View billing-relevant | View task-linked | Request/manage own | Manage only if policy permits |
| Tasks | Full | Manage | Manage assigned | Manage assigned | Manage assigned | Manage billing tasks | Manage admin tasks | View/request own | Create/update allowed tasks |
| Billing candidates | Full | Manage | Review assigned | No | No | Manage | No | No | Prepare only |
| Claims | Full | Manage | Review if policy | No | No | Submit/manage | No | No | Prepare only |
| Payments/invoices | Full | Manage | View limited | No | No | Manage | No | Pay own | No direct ledger mutation |
| Messages | Full | Manage | Assigned threads | Assigned threads | Manage front desk | Billing threads | Admin threads | Own/proxy threads | Send only via policy |
| Documents | Full | Manage | Assigned clinical docs | Task-linked | Intake docs | Billing docs | Admin docs | Own/proxy uploads | Extract/classify only |
| Signature requests | Full | Manage | Sign own authority | Prepare | No | No | Prepare/manage | No | Prepare only |
| Referrals/prior auth | Full | Manage | Approve/sign if needed | Prepare | Intake/status | Billing support | Manage | Request/status | Prepare only |
| Analytics | Full | Workspace | Own/provider panel | Limited | Front desk metrics | Billing metrics | Workbench metrics | No | Agent performance only |

## Non-Negotiable Rules

1. Patients/proxies cannot directly modify clinical truth.
2. Agents cannot sign.
3. Agents cannot submit claims.
4. Agents cannot prescribe.
5. Agents cannot bypass human review gates.
6. Billing cannot modify signed clinical documentation.
7. Front desk cannot independently interpret clinical results.
8. Workspace admin cannot bypass RLS.
9. Cross-workspace access requires explicit approved sharing.
10. Every privileged action is audited.

## Trusted Device / Session Rule
Trusted devices may reduce login friction only if compliant with security policy. Trusted device does not reduce authorization requirements.


---

<!-- SOURCE: 11-development-guardrails.md -->

# 11 - Development Guardrails

## Purpose
Mandatory guardrails for Lovable, Cursor, AI coding agents, contractors, and engineers working on FLOR CNS.

## Universal Build Rules

1. Do not make broad unrelated changes.
2. Do not refactor unrelated files.
3. Do not weaken RLS.
4. Do not bypass auth.
5. Do not disable audit logging.
6. Do not merge Person and Patient.
7. Do not treat Provider as Workspace.
8. Do not allow cross-workspace leakage.
9. Do not silently update Patient State.
10. Do not allow AI to become source of truth.
11. Do not add destructive migrations.
12. Do not delete data without explicit approval.
13. Do not store secrets in logs or client code.
14. Do not log raw PHI in public logs.
15. Do not invent missing architecture.

## Required Plan Format
Every implementation plan must include:

- goal
- files to edit
- files not to touch
- tables affected
- migrations required or not required
- RLS impact
- events emitted
- workflows affected
- tests to run
- rollback plan
- stop-and-report conditions

## Required Tests
Depending on touched area, include:

- TypeScript compile
- targeted unit tests
- RLS/workspace isolation tests
- workflow state tests
- audit row tests
- invalid args fail-closed tests
- cross-workspace negative tests
- no-PHI-in-logs tests
- rollback verification

## Stop-and-Report Conditions
Stop and ask/report if:

- required table or column does not exist
- existing architecture contradicts constitution
- RLS policy is unclear
- change requires broad refactor
- patient/person/provider relationship is ambiguous
- workflow owner is unclear
- event name conflicts with existing event
- schema migration could be destructive
- test failure is unrelated but blocks confidence

## Migration Rules

- additive migrations only unless explicitly approved
- include rollback SQL when possible
- do not drop columns/tables
- do not rename columns/tables without migration plan
- do not disable RLS
- do not grant broad service access to client

## Agent/AI Build Rules

- AI outputs are proposals unless explicitly deterministic and low-risk
- agent tool schemas must be strict
- invalid args fail closed
- every rejection audited metadata-only
- tool success language must be state-gated
- human review required for high-risk domains

## Workbench / Subproject Rule
Subprojects may own workflows, but FLOR Core owns shared truth.

Subproject may own:

- workflow UI
- service-specific tables
- task queues
- agent tools

Subproject must not create duplicate:

- patient truth
- person truth
- provider truth
- workspace truth
- audit truth
- event truth


---

<!-- SOURCE: 12-platform-roadmap.md -->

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


---

<!-- SOURCE: 13-lovable-implementation-prompt.md -->

# 13 - Hardened Lovable Prompt for FLOR CNS Constitution

Use this prompt when uploading this constitution package to Lovable.

---

You are working on FLOR CNS.

Before planning or implementing anything, read the uploaded FLOR CNS Constitution v1.0 package.

The constitution is authoritative for architecture unless existing code directly contradicts it. If code contradicts the constitution, do not silently rewrite the system. Stop and report the conflict.

## Mandatory Architecture Rules

- Workspace is the highest business boundary.
- Every major object must be workspace-scoped unless explicitly exempted.
- Person is distinct from Patient.
- Provider is distinct from Workspace.
- Agents are governed actors, not exempt systems.
- AI may prepare, classify, summarize, extract, route, and draft.
- AI may not become source of truth.
- AI may not sign, prescribe, finalize claims, bypass RLS, bypass permissions, or claim success without canonical state.
- Patient State updates must be event-backed and auditable.
- High-risk patient state updates must be proposals before commit.
- Analytics reads events and is not source of truth.
- Integrations are adapters; FLOR owns canonical state and governance.

## Required Work Style

For every request:

1. Identify which constitution documents apply.
2. Identify the owner service.
3. Identify canonical objects affected.
4. Identify events emitted.
5. Identify workflow affected.
6. Identify permissions/governance affected.
7. Identify files/tables likely touched.
8. Identify files/tables not to touch.
9. Provide tests.
10. Provide rollback.
11. Stop and report if scope becomes larger than requested.

## Hard Guardrails

Do not:

- weaken RLS
- bypass auth
- disable audit
- create cross-workspace leakage
- merge Person and Patient
- make Provider equal Workspace
- create destructive migrations
- refactor unrelated files
- invent architecture not supported by constitution or code
- create duplicate patient/person/provider truth
- put raw PHI, secrets, JWTs, HMAC keys, transcripts, or request bodies into logs

## Stop Conditions

Stop and report if:

- workspace scoping is unclear
- owner service is unclear
- canonical object conflicts exist
- RLS impact is uncertain
- tests cannot be run
- implementation would require unrelated refactor
- requested behavior conflicts with constitution

## Output Format

Before implementation, provide a plan with:

- scope
- affected services
- affected objects
- affected events
- affected workflows
- files to edit
- files not to touch
- migrations
- tests
- rollback
- stop/report conditions

Only implement after plan approval.
