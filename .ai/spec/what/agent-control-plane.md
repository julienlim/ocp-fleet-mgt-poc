# Agent Control Plane

## Behavioral Rules

### Enablement

1. `FleetAgentConfig.spec.enabled` values: `false` | `proposeOnly` | `approveToExecute`.

2. Transparency notice acceptance MUST be recorded before transitioning from `false` to any enabled state.

3. Per-team overrides via `FleetAgentPolicy` MUST NOT exceed tenant `enabled` ceiling (e.g., team cannot enable execute if tenant is `proposeOnly`).

### Modes and Skills

4. Intelligent Assistant modes ASK and TROUBLESHOOTING apply; fleet sessions default to TROUBLESHOOTING for operational intents.

5. Fleet skills (upgrade, drift, cost, security, mesh, gitops, pipelines) are selected via hybrid retrieval with fleet context injected.

6. Tool calls require approval per Intelligent Assistant `tools_approval` AND fleet `mutatingToolsAllowed` list intersection.

### Proposals

7. Creating a proposal MUST persist evidence snapshot IDs (metrics queries, violation IDs, object UIDs).

8. Approval MUST record: approver identity, timestamp, optional change ticket, optional second approver for four-eyes.

9. Rejection MUST archive proposal with reason code.

10. Expired proposals (default 7 days, configurable) cannot execute.

### Execution

11. Execution binds 1:1 to approved proposal version; partial execution MUST mark proposal `PartiallyApplied` with remaining steps.

12. Dry-run MUST be available for all mutating proposals; dry-run results attached to proposal status.

13. Auto-execution via policy ONLY when `FleetAgentConfig.spec.autoApproveRules` matches AND tenant allows execute.

## API Objects (logical)

| Resource | Purpose |
|----------|---------|
| `FleetAgentConfig` | Tenant/hub enablement |
| `FleetAgentPolicy` | Team RBAC-scoped policy |
| `FleetProposal` | Immutable plan |
| `FleetExecution` | Wave runner state |
| `FleetAuditEntry` | Ledger row |

## Constraints

- Maximum tool-calling iterations per proposal session: min(IA limit, fleet limit default 8).
- Mutating MCP tools MUST be denied in `proposeOnly` regardless of IA settings.
