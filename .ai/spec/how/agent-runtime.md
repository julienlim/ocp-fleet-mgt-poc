# Agent Runtime

## Intelligent Assistant Integration

Fleet API acts as **BFF** (backend-for-frontend):

1. Injects fleet system prompt appendix (scope, purpose, policy).
2. Proxies `/v1/query` and streaming endpoints.
3. Maps IA tool-approval callbacks to fleet proposal steps when mutation detected.

## MCP Servers

| Server | Tools (examples) | Tier |
|--------|------------------|------|
| `fleet-acm` | list clusters, get policy violations, apply ManifestWork | read / mutate |
| `fleet-metrics` | query Prometheus/Thanos fleet metrics | read |
| `fleet-gitops` | Application health, propose PR payload | read / mutate |
| `fleet-security` | ACS findings, risk scores | read |
| `fleet-pipelines` | PipelineRun logs, propose Task patch | read / mutate |

Authorization: Kubernetes SA for hub; cluster-scoped tokens via ACM cluster secrets for managed clusters.

## Skills Pipeline

1. User intent → fleet-api selects candidate skills by label (`fleet.skill/upgrade`).
2. IA hybrid RAG selects skill file.
3. Skill prompt includes `{{ fleet_scope_json }}` placeholder.

## Tool Approval State Machine

```
LLM requests tool → IA approval UI/API
                 → if mutating && tenant proposeOnly → deny
                 → if approved → execute → result to LLM
                 → if proposal complete → fleet-api creates FleetProposal CR
```

## Token Budget

- Fleet session inherits IA model context window.
- Fleet adds scope JSON budget cap (default 8KB scope summary).

## Air-Gap

- MCP servers and IA run on-hub only.
- RAG indexes mounted from OCP versioned ConfigMaps/ PVC.
