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
