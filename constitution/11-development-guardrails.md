# 11 - Development Guardrails

## Purpose
Mandatory guardrails for Lovable, Cursor, AI coding agents, contractors, and engineers working on FLOR CNS.

## Universal Build Rules

1. Do not make broad unrelated changes.
2. Do not refactor unrelated files.
3. Do not weaken RLS.
4. Do not bypass auth.
5. Do not disable audit logging.
6. Do not merge Person and Patient.
7. Do not treat Provider as Workspace.
8. Do not allow cross-workspace leakage.
9. Do not silently update Patient State.
10. Do not allow AI to become source of truth.
11. Do not add destructive migrations.
12. Do not delete data without explicit approval.
13. Do not store secrets in logs or client code.
14. Do not log raw PHI in public logs.
15. Do not invent missing architecture.

## Required Plan Format
Every implementation plan must include:

- goal
- files to edit
- files not to touch
- tables affected
- migrations required or not required
- RLS impact
- events emitted
- workflows affected
- tests to run
- rollback plan
- stop-and-report conditions

## Required Tests
Depending on touched area, include:

- TypeScript compile
- targeted unit tests
- RLS/workspace isolation tests
- workflow state tests
- audit row tests
- invalid args fail-closed tests
- cross-workspace negative tests
- no-PHI-in-logs tests
- rollback verification

## Stop-and-Report Conditions
Stop and ask/report if:

- required table or column does not exist
- existing architecture contradicts constitution
- RLS policy is unclear
- change requires broad refactor
- patient/person/provider relationship is ambiguous
- workflow owner is unclear
- event name conflicts with existing event
- schema migration could be destructive
- test failure is unrelated but blocks confidence

## Migration Rules

- additive migrations only unless explicitly approved
- include rollback SQL when possible
- do not drop columns/tables
- do not rename columns/tables without migration plan
- do not disable RLS
- do not grant broad service access to client

## Agent/AI Build Rules

- AI outputs are proposals unless explicitly deterministic and low-risk
- agent tool schemas must be strict
- invalid args fail closed
- every rejection audited metadata-only
- tool success language must be state-gated
- human review required for high-risk domains

## Workbench / Subproject Rule
Subprojects may own workflows, but FLOR Core owns shared truth.

Subproject may own:

- workflow UI
- service-specific tables
- task queues
- agent tools

Subproject must not create duplicate:

- patient truth
- person truth
- provider truth
- workspace truth
- audit truth
- event truth
