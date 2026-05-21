# Observability

## Metrics (Prometheus)

| Metric | Type | Labels |
|--------|------|--------|
| `ofi_fleet_clusters_total` | gauge | health, version |
| `ofi_plans_total` | counter | status |
| `ofi_plan_approval_duration_seconds` | histogram | |
| `ofi_plan_execution_duration_seconds` | histogram | adapter |
| `ofi_agent_requests_total` | counter | mode |
| `ofi_agent_tool_calls_total` | counter | tool, status |
| `ofi_policy_evaluations_total` | counter | result |
| `ofi_incidents_active` | gauge | severity |

## Logging

Structured JSON logs with `planId`, `clusterId`, `tenantId`, `userId` (hashed if configured).

## Transcripts

Opt-in conversation transcripts for quality; disabled by default in regulated profiles.

## Health

`/ready` checks: fabric sync fresh, policy engine up, LLM reachable (if agents enabled), audit store writable.
