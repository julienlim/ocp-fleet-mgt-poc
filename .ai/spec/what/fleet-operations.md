# Fleet Operations

Behavioral requirements for domain workflows: installation, upgrade, troubleshooting, GitOps, pipelines, security, autoscaling, lifecycle, HCP, Service Mesh.

## Installation & Bootstrap

1. Install plans MUST declare: OpenShift version, topology (IPI, UPI, agent-based, HCP), infrastructure provider reference (via RHACM), and target ClusterSet.

2. Preflight checks include: DNS, certificates, pull secrets (disconnected), quota, and landing-zone policy compliance.

3. Install plans do not execute without approval; progress surfaces via RHACM provisioning APIs.

## Upgrade

4. Upgrade readiness evaluates per cluster: `ClusterVersion`, unavailable operators, failing PDBs, GitOps out-of-sync, ACS critical violations.

5. Fleet upgrade plans group clusters into **waves** respecting: version skew, maintenance windows, and placement labels.

6. Canary wave failure MUST auto-pause subsequent waves and offer rollback plan.

7. OLM operator upgrades MAY be included as sub-steps with independent health checks.

## Troubleshooting

8. Incident correlation groups alerts by: workload, namespace, GitOps application, mesh route, and shared infrastructure.

9. Troubleshooting plans rank hypotheses with confidence scores and linked evidence.

10. Log/metric collection respects data residency labels — no export outside permitted zones.

## OpenShift GitOps

11. Fleet view maps ApplicationSet → managed clusters → sync status.

12. GitOps plans specify: target revision, sync options, sync waves, and health check probes.

13. Revert plans MUST show manifest diff per cluster before approval.

## OpenShift Pipelines

14. Fleet PipelineRun view filters by failure class (SCC, quota, storage, task image).

15. Pipeline plans MAY trigger TaskRun creation on approved clusters only.

## Security (Advanced Cluster Security)

16. Security plans prioritize namespace-scoped remediation over cluster-wide deny rules.

17. Critical violations block auto-approve regardless of allow-list.

## Autoscaling

18. Capacity plans distinguish: MachineSet/node pool scaling (platform), HPA/VPA (workload), HCP node pools.

19. Scale-down plans MUST check PDB and custom business blackout windows.

## Hosted Control Planes

20. HCP operations MUST identify management cluster vs hosted cluster roles in blast radius.

21. Node pool and control-plane availability checks precede upgrade/scale plans.

## OpenShift Service Mesh

22. Mesh plans include federation link health, certificate expiry, and mTLS strictness drift.

23. Traffic shift steps require confirmable success metrics (error rate, latency) before next step.

## Cluster Lifecycle

24. Decommission plans require: workload evacuation checklist, final backup acknowledgement, and regulatory hold bypass (dual approval).

25. Hibernate plans verify no critical workloads with `do-not-disrupt` labels.

## Zero-Downtime

26. Workload-impacting steps MUST declare strategy: rolling, canary, blue-green, or maintenance deferral.

27. Plans failing PDB simulation cannot reach `pending_approval` unless emergency override.

## Planned Changes

| Key | Summary |
|-----|---------|
| OFI-410 | Kueue / multi-cluster queue awareness for batch workloads |
| OFI-420 | Carpenter node provisioning plan templates |
