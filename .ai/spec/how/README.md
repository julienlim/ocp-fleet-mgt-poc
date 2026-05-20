# Architecture Specifications (how/)

These specs describe HOW the OpenShift Fleet Agent platform is structured — module boundaries, data flow, design patterns, and integration decisions. They should be updated when the code changes.

## Spec Index

| Spec | Description |
|------|-------------|
| [project-structure.md](project-structure.md) | Repository layout, components, startup sequence |
| [fleet-control-plane.md](fleet-control-plane.md) | Hub services, fleet registry, membership sync |
| [agent-orchestration.md](agent-orchestration.md) | Supervisor, specialized agents, ReAct loop, routing |
| [mcp-gateway.md](mcp-gateway.md) | MCP aggregation, per-cluster routing, credential brokering |
| [cluster-connectivity.md](cluster-connectivity.md) | Spoke API access, tunnel/proxy, degraded connectivity |
| [ui-console-plugin.md](ui-console-plugin.md) | Console plugin, fleet context picker, streaming UX |

## When to Read These

- **Navigating the codebase**: Start with `project-structure.md`.
- **Modifying a subsystem**: Read the relevant `how/` spec before making changes.
- **Adding a cluster provider or MCP server**: See extension points in `mcp-gateway.md` and `cluster-connectivity.md`.
- **Debugging**: Follow data-flow sections from API → orchestrator → MCP → cluster API.

## Relationship to what/ Specs

The [`what/` specs](../what/README.md) define behavioral contracts (technology-neutral). These `how/` specs describe the implementation that fulfills those contracts. When the two diverge, the `what/` spec is the source of truth for correct behavior.
