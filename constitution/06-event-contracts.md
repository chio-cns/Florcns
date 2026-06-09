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
