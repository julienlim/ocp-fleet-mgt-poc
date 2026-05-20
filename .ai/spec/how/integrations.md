# Integrations

Adapter pattern for Red Hat platform components.

## ACM Adapter

| Capability | API / Resource |
|------------|----------------|
| Cluster list | `ManagedCluster` |
| Policies | `ConfigurationPolicy`, `PolicyReport` |
| Placements | `Placement`, `PlacementDecision` |
| Observability | Metrics/alerts fan-in where configured |

Sync interval: 60s default; watch where supported.

## OpenShift Console Adapter

- Generate deep links: `/k8s/ns/{ns}/{resource}/{name}?cluster={cluster}`
- Console **fleet handoff** query params: `?fleet-workflow={id}&cluster={name}`

## Lightspeed Adapter

| Call | Use |
|------|-----|
| `/v1/query` (stream) | NL planning on hub |
| MCP tools (per-cluster) | Evidence on spoke via hub proxy token |

Hub proxies MCP with scoped service account; user RBAC enforced on each tool call.

## OpenShift GitOps Adapter

- List `Application` / `ApplicationSet` health per cluster
- Preview sync via dry-run
- Execute: trigger sync only after approval

## OpenShift Pipelines Adapter

- List `PipelineRun` failures (label selector, time window)
- Link to Console pipeline run

## OLM Adapter

- List CSV status for baseline operators per landing zone

## Install/Upgrade Adapter

- Read `ClusterVersion`, `Update` history
- Surface upgrade graph from cached Red Hat compatibility metadata (not live phone-home required in disconnected if bundle shipped with operator)

## HCP Adapter

- `HostedCluster`, `NodePool` CRs on management clusters
- Separate tool guard in agent runtime

## Failure Handling

| Integration down | Behavior |
|------------------|----------|
| Lightspeed | NL disabled; form-based workflows only |
| Member API | Step skipped; marked degraded; plan continues for other clusters |
| GitOps | Drift workflow advise-only |
