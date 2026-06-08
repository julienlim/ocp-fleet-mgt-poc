# Architecture Specifications (how/)

These specs describe **how** Fleet Intelligence is structured—components, data flow, integration points, and extension patterns. Update when code changes.

## Spec Index

| Spec | Description |
|------|-------------|
| [project-structure.md](project-structure.md) | Operators, services, plugins, repos layout |
| [control-plane.md](control-plane.md) | Hub services, APIs, state stores |
| [agent-orchestrator.md](agent-orchestrator.md) | Agent runtime, MCP gateway, plan engine |
| [console-cli.md](console-cli.md) | Dynamic plugin, CLI plugin, parity layer |
| [data-stores.md](data-stores.md) | Inventory cache, plan store, audit ledger |
| [inference-routing.md](inference-routing.md) | Model routing, token budgets, cold-start pools |
| [memory-store.md](memory-store.md) | Flywheel storage, retrieval, retention |
| [agent-runtime.md](agent-runtime.md) | IA integration, MCP servers, skills pipeline |
| [execution-engine.md](execution-engine.md) | Plan executor, rollback, wave runner |
| [ui-architecture.md](ui-architecture.md) | Console plugin, live run dashboard, parity layer |

## When to Read

- **Navigate codebase:** Start with `project-structure.md`.
- **Extend integration:** See `control-plane.md` and `integrations` in what/.
- **Debug:** Follow data-flow sections in `agent-orchestrator.md`.

## Relationship to what/

[`what/` specs](../what/README.md) define behavioral contracts. **`how/` reflects current implementation**; on conflict, update `how/` to match shipped behavior or fix code to match `what/`.
