# Behavioral Specifications (what/)

These specs define WHAT the OpenShift Fleet Agent platform must do — testable behavioral rules, configuration surface, constraints, and planned changes. They are technology-neutral where possible and survive a complete rewrite in a different framework.

## Spec Index

| Spec | Description |
|------|-------------|
| [system-overview.md](system-overview.md) | Vision, personas, capabilities, system boundaries, deployment models |
| [fleet-model.md](fleet-model.md) | Fleet, membership, cluster identity, topology labels, hub vs spoke |
| [compatibility.md](compatibility.md) | Multi-cloud, multi-version, self-managed vs managed, topology matrix |
| [multi-cluster-query.md](multi-cluster-query.md) | Cross-cluster query routing, aggregation, fan-out, result synthesis |
| [agent-modes.md](agent-modes.md) | ASK, TROUBLESHOOT, REMEDIATE, PROVISION; iteration and blast-radius limits |
| [tools.md](tools.md) | Fleet MCP tools, per-cluster MCP, tool filtering, approval, blast radius |
| [governance.md](governance.md) | Policies, GitOps, placement, drift, Kyverno/ACM integration |
| [security.md](security.md) | RBAC, RHACS context, secrets, audit, FIPS, data residency |
| [integrations.md](integrations.md) | RHACM, RHACS, OLS/Lightspeed, GitOps, observability, cloud APIs |
| [api.md](api.md) | REST/streaming API contracts for fleet agent and console |
| [observability.md](observability.md) | Metrics, transcripts, fleet-wide timelines, feedback |

## How to Use These Specs

- **Fixing a bug**: Read the relevant spec to understand correct behavior, then compare against the code.
- **Adding a feature**: Check if the spec covers the requirement. Update the spec before implementing.
- **Refactoring**: Use the specs as acceptance criteria. The implementation can change freely as long as it meets the behavioral rules.
- **Understanding planned work**: Look for `[PLANNED: FLEET-XXXX]` markers and "Planned Changes" sections.

## Relationship to how/ Specs

These `what/` specs define the behavioral contract. The [`how/` specs](../how/README.md) describe the target implementation architecture. Read `what/` to understand requirements, read `how/` to understand codebase structure.
