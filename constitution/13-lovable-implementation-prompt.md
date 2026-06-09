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
