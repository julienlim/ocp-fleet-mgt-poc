# API

## Behavioral Rules

### Versioning and surface

1. REST API group: `fleet.openshift.io`, version `v1alpha1` (MVP).

2. Core resources: `FleetCluster`, `FleetPartition`, `Plan`, `Approval`, `AgentSession`, `AuditExport`, `TokenUsageReport`.

3. **Parity rule:** Every mutation available in API must exist in CLI and UI; resource names and enums identical.

4. **Watch:** `Plan` and `AgentSession` support watch streams for UI progress.

5. **Idempotency:** `Approve` and `Deny` accept `idempotencyKey` header; duplicate returns same result.

### Key endpoints (illustrative)

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/clusters` | List inventory |
| GET | `/clusters/{name}` | Detail |
| POST | `/plans` | Create plan |
| GET | `/plans/{id}` | Get plan |
| POST | `/plans/{id}/submit` | → PendingApproval |
| POST | `/plans/{id}/approve` | Approve |
| POST | `/plans/{id}/deny` | Deny |
| POST | `/plans/{id}/execute` | Start (internal or approver) |
| POST | `/sessions` | Start agent session |
| POST | `/sessions/{id}/messages` | User message |
| GET | `/audit/exports` | List exports |
| POST | `/audit/exports` | Create export job |
| GET | `/usage/tokens` | Query metering |

### CLI mapping

- `oc fleet list` → GET `/clusters`
- `oc fleet plan create` → POST `/plans`
- `oc fleet plan approve <id>` → POST approve
- `oc fleet audit export` → POST `/audit/exports`

### Errors

6. Standard Kubernetes status errors; agent errors include `reason` (`PolicyViolation`, `TokenBudgetExceeded`, `ToolDenied`).

7. **RBAC:** Kubernetes RBAC on Fleet API group; maps to Console OAuth user and service accounts.

### Events

8. Kubernetes Events emitted for plan state transitions on hub.

9. Optional webhook delivery `PlanApproved`, `PlanFailed` to customer SIEM.

## Constraints

- No gRPC in MVP
- Rate limit: 100 req/min per user default (configurable)
