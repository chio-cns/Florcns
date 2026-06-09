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
