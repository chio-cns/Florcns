# 10 - Permissions Matrix

## Purpose
Defines default role capabilities. Final implementation may be workspace-configurable, but must not be weaker than this governance baseline.

## Roles

- Owner
- Admin
- Provider
- NP/PA
- Clinical Staff
- Front Desk / Scheduler
- Billing Staff
- Workbench/Admin Staff
- Read Only
- Patient
- Caregiver / Proxy
- Agent
- External System

## Permission Concepts

Actions:

- create
- read
- update
- delete/archive
- assign
- approve
- sign
- submit
- export
- message
- view analytics

Scopes:

- workspace-wide
- assigned patients
- assigned provider panel
- task-owned objects
- self/patient portal scope

## Baseline Matrix

| Object/Action | Owner | Admin | Provider | Clinical Staff | Front Desk | Billing | Workbench | Patient/Proxy | Agent |
|---|---|---|---|---|---|---|---|---|---|
| Workspace settings | Full | Manage | View | No | No | No | No | No | No |
| Members/roles | Full | Manage limited | No | No | No | No | No | No | No |
| Patient demographics | Full | Manage | Manage assigned | Update limited | Update limited | Read billing fields | Read/update task fields | Submit proposals | Propose only |
| Patient state | Full | Read/manage workflow | Review/approve assigned | Propose | Propose | Read billing-relevant | Propose | View allowed/propose | Propose only |
| Notes | Full | View per policy | Create/sign assigned | Draft/support | No | Read billing summary | Read task-linked | No | Draft only |
| Appointments | Full | Manage | Manage assigned | View/update limited | Manage | View billing-relevant | View task-linked | Request/manage own | Manage only if policy permits |
| Tasks | Full | Manage | Manage assigned | Manage assigned | Manage assigned | Manage billing tasks | Manage admin tasks | View/request own | Create/update allowed tasks |
| Billing candidates | Full | Manage | Review assigned | No | No | Manage | No | No | Prepare only |
| Claims | Full | Manage | Review if policy | No | No | Submit/manage | No | No | Prepare only |
| Payments/invoices | Full | Manage | View limited | No | No | Manage | No | Pay own | No direct ledger mutation |
| Messages | Full | Manage | Assigned threads | Assigned threads | Manage front desk | Billing threads | Admin threads | Own/proxy threads | Send only via policy |
| Documents | Full | Manage | Assigned clinical docs | Task-linked | Intake docs | Billing docs | Admin docs | Own/proxy uploads | Extract/classify only |
| Signature requests | Full | Manage | Sign own authority | Prepare | No | No | Prepare/manage | No | Prepare only |
| Referrals/prior auth | Full | Manage | Approve/sign if needed | Prepare | Intake/status | Billing support | Manage | Request/status | Prepare only |
| Analytics | Full | Workspace | Own/provider panel | Limited | Front desk metrics | Billing metrics | Workbench metrics | No | Agent performance only |

## Non-Negotiable Rules

1. Patients/proxies cannot directly modify clinical truth.
2. Agents cannot sign.
3. Agents cannot submit claims.
4. Agents cannot prescribe.
5. Agents cannot bypass human review gates.
6. Billing cannot modify signed clinical documentation.
7. Front desk cannot independently interpret clinical results.
8. Workspace admin cannot bypass RLS.
9. Cross-workspace access requires explicit approved sharing.
10. Every privileged action is audited.

## Trusted Device / Session Rule
Trusted devices may reduce login friction only if compliant with security policy. Trusted device does not reduce authorization requirements.
