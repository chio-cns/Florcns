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
