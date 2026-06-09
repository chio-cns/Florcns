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
