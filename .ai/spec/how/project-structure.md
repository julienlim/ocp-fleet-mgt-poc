# Project Structure

## Repositories (logical)

| Component | Responsibility |
|-----------|----------------|
| `fleet-intelligence-operator` | CRDs, controllers, hub deployment |
| `fleet-intelligence-api` | REST API, proposal/execution services |
| `fleet-intelligence-ui` | Standalone React app |
| `fleet-console-plugin` | OpenShift Console dynamic plugin |
| `fleet-mcp-servers` | ACM, metrics, GitOps, security MCP tools |
| `fleet-skills` | Fleet skill definitions for Intelligent Assistant |

## Hub Placement

```
Management Hub Cluster (OpenShift)
├── ACM (multicluster-engine)
├── OpenShift Intelligent Assistant (operator + service)
├── Fleet Intelligence Operator
│   ├── fleet-api Deployment
│   ├── fleet-executor Deployment
│   ├── fleet-inventory Worker
│   └── fleet-audit Ledger (PVC or external store)
├── fleet-ui (Route / Console plugin)
└── fleet-mcp-servers (optional sidecars)
```

## Startup Sequence

1. Operator reconciles `FleetAgentConfig` → deploys API/UI if enabled.
2. API loads inventory cache from ACM informers.
3. API verifies IA `/ready` and ledger store connectivity.
4. MCP servers register with IA `mcp_servers` config via Operator.

## Extension Points

- New MCP tool: add server under `fleet-mcp-servers`, register in `FleetAgentConfig`.
- New skill: YAML in `fleet-skills`, referenced by IA skills dir ConfigMap.
- New gate: implement `HealthGate` interface in executor (see execution-engine.md).
