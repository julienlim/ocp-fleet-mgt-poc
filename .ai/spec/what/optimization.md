# Optimization (Cost, Capacity, Best Practices)

## Behavioral Rules

### Right-Sizing

1. Recommendations MUST include: workload, namespace, cluster, current requests/limits, suggested values, confidence, and savings estimate.

2. Production namespaces require `warn` default; apply proposals require approval.

### Cost Optimization

3. Fleet cost index aggregates idle CPU/memory, orphaned PVCs, and oversized nodes by landing zone.

4. Cost proposals MUST NOT delete data volumes without `confirmDataLoss` acknowledgement.

### Autoscaling and Carpenter-Class Provisioning

5. Node autoscaling recommendations respect MachineSet/CAPI/ManagedNodePool abstractions per topology.

6. Carpenter-class (dynamic node provisioning) proposals include instance type, limits, consolidation policy impacts.

7. HCP node pool scaling proposals separate from worker MachineSets.

### Best Practices

8. Best-practice checks include: PSA labels, missing PDBs, missing quotas, pull secrets expiry, insecure routes (configurable pack).

9. Recommendations are **proposals only** unless customer enables auto-remediation for `info` severity.

### Multi-Cluster Scheduling

10. When Kueue or equivalent batch schedulers detected, fleet view shows queue depth and pending workloads; proposals may suggest quota adjustments.

## Constraints

- Savings estimates are advisory; not billing guarantees.
- FinOps execute role separate from platform execute role (configurable).
