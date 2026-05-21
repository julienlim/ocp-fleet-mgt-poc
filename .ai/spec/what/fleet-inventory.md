# Fleet Inventory

## Behavioral Rules

1. Every **ManagedCluster** registered in ACM on the hub automatically appears as a `FleetCluster` within 5 minutes, unless excluded by label selector `fleet.openshift.io/exclude=true`.

2. **Direct import** allows non-ACM clusters via kubeconfig secret + validation webhook; imported clusters require manual partition assignment.

3. Required metadata fields: `name`, `clusterID`, `openshiftVersion`, `topology` (`standard`|`compact`|`edge`|`hcp`), `management` (`self`|`managed`), `partition`, `connectivity` (`Connected`|`Unreachable`|`Unknown`), `lastSeen`.

4. Optional metadata: `landingZone`, `region`, `complianceTier`, `labels`, `capacitySummary`, `gitOpsSummary`, `acsSummary`.

5. **Health status** is `Healthy`, `Degraded`, or `Critical` derived from:
   - API unreachable → `Critical`
   - Any failed platform operator → `Degraded` minimum
   - Critical alert firing (configurable list) → `Critical`
   - GitOps out-of-sync > threshold → `Degraded`

6. **List API** supports filter: partition, health, version, topology, label selector, full-text search on name.

7. **UI/CLI/API parity:** `GET /clusters`, `oc fleet list`, console table must return same ordering when sorted by `name`.

8. Inventory cache in disconnected mode serves last-known state with `staleSince` timestamp visible to users.

9. **Workload inventory** (MVP partial): counts of VMs and Knative services per cluster when operators present; no full VM list in MVP.

10. Decommission removes cluster from active inventory; historical audit retained per retention policy.

## Acceptance Scenarios

- Register 10 managed clusters → 10 `FleetCluster` rows within 5 min.
- Disconnect network to cluster → status `Unreachable` within 2 probe intervals.
- User without partition access → 403 on list.
