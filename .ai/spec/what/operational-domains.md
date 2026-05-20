# Operational Domains

Domain-specific behavioral rules for top OpenShift fleet operational concerns.

## Installation & Import

1. **install-readiness** validates: hub prerequisites, ACM channel, network paths to spokes, pull secrets (disconnected), required operators, RBAC for agent service account.

2. Import failures produce actionable Plan steps with Console/ACM links—not generic errors.

## Upgrade

3. **upgrade-readiness** checks: cluster version, available upgrade path, ClusterVersion conditions, critical operators (OLM), PVC/storage defaults, PodDisruptionBudgets for platform workloads, HCP control-plane health.

4. Blockers are **P0** (must fix) or **P1** (waivable with approval). Waivers recorded in audit.

5. **upgrade-wave** never starts execute without per-cluster readiness pass within wave window.

## Troubleshooting

6. **incident-triage** follows: scope → gather evidence (events, logs, metrics via Lightspeed MCP) → correlate changes → hypothesize root cause → propose remediation (mode-dependent).

7. For HCP: always inspect hosted cluster API and node pools before node-level conclusions on workers.

8. Top concern shortcuts: scheduling (pending pods), storage (CSI/PVC), networking (Routes/Ingress/SDN), image pull (ICSP/mirror), quota, certificate expiry.

## GitOps (OpenShift GitOps)

9. **gitops-drift** lists Applications outOfSync/degraded per cluster; proposal includes `sync` vs `rollback` with target revision; execute calls GitOps API only.

10. Fleet Agent does not store application manifests; diffs are previews from live comparison.

## Pipelines (OpenShift Pipelines / Tekton)

11. **pipeline-failure** aggregates PipelineRun failures by cluster; proposes fix categories: RBAC, PVC, parameter, task image, quota.

12. Links to Console PipelineRun detail view.

## Security & Compliance

13. **security-posture** incorporates ACM policies, compliance operator results (if installed), and image vulnerability summaries where available.

14. Execute mode for security is limited to: policy enforcement via ACM, label fixes, non-destructive quarantine—no workload deletion without explicit approval tier.

## Autoscaling

15. **autoscale-health** reviews ClusterAutoscaler, MachineAutoscaler, HPA, VPA; flags conflicted min/max, unreachable metrics, or pending scale loops.

16. Recommendations are advisory unless execute approved for safe parameter patches.

## Cluster Lifecycle

17. **lifecycle-decommission** checklist: backup confirmation, GitOps removal, ACM detach, finalizer guidance, DNS/load balancer cleanup pointers.

18. Decommission execute requires `fleet.lifecycle.execute` RBAC and production landing zone dual approval.

## Hosted Control Planes

19. **hcp-lifecycle** skills are mandatory for HCP topology workflows; standard node troubleshooting skills must not run against control-plane namespaces without HCP guard.

## Planned Changes

| Key | Summary |
|-----|---------|
| FA-0500 | Certificate renewal advisory across fleet |
| FA-0510 | etcd defrag guidance for applicable topologies |
