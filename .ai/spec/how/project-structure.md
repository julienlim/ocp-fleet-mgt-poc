# Project Structure

Proposed implementation layout for Fleet Intelligence (subject to change; update this spec when directories move).

```
fleet-intelligence/
├── operator/                 # OLM operator, FleetIntent CRD
│   ├── api/v1alpha1/       # FleetIntent, Plan, LandingZoneBaseline CRDs
│   └── controllers/
├── hub-service/              # Core API + agent orchestration (Go)
│   ├── cmd/server/
│   ├── pkg/
│   │   ├── fabric/           # Inventory cache, drift scorer
│   │   ├── agent/            # Mode routing, iteration loop
│   │   ├── plans/            # Plan CRUD, approval FSM
│   │   ├── policy/           # Simulation, blast radius
│   │   ├── adapters/         # rhacm, gitops, pipelines, manual
│   │   ├── incidents/        # Correlation engine
│   │   ├── audit/            # Append-only event store
│   │   └── api/v1/           # HTTP handlers
│   └── deploy/
├── mcp-fleet-tools/          # MCP server: multi-cluster tools
├── console-plugin/           # OpenShift Console integration
├── acm-extension/            # RHACM perspective + nav
├── rag-bundles/              # Versioned doc indexes (build pipeline)
└── docs/                     # PRFAQ, requirements, UI workflows
```

## Startup Sequence

1. Operator reconciles `FleetIntent` → deploys hub-service Deployment, Console plugin, RBAC.
2. Hub-service loads config from `FleetIntent` spec + Secrets.
3. Fabric controller starts informers on ManagedCluster (hub) and warms cache.
4. If `agentic.enabled`, connect LLM provider and MCP servers; else skip agent goroutines.
5. Register HTTP routes and metrics; pass `/ready` when fabric sync completes.

## Layer Integration

```
UI (Console/ACM) → hub-service API → plans/policy → adapters → RHACM/GitOps/Pipelines
                      ↓
                   agent → MCP tools / Lightspeed shared LLM
                      ↓
                   fabric cache ← RHACM watch
```

## Extension Points

- **New adapter**: implement `ExecutionAdapter` interface in `pkg/adapters/`.
- **New skill**: add skill YAML under `hub-service/skills/` and register in agent skill selector.
- **New MCP tool**: add to `mcp-fleet-tools` with RBAC annotation for approval policy.
