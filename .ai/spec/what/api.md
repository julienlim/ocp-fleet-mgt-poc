# Fleet REST API (Behavioral Contract)

Prefix: `/api/fleet/v1` | Auth: Kubernetes bearer + ACM hub RBAC

## Endpoints (behavioral)

| Method | Path | Behavior |
|--------|------|----------|
| GET | `/health` | Liveness |
| GET | `/ready` | Hub, IA proxy, ledger store ready |
| GET | `/clusters` | Filtered inventory |
| GET | `/clusters/{id}` | Detail + capability matrix |
| GET | `/landingzones` | List baselines |
| POST | `/proposals` | Create proposal (agent or template) |
| GET | `/proposals/{id}` | Get proposal + status |
| POST | `/proposals/{id}/approve` | Approve with optional ticket |
| POST | `/proposals/{id}/reject` | Reject with reason |
| POST | `/proposals/{id}/dry-run` | Simulate actions |
| POST | `/executions` | Start from approved proposal |
| GET | `/executions/{id}` | Wave state |
| POST | `/executions/{id}/halt` | Emergency halt |
| POST | `/sessions` | Start IA fleet session (proxied) |
| GET | `/audit` | Query ledger |
| GET | `/tokens/usage` | Usage reports |
| POST | `/transparency/ack` | Record notice acceptance |

## Streaming

- `POST /sessions/{id}/stream` proxies Intelligent Assistant SSE with fleet metadata headers (`X-Fleet-Scope`, `X-Fleet-Purpose`).

## Errors

| Code | When |
|------|------|
| 403 | Agent disabled or RBAC deny |
| 409 | Proposal state invalid for action |
| 413 | Context too large (delegate to IA) |
| 429 | Token quota exceeded |

## Constraints

- All mutating endpoints require audit record within 1s of commit (async buffer max 1s).
