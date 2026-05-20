# Cluster Connectivity

Spoke API access patterns for multi-cloud, managed, and private clusters.

## Connection Profiles

`connectivity.profiles[]` per cluster or label selector:

| Profile type | Use case |
|--------------|----------|
| `public` | Internet-routable API |
| `private-link` | ROSA/ARO private API |
| `bastion` | SSH/jump proxy tunnel |
| `acm-proxy` | RHACM cluster proxy endpoint |

## Credential Broker

```
TokenForUser(user, cluster_id):
  1. If impersonation enabled:
       exchange user OAuth → spoke impersonation token (SubjectAccessReview first)
  2. Else if ACM Available:
       use cluster proxy with user headers
  3. Else:
       deny — no elevated fallback for user queries
```

### Secret Storage

- Import kubeconfig as Secret `fleet-member-<cluster_id>` in hub namespace
- Encrypt at rest; rotate on ACM credential rotation events

## Managed Cloud

| Model | Approach |
|-------|----------|
| ROSA | STS/OIDC; respect SRE RBAC boundaries in prompts |
| ARO | AAD federation; optional Azure MCP add-on |
| OSD | Shared responsibility prompts |

**[PLANNED: FLEET-180]** — Cloud IAM federation to eliminate static kubeconfigs.

## HCP / Hosted Clusters

- API may be on hub; `cluster_id` maps to hosted cluster namespace
- Tools use hosted-specific resource paths (HC, NodePool)

## Timeouts and Circuit Breaking

- Per-cluster timeout from `agent_config.per_cluster_timeout_seconds`
- Circuit breaker: 5 consecutive failures → open 60s → half-open probe

## Disconnected

- All images and LLM endpoints must be on-prem registry/service
- No external HTTP from agent pods except configured allowlist

## Related Specs

- `what/compatibility.md`
- `what/security.md`
- `how/mcp-gateway.md`
