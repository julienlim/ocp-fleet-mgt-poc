# API

Versioned REST API under `/api/fleet-intelligence/v1`.

## Core Resources

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/fleet/clusters` | List fabric inventory (filtered) |
| GET | `/fleet/clusters/{id}` | Cluster detail + health |
| GET | `/fleet/drift` | Landing zone drift report |
| POST | `/agent/query` | Agentic query (streamed SSE) |
| POST | `/plans` | Create plan (from agent or template) |
| GET | `/plans/{id}` | Plan detail |
| PATCH | `/plans/{id}` | Edit draft / submit for approval |
| POST | `/plans/{id}/approve` | Approve |
| POST | `/plans/{id}/reject` | Reject |
| POST | `/plans/{id}/execute` | Start execution |
| POST | `/plans/{id}/simulate` | Re-run simulation |
| GET | `/incidents` | List correlated incidents |
| GET | `/incidents/{id}` | Incident timeline |
| POST | `/webhooks/alerts` | Alert ingestion |
| GET | `/audit/events` | Audit query |

## Streaming

`POST /agent/query` returns `text/event-stream` with chunk types: `text`, `tool_call`, `tool_result`, `plan_fragment`, `evidence`, `end` — aligned with Lightspeed streaming conventions.

## Auth

All endpoints except `/health`, `/ready`, `/metrics` require Kubernetes bearer token. Aggregation via `SubjectAccessReview` for fleet-scoped resources.

## Errors

| Code | Meaning |
|------|---------|
| 403 | RBAC or agentic disabled |
| 409 | Plan state conflict |
| 413 | Context/token budget exceeded |
| 422 | Policy simulation failed |

## Planned Changes

| Key | Summary |
|-----|---------|
| OFI-130 | gRPC streaming for large fleet exports |
