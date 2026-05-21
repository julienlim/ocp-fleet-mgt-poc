# Behavioral Specifications (what/)

These specs define **what** Red Hat OpenShift Fleet Intelligence must do—testable behavioral rules, configuration surface, constraints, and planned changes. They are technology-neutral where possible.

## Spec Index

| Spec | Description |
|------|-------------|
| [system-overview.md](system-overview.md) | Capabilities, personas, deployment models, boundaries |
| [fleet-scope.md](fleet-scope.md) | Cluster registry, landing zones, version/topology scope |
| [agent-control-plane.md](agent-control-plane.md) | Policies, proposals, approval, execution gates |
| [lifecycle-operations.md](lifecycle-operations.md) | Install, upgrade, scale, HCP, zero-downtime waves |
| [day2-operations.md](day2-operations.md) | Troubleshooting, GitOps, pipelines, mesh, OLM |
| [security-governance.md](security-governance.md) | ACS, ACM policy, drift, compliance |
| [optimization.md](optimization.md) | Rightsizing, cost, autoscaling, best practices |
| [ai-operations.md](ai-operations.md) | Audit, tokens, transparency, redaction, retention |
| [api.md](api.md) | Fleet REST API contracts |
| [integration.md](integration.md) | Console, ACM, Intelligent Assistant boundaries |

## How to Use

- **Bug fix:** Read relevant spec; compare to implementation.
- **New feature:** Update spec before code.
- **Refactor:** Specs are acceptance criteria.

## Relationship to how/

[`how/` specs](../how/README.md) describe implementation architecture. When they diverge, **`what/` is the source of truth** for correct behavior.
