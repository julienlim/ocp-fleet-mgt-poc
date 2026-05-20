# UI Console Plugin

Fleet context, streaming chat, approval UX — aligned with Rancher AI UI and OpenShift Console patterns (OLS console plugin).

## Placement

- **ACM Console** — Primary: Fleet navigation item under All Clusters
- **OpenShift Console** on hub — Same plugin when fleet agent hosted on standalone management cluster
- **[PLANNED]** — Standalone web UI for non-ACM customers

## Core Views

### 1. Fleet Copilot (Chat)

- Fleet picker → cluster subset chips → mode selector (ASK/TROUBLESHOOT/REMEDIATE)
- Streaming markdown + structured cards (cluster comparison table, timeline)
- Attachment drop zone (logs, YAML, alerts)
- Approval modal: impact summary, cluster list, diff preview for patches

### 2. Fleet Overview Dashboard

- Health rollup: reachable %, upgrade skew, policy compliance %
- Version distribution chart
- Top issues from last fleet query [PLANNED: saved queries]

### 3. Incident Timeline (Komodor-style)

- Horizontal timeline: events + GitOps syncs + change records
- Filter by cluster; link to spoke console

## API Integration

| UI action | API |
|-----------|-----|
| Send message | `POST /queries` + SSE `stream` |
| Approve tool | `POST /tool-approvals/decision` |
| List clusters | `GET /fleets/{id}/clusters` |
| Resume chat | `GET /conversations/{id}` |

## Auth

- Uses console OAuth token; passes `Authorization` and `X-Fleet-Id`
- Client MCP headers: fetch requirements from `GET /mcp/servers`

## Feature Flags

`ui_config.features`: `remediate_mode`, `provision_mode`, `gitops_pr_flow`, `acs_cards`

## Accessibility and Safety

- REMEDIATE mode: red accent + confirmation interstitial
- Production cluster set: extra confirm checkbox
- Display OpenShift version per cluster in tool result cards

## Related Specs

- `what/api.md`
- `what/observability.md` (timeline artifact rendering)
