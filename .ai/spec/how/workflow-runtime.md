# Workflow Runtime

## Pipeline Stages

```
Trigger → Classifier → Planner (LLM + skills) → Policy pre-check
       → Present (UI) → Approval → Executor → Verifier → Audit
```

## Planner

1. **Classifier** maps trigger to `workflow_type` and `mode` (rules + small model optional).

2. **Planner** loads skill prompt, fleet inventory slice, Lightspeed evidence (parallel per cluster, capped concurrency).

3. Output validated against Plan JSON schema; invalid plans retry once then fail.

## Executor

4. **Step runner** dispatches to integration adapter with idempotency key.

5. **Wave coordinator** maintains barrier between wave groups.

6. **Verifier** post-step health check (ClusterVersion, Application health, critical alerts clear).

## Queues

| Queue | Worker |
|-------|--------|
| `planning` | CPU-bound, 5m timeout |
| `execute` | IO-bound, 30m timeout per wave |
| `sync` | Inventory refresh |

## State Store

| Table | Contents |
|-------|----------|
| `workflows` | State machine, metadata |
| `plans` | Versioned JSON |
| `proposals` | Mutations + dry-run results |
| `approvals` | Signatures, policy snapshot |
| `transcripts` | Redacted conversation log |

## Observability

- Metrics: `fleet_workflows_total`, `fleet_plan_duration_seconds`, `fleet_policy_denies_total`, `fleet_execute_failures_total`
- Trace: W3C context propagated hub → spoke API calls
