# Architecture Specifications (how/)

These specs describe **HOW** Fleet Intelligence is structured — module boundaries, data flow, design patterns, and implementation decisions. Update when code changes.

## Spec Index

| Spec | Description |
|------|-------------|
| [project-structure.md](project-structure.md) | Directory layout, components, startup sequence |
| [fleet-hub.md](fleet-hub.md) | Hub deployment on RHACM, CRDs, operators |
| [agent-orchestration.md](agent-orchestration.md) | Plan engine, skills, MCP tools, Lightspeed integration |
| [execution-adapters.md](execution-adapters.md) | RHACM, GitOps, Pipelines execution paths |
| [data-plane.md](data-plane.md) | Inventory cache, event ingestion, audit store |
| [ui-integration.md](ui-integration.md) | Console plugin, RHACM perspective, Plan Card API |

## When to Read These

- **Navigating the codebase**: Start with `project-structure.md`.
- **Modifying a subsystem**: Read the relevant `how/` spec first.
- **Debugging**: Follow data-flow sections for request tracing.

## Relationship to what/ Specs

[`what/` specs](../what/README.md) define behavioral contracts. `how/` specs describe the implementation. On divergence, update `how/` to match `what/` unless the behavior itself is changing.
