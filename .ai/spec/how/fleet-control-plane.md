# Fleet Control Plane

Hub-resident services for fleet registry, membership sync, and capability discovery.

## Architecture

```
membership-sync ──► fleetregistry.Store ◄── fleet-agent API
        ▲                    │
        │                    ▼
   ACM / GitOps /      capability.ProfileCache
   Manual import
```

## Fleet Registry

### Data Model (CRD or SQL)

Primary CR: `Fleet` / `FleetMember` (namespaced on hub) OR relational tables:

- `fleets`, `fleet_members`, `cluster_sets`, `cluster_set_members`, `capability_profiles`

### Membership Sync Controller

1. Watches RHACM `ManagedCluster` when `membership.source` includes `acm`.
2. Reconciles every `sync_interval_seconds`:
   - Add/update members
   - Mark removed clusters `Removed`
   - Refresh `openshift_version`, labels, `connectivity_status`
3. Emits event `MemberSyncComplete` with success/fail counts.

### Capability Profile Builder

On each member update:

1. Discovery: `/apis`, `/api/v1`, OpenShift `config.openshift.io/v1`
2. OLM: list CSVs in `openshift-operators` + configured namespaces
3. Build `capabilities[]`: e.g., `acm.v1`, `acs.v1`, `ols.v1`, `gitops.v1`, `kyverno.v1`
4. Store profile hash; invalidate MCP tool filter cache on change

### Cluster Sets

- Reconcile `ClusterSet` CRs from ACM into local index
- GitOps-defined sets: watch ConfigMap or fleet repo path `cluster-sets/`

## API Adapters

| Adapter | Package | Notes |
|---------|---------|-------|
| ACM | `integrations/acm` | ManagedCluster, Policy, Placement |
| GitOps membership | `integrations/gitops` | Parse fleet repo |
| Manual | `fleetregistry/manual` | Kubeconfig secret reference |

## Connectivity Probing

Lightweight probe (HEAD `/healthz` or `/readyz` on cluster API) updates `connectivity_status` without full sync.

## Failure Modes

| Failure | Behavior |
|---------|----------|
| ACM API down | Last-known membership; status `Degraded` |
| Single spoke probe fail | Member `Unreachable`; exclude from mutation fan-out |
| Registry DB down | `/readyz` fails; no new queries |

## Configuration Wiring

Reads `fleet_config.*` from `what/fleet-model.md` and `what/compatibility.md`.

## Related Specs

- `what/fleet-model.md`
- `how/cluster-connectivity.md`
