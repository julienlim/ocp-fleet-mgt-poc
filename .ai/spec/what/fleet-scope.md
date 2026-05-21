# Fleet Scope

## Behavioral Rules

### Cluster Registry

1. A cluster is **managed** when ACM `ManagedCluster` exists and `ManagedClusterConditionAvailable=True`.

2. Fleet scope selections MUST filter by: name, label, `ManagedClusterSet`, landing zone ID, OpenShift version, topology (`standard`, `compact`, `hosted`), environment (`dev`, `stage`, `prod`), and connectivity (`connected`, `disconnected`, `airgapped`).

3. Version skew across scope MUST be surfaced in UI and proposals; agents MUST NOT assume uniform APIs without version checks.

### Landing Zones

4. A landing zone is a named baseline: required labels, ACM policies, optional GitOps repo refs, logging/monitoring endpoints, and network segmentation metadata.

5. Clusters MUST map to exactly one primary landing zone; secondary tags allowed via labels.

6. Drift detection compares live cluster state to landing zone **declared** state, not live peer clusters.

### Hosted Control Planes

7. HCP clusters MUST display control plane separation in scope summaries (management vs hosted workers).

8. HCP-specific operations (node pool scale, kubeconfig rotation proposals) MUST be tagged `topology=hosted`.

### Topology and Operators

9. Fleet inventory MUST include OLM `ClusterServiceVersion` health signals when MCP tool `fleet.olm.status` is available.

10. Optional operators (Service Mesh, GitOps, Pipelines, ACS) appear in **capability matrix** per cluster; agents MUST degrade gracefully when operator absent.

## Configuration Surface

| Field | Purpose |
|-------|---------|
| `spec.landingZones[]` | Baseline definitions |
| `spec.clusterLabelSelector` | Default fleet view |
| `spec.maxConcurrentOperations` | Hub throttle |
| `spec.versionSkewPolicy` | Allowed N/N-1 mix for waves |

## Constraints

- Maximum clusters per hub proposal scope: configurable, default 500 (soft), hard 2000 with sharded waves.
- Air-gapped clusters MUST NOT trigger outbound model calls from hub unless local inference configured.
