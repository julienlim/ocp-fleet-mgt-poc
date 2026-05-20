# Fleet Inventory

Unified inventory of OpenShift clusters, landing zones, and platform attachments.

## Behavioral Rules

### Cluster Records

1. Every managed cluster has a **cluster record**: identity (ACM name), API URL, OpenShift version, topology (`standard` \| `hcp-management` \| `hcp-hosted`), deployment model (`self-managed` \| `managed`), provider region/zone metadata, connectivity status, last-sync timestamp.

2. Inventory syncs from ACM ManagedCluster (or equivalent) at configurable interval and on demand. Stale records (> configurable threshold) are marked **degraded** in UI.

3. Cluster records are immutable in identity; version and labels update on sync.

### Landing Zone Membership

4. Clusters belong to one or more landing zones via labels (`fleet.agent.openshift.io/landing-zone=<id>`). Zone inheritance applies policies and version allow-lists.

5. Removing a cluster from a zone requires confirmation if active workflows reference it.

### OLM and Platform Operators

6. Fleet Agent aggregates **ClusterServiceVersion** health and version for operators flagged in landing-zone baselines (e.g., must-run operators).

7. Operator missing or unhealthy on a cluster surfaces as **fleet blocker** for upgrade and execute workflows.

### Hosted Control Planes

8. HCP-hosted clusters expose: hosted cluster name, parent management cluster, node pool status, control-plane availability. HCP-management clusters expose hosted cluster count and template versions.

9. HCP topology MUST be visible in inventory filters and workflow scoping.

### Multi-Version Matrix

10. Fleet Agent maintains a **version matrix** view: count of clusters per version per landing zone, and supported upgrade edges from Red Hat compatibility data (cached, refreshed periodically).

## Constraints

1. Inventory is **read-only** toward cluster APIs except through approved workflow execution paths.

2. Provider metadata is descriptive only (labels); Fleet Agent does not provision cloud resources.

## Planned Changes

| Key | Summary |
|-----|---------|
| FA-0110 | Cluster inventory API aligned with kubernetes-sigs cluster-inventory concepts |
