# Control Plane

## Components

| Service | Role |
|---------|------|
| **fleet-api** | REST, proposal CRUD, session proxy to IA |
| **fleet-executor** | Wave runner, gate evaluator, rollback trigger |
| **fleet-inventory** | ACM informers, ACS sync, capability matrix |
| **fleet-audit** | Append-only ledger writer |

## CRDs

- `FleetAgentConfig` (cluster-scoped on hub)
- `FleetAgentPolicy` (namespaced per team)
- `FleetProposal` (namespaced)
- `FleetExecution` (namespaced)
- `LandingZone` (cluster-scoped)

## Controllers

1. **AgentConfigReconciler** — deploys workloads, IA MCP registration, transparency template ConfigMap.
2. **ProposalReconciler** — validates state transitions, locks approved versions.
3. **ExecutionReconciler** — drives waves, emits halt events.
4. **DriftReconciler** — periodic baseline compare, creates inbox items (not auto-proposals).

## Data Flow (approve → execute)

```
User → fleet-api POST /proposals/{id}/approve
     → ProposalReconciler sets Approved
     → fleet-api POST /executions
     → ExecutionReconciler reads FleetProposal
     → For each wave: pre-checks → ManifestWork/ACM apply → gates → next wave
     → fleet-audit records each step
```

## Multi-Tenancy

- Hub shared: isolate by `tenantId` label on namespaces + RBAC `RoleBinding`.
- Ledger partitioned by tenant prefix in object keys.

## Failure Modes

- IA down: API ready=false; propose returns 503 with runbook link.
- ACM API throttle: executor exponential backoff per cluster.
