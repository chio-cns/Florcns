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
