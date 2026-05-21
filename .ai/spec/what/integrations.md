# Platform Integrations

## Behavioral Rules

### Advanced Cluster Management

1. Fleet Intelligence requires ACM for MVP managed-cluster credential and placement context.

2. Plans that apply manifests respect **Placement** and **ManifestWork** ordering; executor creates ManifestWorks for approved YAML.

3. ACM **Policy** violations surface in plan pre-check with policy name and remediation doc link.

### OpenShift GitOps

4. Drift detection queries `Application` / `ApplicationSet` status on each cluster (via hub cache or live).

5. Approved low-risk plans may: open Git PR (default MVP), or `sync` when `spec.gitOps.allowDirectSync=true` on partition.

6. Self-healing never bypasses Git when `gitOps.enforceGitSourceOfTruth=true` (default).

### OpenShift Pipelines

7. Troubleshoot evidence includes PipelineRun failure summary (task, exit code, log excerpt link).

8. Approved plans may trigger `PipelineRun` retry or parameter patch via ManifestWork.

### Red Hat Advanced Cluster Security

9. MVP: read deployments, images, violations for fleet impact analysis.

10. Post-MVP: approved quarantine/network policies via ACS API.

### Cluster lifecycle

11. **Upgrade plans** read `ClusterVersion` status and available updates from each cluster.

12. **Install/bootstrap** (post-MVP): assisted installer integration via plan templates; MVP advisory only.

13. **Hosted Control Planes:** inventory marks HCP; upgrade plans respect node pool separation.

### Autoscaling and Carpenter

14. Recommendations read MachineSets, NodePools, Carpenter resources, HPA, VPA, Serverless autoscaler.

15. Apply changes only through approved plan steps (post-MVP auto for low risk).

### OpenShift Service Mesh

16. Post-MVP: mesh revision consistency checks across fleet; plans promote revision via GitOps.

### Observability

17. Curated dashboards and SLO rules ship as GitOps payloads in plans—not direct Grafanadb mutation in MVP.

### Landing zones

18. **Landing zone** is a label + template bundle (policies, operators, Git repos) applied at import or install plan.

19. Non-agentic: apply template via wizard; agentic: propose template diff plan.

## Constraints

- No integration may store cluster admin kubeconfig in clear text
- Disconnected: Git/ACS/LLM endpoints must be mirror-internal URLs
