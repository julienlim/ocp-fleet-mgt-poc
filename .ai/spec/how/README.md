# Architecture Specifications (how/)

These specs describe **how** Fleet Intelligence is structured—components, data flow, integration points, and extension patterns. Update when code changes.

## Spec Index

| Spec | Description |
|------|-------------|
| [project-structure.md](project-structure.md) | Repos, operators, UI, hub placement |
| [control-plane.md](control-plane.md) | Hub services, controllers, CRDs |
| [agent-runtime.md](agent-runtime.md) | Intelligent Assistant integration, MCP, skills |
| [execution-engine.md](execution-engine.md) | Wave orchestration, gates, rollback |
| [data-plane.md](data-plane.md) | Audit ledger, proposals store, inventory cache |
| [ui-architecture.md](ui-architecture.md) | Standalone app, Console plugin, ACM deep links |

## When to Read

- **Navigate codebase:** Start with `project-structure.md`.
- **Extend MCP tool:** See `agent-runtime.md`.
- **Debug failed wave:** See `execution-engine.md`.

## Relationship to what/

[`what/` specs](../what/README.md) define behavioral contracts. `how/` reflects the implementation that fulfills them.
