# Behavioral Specifications (what/)

These specs define **what** Red Hat OpenShift Fleet Intelligence must do—testable behavioral rules, API contracts, constraints, and planned changes. They are technology-neutral where possible and survive implementation rewrites.

## Spec Index

| Spec | Description |
|------|-------------|
| [system-overview.md](system-overview.md) | Capabilities, personas, boundaries, deployment models |
| [fleet-inventory.md](fleet-inventory.md) | Cluster registration, partitions, health rollups |
| [agent-plans.md](agent-plans.md) | Plan lifecycle, approval, execution, simulation |
| [api.md](api.md) | REST API resources, parity with CLI, events |
| [audit-governance.md](audit-governance.md) | AI logging, transparency, token metering, retention |
| [integrations.md](integrations.md) | ACM, GitOps, Pipelines, ACS, operators, workloads |
| [security.md](security.md) | RBAC, SoD, policy gates, redaction, disconnected |
| [observability-ops.md](observability-ops.md) | SLO, drift, upgrade, capacity, troubleshoot behaviors |

## How to Use

- **Bug fix:** Read relevant spec; compare to implementation.
- **Feature:** Update spec before code; mark `[PLANNED: FI-XXXX]`.
- **Refactor:** Specs are acceptance criteria.

## Relationship to how/

[`how/` specs](../how/README.md) describe implementation architecture. When they diverge, **`what/` is the source of truth** for correct behavior.
