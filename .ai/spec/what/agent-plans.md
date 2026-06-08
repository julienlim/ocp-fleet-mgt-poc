# Agent Plans

## Behavioral Rules

### Plan lifecycle

1. A **Plan** is created by: user request, scheduled job, webhook (alert/ACS/GitOps), or agent session promotion.

2. States and transitions:
   - `Draft` → submit → `PendingApproval`
   - `PendingApproval` → approve → `Approved` → start → `Running`
   - `PendingApproval` → deny → `Cancelled`
   - `PendingApproval` → timeout → `Expired` (default 7 days, configurable)
   - `Running` → success → `Succeeded`; failure → `Failed` (halt)
   - Any non-terminal → cancel → `Cancelled`

3. **Separation of duties:** if enabled, `spec.approval.requireDifferentSubject` prevents plan creator from approving.

4. **Emergency break-glass** role may approve with `breakGlass=true` audit flag and enhanced notification.

### Agent sessions

5. An **AgentSession** binds to at most one active Plan. Session messages refine Plan steps; they do not execute mutations directly.

6. **Tool modes:**
   - `read`: get/list/describe/logs/metrics
   - `propose`: render patches, PR payloads, simulate
   - `execute`: only post-approval executor service

7. Default tool mode for `agentMode=propose` is `read` + `propose`; `execute` tools reject without `Approved` plan.

8. **Iteration limits:** troubleshoot max 8 tool rounds; remediate max 12 (configurable per partition).

9. **Token budget:** session stops with `TokenBudgetExceeded` and plan moves to `Draft` with partial evidence preserved.

### Plan content

10. Each step has: `id`, `action`, `targetClusters[]`, `manifests` or `procedureRef`, `rollback` (optional), `status`.

11. **Blast radius** computed from affected cluster count, namespace scope, and action class; `high` requires simulation.

12. Every plan MUST include **`riskScore` (0–100)** with factors and **`estimatedTokenCost`** before `PendingApproval`.

13. Healing plans MUST declare **`recoveryStrategy`** per step: `contain`, `restore`, `remediate`, or `optimize`.

14. Plans must cite **Evidence** IDs for troubleshoot hypotheses (minimum 1 for approval of remediate plans).

### Execution

15. Executor runs on hub with **delegated credentials** to managed clusters per ACM cluster-admin or scoped RBAC.

16. **Zero-downtime** steps declare `maxUnavailable` strategy; executor validates before apply.

17. Failed step with `haltOnError=true` (default) sets plan `Failed` and records partial audit trail.

18. **Rollback** steps run automatically on failure when `autoRollback=true` in plan spec and policy allows.

### Interrupt controls

19. **Pause** freezes tool dispatch; state `Paused`; resumable with same session ID.

20. **Kill** terminates session; plan → `Cancelled`; audit records `killedBy` and reason; available via UI, CLI, API.

21. **Destructive steps** (delete, decommission, data volume removal) MUST always require human approval; constitution `never` rules cannot be overridden by auto-approve.

## Acceptance Scenarios

- Agent proposes node drain fix → remains `Draft` until submit and approve.
- Approver denies → state `Cancelled`, executor never called.
- High blast plan without simulation → Approve button disabled.
