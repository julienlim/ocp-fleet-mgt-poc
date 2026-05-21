# Plans and Approval

Defines the **Plan** resource lifecycle — the atomic unit of agentic fleet operations.

## Behavioral Rules

### Plan Structure

1. A Plan has: `id`, `title`, `summary`, `status`, `mode`, `blastRadius`, `evidence[]`, `steps[]`, `policyEvaluation`, `rollback`, `createdBy`, `approvals[]`, `auditRef`.

2. Each **step** has: `id`, `action` (enum), `targets[]` (cluster/namespace/resource), `adapter` (rhacm, gitops, pipelines, manual), `parameters`, `simulationResult`, `status`, `dependsOn[]`.

3. `blastRadius` MUST enumerate: cluster count, namespace count, estimated workload impact, and whether control plane is touched.

### Plan Lifecycle States

```
draft → pending_approval → approved → executing → completed
                              ↓           ↓
                          rejected    paused / failed → rollback_available
```

4. **draft**: internal agent composition; not visible until policy pre-check passes.

5. **pending_approval**: visible to approvers; editable by plan author if role permits.

6. **approved**: ready for execution; locks step definitions (edits require re-approval).

7. **executing**: sequential or parallel step execution per `dependsOn`.

8. **completed**: all steps succeeded or acceptable partial success declared in plan.

9. **failed**: step failure; execution paused; rollback Plan suggested.

10. **rejected**: approver denied with reason; retained for audit.

### Approval Rules

11. Approval requires identity with `fleet-intelligence/plans/approve` on all target clusters (aggregated check).

12. **Segregation of duties**: plan author cannot approve own plan unless `policy.allowSelfApproval: true` (default false for regulated profiles).

13. Multi-approver workflows: optional `requiredApprovals: N` for high blast-radius plans.

14. Approval records: `approver`, `timestamp`, `comment`, `approvalType` (manual, auto, emergency-break-glass).

15. **Emergency break-glass** requires separate role, mandatory comment, and enhanced audit.

### Simulation

16. Before `pending_approval`, each step MUST run simulation when adapter supports it.

17. Simulation failure sets `policyEvaluation.status: fail` and blocks submission unless override role applies.

18. Simulation results are immutable evidence attached to the plan.

### Execution

19. Only **approved** plans enter EXECUTE adapter pipeline.

20. Step timeout default: 30 minutes (configurable per action class).

21. Idempotent steps: safe to retry once on transient failure; second failure pauses plan.

### Rollback

22. Every plan with mutation steps MUST include `rollback` section: inverse steps or explicit manual recovery runbook ID.

23. Rollback plans auto-generate on failure when inverse operations are known (e.g., GitOps revision revert).

### Expiration

24. `pending_approval` plans expire after `plans.approvalTimeout` (default 168h).

25. `approved` but unexecuted plans expire after `plans.executionTimeout` (default 24h).

## API Events (behavioral)

| Event | When |
|-------|------|
| `plan.created` | Plan reaches pending_approval |
| `plan.approved` | Approver signs |
| `plan.rejected` | Approver denies |
| `plan.step.started` | Step execution begins |
| `plan.step.completed` | Step succeeds |
| `plan.failed` | Step or policy failure |
| `plan.completed` | All steps done |

Webhooks MAY subscribe to these events for ITSM integration.

## Constraints

1. **No silent plans** — users always see Plan Cards for agent mutations.
2. **Immutable audit** after completion — plan record cannot be deleted, only archived.
3. **Partial execute** forbidden unless plan declares explicit partial success criteria.

## Planned Changes

| Key | Summary |
|-----|---------|
| OFI-310 | Plan diff / amend without full re-create |
| OFI-320 | Change-advisory ticket ID required for regulated profiles |
