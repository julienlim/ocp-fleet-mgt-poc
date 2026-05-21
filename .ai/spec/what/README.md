# Behavioral Specifications (what/)

These specs define **WHAT** Red Hat OpenShift Fleet Intelligence must do — testable behavioral rules, configuration surface, constraints, and planned changes. They are technology-neutral where possible and survive implementation rewrites.

## Spec Index

| Spec | Description |
|------|-------------|
| [system-overview.md](system-overview.md) | Core capabilities, personas, deployment models, system boundaries |
| [fleet-fabric.md](fleet-fabric.md) | Inventory, health, topology, landing zones, multi-version support |
| [agent-modes.md](agent-modes.md) | OBSERVE, PLAN, EXECUTE modes; iteration limits; behavioral differences |
| [plans-and-approval.md](plans-and-approval.md) | Plan Card lifecycle, approval workflow, simulation, rollback |
| [fleet-operations.md](fleet-operations.md) | Install, upgrade, lifecycle, troubleshooting, autoscaling, mesh |
| [integrations.md](integrations.md) | RHACM, GitOps, Pipelines, ACS, Lightspeed, HCP, OLM |
| [api.md](api.md) | REST API contracts, events, webhooks |
| [policy-and-compliance.md](policy-and-compliance.md) | Policy-as-code, blast radius, regulatory profiles, audit |
| [security.md](security.md) | AuthN/Z, redaction, FIPS, disconnected, tenant isolation |
| [observability.md](observability.md) | Metrics, transcripts, audit logs, fleet SLOs |

## How to Use These Specs

- **Fixing a bug**: Read the relevant spec for correct behavior, then compare against implementation.
- **Adding a feature**: Update the spec before implementing.
- **Refactoring**: Specs are acceptance criteria; implementation may change freely if behavior holds.
- **Planned work**: Look for `[PLANNED: OFI-XXXX]` markers and Planned Changes sections.

## Relationship to how/ Specs

`what/` specs define the behavioral contract. [`how/` specs](../how/README.md) describe implementation architecture. When they diverge, `what/` is the source of truth for correct behavior.
