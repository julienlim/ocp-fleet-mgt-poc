# Integrations

Required and optional integration contracts with Red Hat and ecosystem components.

## Behavioral Rules

### Red Hat Advanced Cluster Management (RHACM)

1. When ACM is detected on hub:

   - Membership sync from `ManagedCluster`, `ClusterSet`, labels
   - Policy compliance via `Policy` and `PolicyReport`
   - Placement via `Placement` / `PlacementDecision`
   - `ManifestWork` status for GitOps-delivered hub resources

2. ACM is the preferred channel for **cluster import lifecycle** (available, unavailable, detached).

3. Fleet agent MUST NOT fight ACM labels; it MAY add non-conflicting labels `fleet.agent.openshift.io/*`.

4. Observability: ACM Grafana/ACM metrics MAY be queried via MCP tools when endpoints configured.

### Red Hat Advanced Cluster Security (RHACS)

5. When RHACS Central is reachable:

   - Ingest deployment risks, violations, CVE summaries per cluster
   - Map RHACS cluster ID ↔ fleet `cluster_id`

6. Security agent MUST use ACS tools before recommending image or deployment changes.

7. No write integration to ACS required for MVP; read-only MCP toolset sufficient.

### OpenShift Lightspeed (OLS)

8. Per-spoke OLS detection via `ClusterServiceVersion` or console operator.

9. Delegation rules in `what/multi-cluster-query.md`; shared conversation correlation optional.

10. OLS MCP servers MAY be registered as cluster-scoped MCP behind gateway (oc-mcp, insights-mcp, etc.).

### GitOps

11. OpenShift GitOps (Argo CD) — Application health, sync, diff tools.

12. Flux — `Kustomization` / `HelmRelease` status when detected instead of Argo.

13. Fleet repo pattern (optional): single repo with `clusters/`, `policies/`, `apps/` per Nirmata/AWS workshop layout.

### Observability

14. Supported telemetry sources (any subset):

    - Prometheus/Thanos (ACM observability)
    - OpenShift monitoring stack on spokes
    - Cluster logging (Loki) — query via MCP [PLANNED]
    - OpenTelemetry traces [PLANNED]

15. Metrics queries in natural language MUST specify time window; default last 1h.

### Machine / Upgrade / Provisioning

16. OpenShift update service awareness for upgrade recommendations (version graph).

17. Hive/CMO/CAPI integration [PLANNED] for PROVISION mode cluster creation status.

18. Assisted installer / Agent-based installer — status read-only until PROVISION matures.

### Cloud Provider APIs (Optional)

19. AWS/Azure/GCP MCP modules are optional; require explicit credential secrets and `cloud_provider` match.

20. Cloud tools MUST NOT be invoked for clusters on incompatible provider.

### Komodor-Style Experience (UX Contract)

21. Incident view SHOULD correlate: fleet timeline, recent changes (GitOps + audit), blast radius map, top failing clusters.

22. "What changed?" queries MUST query change records + GitOps sync history + Kubernetes events.

## Configuration Surface

| Field Path | Type | Default | Purpose |
|------------|------|---------|---------|
| `integrations.acm.enabled` | bool | auto | ACM detection |
| `integrations.acs.endpoint` | string | "" | RHACS central URL |
| `integrations.ols.delegate_enabled` | bool | true | OLS passthrough |
| `integrations.gitops.type` | enum | auto | `argocd`, `flux`, `none` |
| `integrations.observability.prometheus_url` | string | "" | Thanos/query URL |

## Constraints

1. **Graceful absence** — Missing integration disables tools only; core fleet features remain.

2. **No hard dependency on Red Hat SaaS** — Except when customer chooses Insights/ACS SaaS endpoints.

3. **Version coupling** — ACM/ACS tools declare minimum operator versions; hide if CSV version too old.

## Planned Changes

| Key | Summary |
|-----|---------|
| FLEET-190 | Hive cluster provisioning status in PROVISION mode |
| FLEET-191 | Loki log MCP across fleet |
| FLEET-192 | Insights recommendation MCP |
