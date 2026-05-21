# Fleet Fabric

Unified inventory and health layer across the OpenShift fleet.

## Behavioral Rules

1. Fleet fabric refreshes from RHACM on interval `fabric.syncInterval` (default 60s) and on `ManagedCluster` watch events.

2. Cluster health aggregates: Kubernetes Ready condition, ACM health score, GitOps sync summary, ACS compliance score, and optional custom health checks.

3. **Multi-version** fleets display supported skew warnings when any cluster is outside the documented upgrade path.

4. **Topology** classification: `traditional`, `hostedControlPlane`, `managedService` (ROSA/OSD), with HCP parent management cluster linkage.

5. **Connectivity**: `connected`, `disconnected`, `airGapped` — drives RAG bundle and LLM endpoint selection.

6. **Landing zone** labels (required set configurable): e.g., `zone`, `environment`, `complianceProfile`, `dataResidency`.

7. Drift detection compares live labels and policies to `LandingZoneBaseline` CRs; drift score 0–100 surfaces in UI.

8. Fleet-wide search supports: cluster name, label selector, version, application name, namespace, alert fingerprint.

9. Inventory export API returns JSON/CSV for CMDB integration (read-only, audited).

## Constraints

- Stale data older than `fabric.staleThreshold` (default 5m) MUST show warning badge.
- Clusters removed from RHACM MUST age out of fabric within `fabric.tombstoneGrace` (default 24h) while retaining audit history.

## Planned Changes

| Key | Summary |
|-----|---------|
| OFI-110 | Cluster inventory API v1alpha1 integration |
