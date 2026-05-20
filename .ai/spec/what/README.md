# Behavioral Specifications (what/)

WHAT Fleet Agent must do — testable rules, constraints, and planned changes. Technology-neutral where possible.

## Spec Index

| Spec | Description |
|------|-------------|
| [system-overview.md](system-overview.md) | Scope, personas, deployment, boundaries with Console/ACM/Lightspeed |
| [fleet-inventory.md](fleet-inventory.md) | Cluster registration, landing zones, version/topology/operator inventory |
| [agent-modes.md](agent-modes.md) | Advise, Propose, Execute; opt-in; iteration and approval |
| [workflow-engine.md](workflow-engine.md) | Plans, proposals, skills, correlation, wave orchestration |
| [operational-domains.md](operational-domains.md) | Install, upgrade, troubleshoot, GitOps, pipelines, security, scale, HCP |
| [security-governance.md](security-governance.md) | RBAC, policy gates, redaction, audit, FIPS/disconnected |
| [api.md](api.md) | REST API: fleet, workflows, plans, approvals, inventory |

## Usage

- **Bug fix:** Spec defines correct behavior; compare to implementation.
- **Feature:** Update spec first; implement to spec.
- **Refactor:** Specs are acceptance criteria.

## Relationship to how/

`what/` = behavioral contract. `how/` = current architecture. Read both for end-to-end changes.
