# Project Structure

## Repository layout (proposed)

```
fleet-intelligence/
├── operator/                 # OLM bundle, FleetIntelligence CRD, controllers
├── api/                      # API types, OpenAPI, codegen
├── services/
│   ├── fleet-api/            # Aggregated REST + admission
│   ├── plan-engine/          # State machine, policy pre-check
│   ├── agent-orchestrator/   # Sessions, LLM, tool loop
│   ├── executor/             # Approved plan execution via ManifestWork
│   ├── inventory-sync/       # ACM → FleetCluster cache
│   └── audit-ledger/         # Append-only events, export jobs
├── mcp-gateway/              # Tool allowlist, credential injection
├── console-plugin/           # Dynamic plugin (React)
├── cli-plugin/               # oc fleet cobra commands
├── content/                  # RAG bundles, runbook skills (offline)
└── deploy/                   # CatalogSource, hub manifests, disconnected mirror
```

## Component responsibilities

| Component | Responsibility |
|-----------|----------------|
| `operator` | CR reconciliation, operand deploy, RBAC, ConsoleCLIDownload |
| `inventory-sync` | Watch ManagedCluster, health probes, cache |
| `plan-engine` | Plan CRUD, approval, simulation hooks |
| `agent-orchestrator` | AgentSession, calls Intelligent Assistant or embedded provider |
| `mcp-gateway` | Fan-out tools to cluster MCP servers with scoped creds |
| `executor` | Apply approved steps, rollback, halt logic |
| `audit-ledger` | Event ingest, retention, export signing |
| `fleet-api` | HTTP facade, auth, rate limits, parity layer for CLI |

## Startup order

1. Operator enables namespace and RBAC
2. `audit-ledger` + datastore ready
3. `inventory-sync` initial sync
4. `fleet-api` ready probe true
5. `agent-orchestrator` ready (LLM probe)
6. Console plugin enabled via ConsoleOperator config

## Extension points

- **Skills:** `content/skills/*.md` loaded by orchestrator
- **Landing zone templates:** `content/landing-zones/*.yaml`
- **Tool profiles:** ConfigMap `fleet-tool-profiles`
- **Webhook receivers:** `FleetWebhook` CR (post-MVP)

## Deployment topologies

| Topology | Hub location | Notes |
|----------|--------------|-------|
| Standard ACM | ACM hub cluster | Default |
| Dedicated management | Small OCP hub | Large fleets |
| Disconnected | Same + mirrored catalog | On-cluster LLM |

## Boundaries

- **Not in repo:** ACM core, OpenShift Console core, Lightspeed service (integrate via API)
- **In repo:** Fleet-specific plan/audit/inventory UX and orchestration
