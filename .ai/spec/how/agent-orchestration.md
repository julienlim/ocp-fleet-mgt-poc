# Agent Orchestration

## Components

| Component | Responsibility |
|-----------|----------------|
| `AgentRouter` | Selects mode, skills, max iterations |
| `DocsRetriever` | Version-scoped RAG per target cluster version |
| `ToolGatherer` | MCP tool discovery + RBAC filter |
| `PlanBuilder` | Converts agent output to Plan CR |
| `StreamWriter` | SSE chunks to UI |

## Query Pipeline (PLAN mode)

```
Request → auth → mode check → skill match → RAG inject → LLM
    → tool loop (simulate only) → PlanBuilder → policy eval → persist Plan
```

## Tool Loop

1. Gather tools from configured MCP servers (`mcp-fleet-tools`, Lightspeed cluster tools read-only).
2. Filter by user RBAC and mode (OBSERVE: read tools only).
3. Execute tool calls with round timeout 300s; cap tokens per Lightspeed `tool_budget_ratio`.
4. Final iteration: text-only, emit `plan_fragment` events.

## Skills

| Skill | File | Domain |
|-------|------|--------|
| install | `skills/install.yaml` | Provisioning |
| upgrade | `skills/upgrade.yaml` | CV, operators |
| troubleshoot | `skills/troubleshoot.yaml` | Incidents |
| secure | `skills/secure.yaml` | ACS remediation |
| scale | `skills/scale.yaml` | Autoscaling |
| lifecycle | `skills/lifecycle.yaml` | Decommission/hibernate |
| mesh | `skills/mesh.yaml` | Service Mesh |

Skill selection: hybrid retrieval (dense + sparse) over skill descriptions; threshold configurable.

## Lightspeed Integration

When `FleetIntent.spec.llmRef` set, reuse provider config from existing `OLSConfig` CR; fleet service acts as additional consumer with separate quota bucket.

## Conversation Storage

PostgreSQL (HA) or SQLite (dev single-replica); keyed by `(userId, fleetConversationId)`.
