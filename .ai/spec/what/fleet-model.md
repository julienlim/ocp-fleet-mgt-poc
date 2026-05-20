# Fleet Model

Defines how clusters are identified, grouped, and labeled for agent routing, governance, and observability — aligned with GKE Fleet, Azure Fleet Manager, and RHACM hub-spoke concepts.

## Behavioral Rules

### Fleet Entity

1. A **fleet** has: `fleet_id` (stable UUID), `display_name`, `hub_cluster_id`, `created_at`, `labels`, and `status` (`Active`, `Degraded`, `Suspended`).

2. Fleet membership is the set of **member clusters**. Each member has a unique `cluster_id` within the fleet (not necessarily equal to Kubernetes UID; see identity rules).

3. A cluster MAY belong to multiple fleets only if explicitly configured for nested governance (e.g., business unit fleet inside a global fleet). Default is **one fleet per member cluster**.

4. Fleet configuration MUST be stored in hub-local CRDs or a fleet registry service; spokes MUST NOT be required to run fleet agent components for read-only inventory via hub credentials.

### Cluster Identity

5. Each member cluster record MUST include:

   | Field | Required | Description |
   |-------|----------|-------------|
   | `cluster_id` | yes | Stable ID assigned at import |
   | `name` | yes | Human-readable name |
   | `kubernetes_api_url` | yes | API server endpoint |
   | `openshift_version` | yes | e.g., `4.16.12` |
   | `channel` | no | fast/stable/eus |
   | `deployment_model` | yes | `self-managed`, `rosa`, `aro`, `osd-gcp`, `okd` |
   | `cloud_provider` | yes | `aws`, `azure`, `gcp`, `ibm`, `vmware`, `baremetal`, `none`, `mixed` |
   | `topology` | yes | See topology enum |
   | `hub_role` | yes | `hub`, `spoke`, `standalone` |
   | `connectivity_status` | yes | `Reachable`, `Degraded`, `Unreachable` |
   | `last_sync` | yes | ISO8601 timestamp |
   | `labels` | no | User and system labels |
   | `capabilities` | no | Detected APIs/operators |

6. **Identity reconciliation** — On import, the system MUST match existing members by prioritized keys: (1) RHACM `ManagedCluster` name, (2) cluster ID in hub inventory, (3) API URL + CA fingerprint. Duplicate imports MUST merge, not fork.

7. **Version drift** — When `openshift_version` changes on sync, the system MUST update capability maps and RAG index pointers for that cluster without requiring manual re-registration.

### Topology Enum

8. `topology` MUST be one or more of:

   - `standard` — Full control plane + workers
   - `compact` — Control plane nodes run workloads
   - `single-node` — SNO / dev
   - `hosted-control-planes` — HCP / HyperShift-style separation
   - `remote-workers` — Remote worker nodes attached to hub CP
   - `stretched` — Multi-AZ/region control plane
   - `edge` — Far-edge constrained resources
   - `disconnected` — No upstream internet for payloads

9. Topology labels MUST affect agent prompts (e.g., HCP: node troubleshooting differs) and tool availability flags.

### Membership Sources

10. Supported membership sources (at least one required per deployment):

    - **RHACM** — `ManagedCluster` and related CRs on hub
    - **Manual import** — Kubeconfig or token + API URL + CA
    - **GitOps-declared** — Fleet membership from repo (cluster-set YAML)
    - **[PLANNED: FLEET-110]** — Cluster API / Hive / CAPI provisioning flows

11. When RHACM is present, it is the **preferred source of truth** for membership, labels, placement, and policies. Manual entries MUST NOT conflict with ACM names without explicit override flag.

12. Membership sync MUST run on a schedule (default: every 5 minutes) and on demand via API. Sync failures for one cluster MUST NOT block updates for others.

### Fleet Hierarchy and Scoping

13. **Fleet scope** — User session selects: fleet → optional cluster subset → optional namespace subset. Defaults to entire fleet with read-only aggregation.

14. **Environment labels** — Standard labels `environment=dev|stage|prod` and `region=*` SHOULD be promoted for natural-language resolution ("prod clusters in eu-west").

15. **Placement rules** — When RHACM placement is configured, mutating operations MUST respect placement decisions; agent MUST cite which placement policy matched.

### Cluster Sets

16. A **cluster set** is a named subset of fleet members (e.g., `production-eu`, `lab-clusters`). Cluster sets MAY overlap.

17. Users MAY address queries to cluster sets by name. Unresolved set names MUST return a clarifying error with nearest matches.

18. Cluster sets MAY be defined via: UI, API, RHACM `ClusterSet`, or GitOps manifest in fleet repo.

### Degraded and Unreachable Members

19. Unreachable clusters MUST remain in membership with `connectivity_status=Unreachable` and MUST be excluded from default mutating fan-out.

20. Read-only queries MAY include unreachable clusters with a clear warning and partial results from last-known cache (TTL configurable, default 15 minutes).

21. Agents MUST NOT loop indefinitely retrying unreachable spokes; max retries per cluster per request is configurable (default: 1).

## Configuration Surface

| Field Path | Type | Default | Purpose |
|------------|------|---------|---------|
| `fleet_config.id` | string | required | Fleet UUID |
| `fleet_config.hub.cluster_id` | string | required | Hub cluster reference |
| `fleet_config.membership.source` | enum | `acm` | `acm`, `manual`, `gitops`, `mixed` |
| `fleet_config.membership.sync_interval_seconds` | int | 300 | Membership refresh |
| `fleet_config.membership.cache_ttl_seconds` | int | 900 | Stale read cache for unreachable |
| `fleet_config.labels.required` | list | [] | Required labels on import |
| `fleet_config.cluster_sets` | list | [] | Named subsets |

## Constraints

1. **Stable cluster_id** — Once assigned, `cluster_id` MUST NOT change when display name or URL changes; use reconciliation to update metadata.

2. **CA pinning** — API URL changes require CA fingerprint re-validation before mutating calls resume.

3. **No phantom clusters** — Clusters removed from ACM/GitOps MUST be marked `Removed` and excluded from active scope after grace period (default 24h) unless `retain_removed=true`.

4. **Hub is not implicit spoke** — Hub cluster MAY be a fleet member but MUST be explicitly labeled; tools MUST distinguish hub-local vs spoke APIs.

## Planned Changes

| Key | Summary |
|-----|---------|
| FLEET-110 | CAPI/Hive provisioning membership lifecycle |
| FLEET-111 | Cross-fleet federation for MSPs |
| FLEET-112 | Automatic cluster set inference from observability alerts |
