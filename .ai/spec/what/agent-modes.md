# Agent Modes

Fleet Agent supports three agent modes controlling depth of autonomy. This spec is the single source of truth for mode behavior.

## Behavioral Rules

### Mode Selection

1. Modes: **advise**, **propose**, **execute**. Enum values are lowercase in API.

2. Fleet-level `default_mode` sets the maximum mode any user may request. Per-user RBAC may further restrict (e.g., advise-only for support tier).

3. Per-workflow `mode` may be set at creation; it cannot exceed fleet max or user cap.

4. Mode is stored on the workflow instance for audit; mid-flight mode escalation requires new approval.

### Advise Mode

5. **Read-only** tools and APIs. Output is a **Plan** artifact: summary, steps, evidence references, risks, suggested rollback narrative.

6. No mutations, no Kubernetes write verbs, no GitOps sync triggers.

7. Default mode for new fleet enablement.

### Propose Mode

8. Includes everything in Advise plus **Proposal** payload: intended patches, GitOps diffs, ACM policy exceptions, or operator upgrade sequences as structured data.

9. Proposals include **blast_radius**: cluster list, namespace list, estimated affected workloads (when computable).

10. Proposals MUST pass **dry-run** or **server-side apply preview** where APIs support it before presentation.

11. Export to ticket, PDF, or Git PR template is supported; execution is not.

### Execute Mode

12. Executes only **approved** proposal steps through integration adapters (ACM, GitOps, approved operators).

13. Each step requires: approver identity, timestamp, policy gate result, and idempotency key.

14. Partial failure stops the wave unless `continue_on_error` was explicitly approved for that step.

15. Rollback instructions are generated before execution begins; automated rollback runs only if pre-declared in proposal and approved.

### Human-in-the-Loop

16. Approval timeout defaults to configurable duration; expired proposals revert to draft.

17. Multi-approver rules supported for production landing zones (`approvals.required_count`).

### Lightspeed Interaction

18. Natural-language requests map to a workflow type and mode. Lightspeed may gather per-cluster evidence; Fleet Agent merges into fleet Plan.

19. Tool iteration limits: advise ≤ 10 rounds, propose ≤ 15, execute ≤ 20 per workflow (configurable caps).

## Configuration Surface

| Field | Default | Purpose |
|-------|---------|---------|
| `fleet.agentic_enabled` | false | Master switch |
| `fleet.default_mode` | advise | Fleet-wide max mode |
| `workflow.mode` | advise | Per-workflow mode |
| `workflow.approval.timeout_seconds` | 3600 | Approval expiry |
| `workflow.max_tool_rounds` | mode-specific | Cap agent loops |

## Constraints

1. **Execute cannot be fleet default** in Technology Preview.

2. **Mode downgrade** mid-workflow cancels pending execute steps.

3. **No privilege elevation** — tools use the requesting user's token; service account delegation requires explicit admin configuration.

## Planned Changes

| Key | Summary |
|-----|---------|
| FA-0120 | Scheduled advise reports (daily fleet digest) |
| FA-0130 | Break-glass execute with dual control |
