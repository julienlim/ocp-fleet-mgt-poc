# API

REST API on the hub under `/apis/fleet.agent.openshift.io/v1alpha1` (namespace-scoped) and aggregated `/api/fleet/v1` convenience layer.

## Behavioral Rules

### Core Resources

| Resource | Verbs | Description |
|----------|-------|-------------|
| `FleetInventory` | get, list, watch | Aggregated cluster/zone view |
| `FleetWorkflow` | create, get, list, patch, delete | Running workflow instance |
| `FleetPlan` | get, list | Generated plan (read-only via workflow) |
| `FleetProposal` | get, create (from plan) | Mutation bundle |
| `FleetApproval` | create, patch | Approve/reject |
| `WorkflowTemplate` | CRUD | `[PLANNED: FA-0400]` |

### Key Endpoints (aggregated)

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/fleet/v1/inventory` | Fleet matrix, filters |
| POST | `/api/fleet/v1/workflows` | Start workflow `{type, mode, scope, trigger}` |
| GET | `/api/fleet/v1/workflows/{id}` | Status, plan, steps |
| POST | `/api/fleet/v1/workflows/{id}/approve` | Approval decision |
| POST | `/api/fleet/v1/workflows/{id}/execute` | Run approved proposal |
| POST | `/api/fleet/v1/query` | NL entry → workflow draft (via Lightspeed) |
| GET | `/api/fleet/v1/transcripts/{id}` | Audit transcript (RBAC) |

### Workflow Create Body

```yaml
workflow_type: upgrade-readiness
mode: advise
landing_zone: production-east
clusters: []  # empty = all in zone
trigger:
  type: manual | alert | schedule | console_link
  ref: "<optional external id>"
```

### Streaming

1. `GET /api/fleet/v1/workflows/{id}/stream` — SSE events: `planning`, `step_update`, `evidence`, `approval_required`, `completed`, `error`.

2. NL query stream mirrors Lightspeed chunk types where applicable, plus fleet-specific `correlation_update`.

### Errors

| Code | Meaning |
|------|---------|
| 403 | RBAC or policy gate |
| 409 | Workflow state conflict |
| 422 | Unsupported version/path |
| 503 | Member cluster unreachable (partial results returned) |

## Constraints

1. API version bump required for breaking plan schema changes.

2. Watch streams must not include redacted secret values.

## Planned Changes

| Key | Summary |
|-----|---------|
| FA-0700 | MCP server exposing fleet tools to external agents |
