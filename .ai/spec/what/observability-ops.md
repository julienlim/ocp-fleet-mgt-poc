# Observability and Fleet Operations

## Behavioral Rules

### Troubleshooting

1. Fleet troubleshoot accepts: cluster set, time window, symptom text, optional attachment (alert YAML, log excerpt).

2. Agent gathers evidence in order: cluster health → recent alerts → GitOps sync → pipeline failures → ACS critical (if enabled).

3. Output plan type `Troubleshoot` cannot include write steps unless user promotes to `Remediate` plan.

### Upgrades

4. Upgrade plan includes: target version, waves, canaries per wave, skew check, operator precondition matrix.

5. **Halt conditions:** SLO burn rate, failed operator post-upgrade, user abort.

6. **Zero-downtime:** workload PDB violations block node drain steps until acknowledged in plan.

### Drift and self-healing

7. Scheduled drift scan default daily; on-demand via API.

8. Self-heal via PR preferred; direct sync requires partition flag.

### SLO management

9. SLO templates versioned; promotion plan applies recording rules via GitOps ManifestWorks.

10. Agent may propose alert rule tuning with simulation snapshot (post-MVP full).

### Capacity and cost

11. Recommendation jobs weekly; output plan type `Recommendation`—no auto-apply in MVP.

12. Reports include: node utilization, over-provisioned pools, Serverless concurrency headroom, token cost trend.

### Best practices

13. **Best practice bundles** (CIS-aligned, product docs) referenced in advisory plans as citations—not auto-enforced unless linked ACM policy.

## Metrics (hub)

- `fleet_plans_total{state}`
- `fleet_agent_tool_calls_total{tool,result}`
- `fleet_audit_events_total`
- `fleet_tokens_total{partition,model}`

## Acceptance

- SLO halt triggers within 5 min of burn threshold crossing
- Drift report matches GitOps CLI status for sample app
