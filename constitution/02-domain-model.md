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
