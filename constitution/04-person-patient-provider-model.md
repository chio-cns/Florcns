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
