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
