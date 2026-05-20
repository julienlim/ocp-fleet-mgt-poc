# API

REST and streaming contracts for fleet agent services and console plugin — versioned under `/api/fleet-agent/v1`.

## Behavioral Rules

### Versioning and Transport

1. All functional endpoints use prefix `/api/fleet-agent/v1`. Health: `/healthz`, `/readyz`. Metrics: `/metrics`.

2. JSON request/response unless streaming (SSE) or WebSocket for jobs.

3. TLS required in production; mTLS optional for service accounts.

4. Standard headers: `Authorization: Bearer`, `X-Fleet-Id`, `X-Request-Id`, `X-Correlation-Id`.

### Core Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/queries` | Submit fleet query (sync or async) |
| GET | `/queries/{id}` | Get query result status |
| DELETE | `/queries/{id}` | Cancel async query |
| GET | `/queries/{id}/stream` | SSE stream for in-progress query |
| POST | `/tool-approvals/decision` | Approve/reject pending tool |
| GET | `/conversations` | List user conversations |
| GET | `/conversations/{id}` | Get conversation |
| PATCH | `/conversations/{id}` | Rename conversation |
| DELETE | `/conversations/{id}` | Delete conversation |
| GET | `/fleets` | List fleets user can access |
| GET | `/fleets/{fleet_id}/clusters` | List members with status |
| GET | `/fleets/{fleet_id}/cluster-sets` | List cluster sets |
| POST | `/fleets/{fleet_id}/sync` | Trigger membership sync |
| GET | `/mcp/servers` | List MCP servers + client header requirements |
| GET | `/config` | Non-secret effective config for UI |
| POST | `/feedback` | Submit response feedback |

### Query Request Shape

```json
{
  "query": "string",
  "mode": "ASK | TROUBLESHOOT | REMEDIATE | PROVISION",
  "fleet_id": "uuid",
  "scope": {
    "cluster_ids": ["..."],
    "cluster_set": "production-eu",
    "namespaces": ["app-ns"],
    "label_selector": "environment=prod"
  },
  "conversation_id": "uuid | null",
  "attachments": [{ "type": "log", "content_type": "text/plain", "body": "..." }],
  "mcp_client_headers": { "server-name": { "Header-Name": "value" } },
  "max_iterations": 8,
  "fail_fast": false,
  "stream": true
}
```

### Query Response (Non-Streaming)

```json
{
  "id": "uuid",
  "status": "Succeeded | PartialSuccess | Failed",
  "answer": "markdown string",
  "structured": { "fleet_summary": {}, "clusters": [] },
  "scope_resolved": { "clusters": [] },
  "incomplete": false,
  "usage": { "prompt_tokens": 0, "completion_tokens": 0 },
  "correlation_id": "uuid"
}
```

### Streaming Events (SSE)

Event types: `scope_resolved`, `agent_selected`, `cluster_started`, `cluster_completed`, `tool_call`, `approval_required`, `aggregation`, `token`, `done`, `error`.

`approval_required` payload:

```json
{
  "approval_id": "uuid",
  "tool_name": "string",
  "cluster_ids": ["..."],
  "impact_summary": "string",
  "arguments": {},
  "blast_radius_class": "L2"
}
```

### Error Model

| HTTP | Code | When |
|------|------|------|
| 400 | `InvalidScope` | Bad cluster set or labels |
| 401 | `Unauthorized` | Missing/invalid token |
| 403 | `Forbidden` | RBAC or policy deny |
| 404 | `NotFound` | Conversation/cluster missing |
| 409 | `ApprovalResolved` | Duplicate approval decision |
| 413 | `ContextTooLarge` | Prompt exceeds window |
| 429 | `QuotaExceeded` | Token quota |
| 503 | `FleetDegraded` | Hub registry unavailable |

### Async Jobs

5. `POST /queries` returns `202` with `{ "job_id", "stream_url" }` when async.

6. `GET /jobs/{job_id}` returns progress: `percent`, `clusters_done`, `clusters_total`, `partial_answer`.

## Configuration Surface

Exposed read-only via `GET /config`: feature flags, enabled integrations, mode caps for current user, MCP servers needing client headers.

## Constraints

1. **Idempotency** — `POST /tool-approvals/decision` is idempotent only before resolution; returns 409 after.

2. **Pagination** — List endpoints use `limit`/`continue` token; max `limit` 500.

3. **Rate limits** — Per-user RPS configurable; returns 429.

## Planned Changes

| Key | Summary |
|-----|---------|
| FLEET-200 | GraphQL facade for console |
| FLEET-201 | Webhook callbacks on job completion |
| FLEET-202 | Batch query API |
