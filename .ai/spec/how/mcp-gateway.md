# MCP Gateway

Aggregates fleet and cluster MCP servers; brokers credentials; enforces mode and policy — Rancher AI MCP-inspired modular toolsets.

## Architecture

```
Agent ──► mcp.Gateway
              ├── FleetMCPServer (in-process or sidecar)
              ├── ClusterProxy ──► spoke MCP URLs (optional)
              └── External MCP (oc-mcp, insights, acs-readonly)
```

## Server Registration

Each `mcp_gateway.servers[]` entry:

| Field | Implementation |
|-------|----------------|
| `scope: fleet` | Registers tools with prefix `fleet_` |
| `scope: cluster` | Wraps tools to require `cluster_id` param |
| `scope: both` | Exposes two views |

## Cluster Proxy

For each tool call with `cluster_id`:

1. Resolve member from registry
2. `connectivity.Broker.TokenForUser(user, cluster_id)`
3. Build MCP client to spoke URL (or in-process k8s tool executor)
4. Apply timeout `per_cluster_timeout_seconds`
5. Return result + metadata

## Tool Gathering Pipeline

1. List tools from all eligible servers (fault-isolated)
2. Annotate with `min_ocp_version`, `blast_radius_class`, `modes[]`
3. Filter by mode + capabilities + hybrid RAG
4. Deduplicate names
5. Normalize JSON schemas (OLS rule: empty `properties` for object types)

## Execution

- Parallel goroutines per tool call in round
- Shared context deadline per round (300s default, OLS parity)
- Retry: 2x exponential backoff; rate-limit base 1s
- Truncation: 3-tier token budget (`what/tools.md`)

## Approval State Machine

```
Pending ──decision──► Approved ──► Execute
   │                      │
   ├──reject──► Rejected (non-retryable)
   └──timeout──► TimedOut
```

In-memory map `approval_id → chan`; SSE emits `approval_required`.

## In-Process Fleet Toolsets

Implement core fleet tools without external MCP where latency matters:

| Tool | Implementation |
|------|----------------|
| `fleet_list_clusters` | registry.List |
| `fleet_query_resources` | fan-out list/watch |
| `fleet_compare` | get + diff library |
| `fleet_policy_status` | ACM adapter |

## Security

- mTLS between agent and gateway sidecar when split
- Allowlist server URLs at config load
- No tool execution on hub with hub-admin unless mode=PROVISION and role=fleet_admin

## Related Specs

- `what/tools.md`
- `how/cluster-connectivity.md`
