# Project Structure

Target repository layout for the OpenShift Fleet Agent platform (reference architecture; adjust when implementation repo is chosen).

## Components

```
openshift-fleet-agent/
├── .ai/spec/                    # This specification tree
├── api/                         # OpenAPI + generated types
├── cmd/
│   ├── fleet-agent/             # Main API + query server
│   ├── mcp-gateway/             # MCP aggregation sidecar (may be embedded)
│   └── membership-sync/         # Cron/controller for fleet registry
├── internal/
│   ├── fleetregistry/           # Fleet + cluster CRD/client
│   ├── connectivity/            # Spoke credential broker
│   ├── orchestrator/            # Supervisor + agent registry
│   ├── agents/                  # Specialized agent implementations
│   ├── query/                   # Pipeline stages, fan-out, aggregation
│   ├── mcp/                     # MCP client, filtering, approval
│   ├── governance/              # Policy + GitOps pre-flight
│   ├── integrations/            # ACM, ACS, OLS, GitOps adapters
│   ├── llm/                     # Provider abstraction
│   ├── conversation/            # History store
│   ├── audit/                   # Immutable change records
│   └── observability/           # Metrics, logging
├── deploy/
│   ├── helm/                    # Hub install chart
│   ├── olm/                     # Operator bundle (optional)
│   └── console-plugin/          # Console integration assets
├── config/
│   └── fleet-agent.yaml         # Example configuration
└── docs/
```

## Layer Responsibilities

| Layer | Responsibility |
|-------|----------------|
| `cmd/fleet-agent` | HTTP API, DI wiring, graceful shutdown |
| `internal/orchestrator` | Mode enforcement, agent routing, iteration control |
| `internal/query` | Scope resolution, async jobs, aggregation strategies |
| `internal/mcp` | Tool gather, execute, approve, truncate |
| `internal/connectivity` | Per-cluster REST config, token exchange, timeouts |
| `internal/fleetregistry` | Membership sync, capability profiles, cluster sets |
| `internal/governance` | Policy engine adapters, GitOps detector |
| `internal/integrations` | Optional operator clients |
| `deploy/` | Hub-first install; spokes agentless by default |

## Startup Sequence

1. Load configuration (`FLEET_AGENT_CONFIG` path).
2. Initialize observability (metrics, logging).
3. Connect conversation store (PostgreSQL or memory for dev).
4. Initialize fleet registry; run blocking membership sync if `sync_on_startup=true`.
5. Initialize LLM provider registry; verify readiness probe target.
6. Initialize MCP gateway connections (lazy per server acceptable).
7. Register specialized agents from config.
8. Start HTTP server; mark ready when registry + LLM + store pass `/readyz`.

## Extension Points

| Extend | Mechanism |
|--------|-----------|
| New specialized agent | Register in `agent_config.supervisor.agents[]` + implement `Agent` interface |
| New MCP server | `mcp_gateway.servers[]` |
| New membership source | `fleetregistry.Source` plugin |
| New policy engine | `governance.Engine` adapter |
| New aggregation strategy | `query.Aggregator` registry |

## Deployment Topology

**Default (hub-only spokes):**

```
┌─────────────────────────────────────────────┐
│  Hub cluster (ACM / management)             │
│  ┌─────────────┐  ┌──────────────┐          │
│  │ Console     │  │ fleet-agent  │          │
│  │ plugin      │──│ + mcp-gateway│          │
│  └─────────────┘  └──────┬───────┘          │
│                          │ delegated API    │
└──────────────────────────┼──────────────────┘
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
      Spoke A          Spoke B         Spoke C
   (optional OLS)   (optional OLS)  (managed ROSA)
```

**Optional spoke-local OLS** — Console on hub delegates single-cluster deep dives to spoke OLS via connectivity layer.

## Related what/ Specs

- Boundaries: `what/system-overview.md`
- Fleet data: `what/fleet-model.md`
- API surface: `what/api.md`
