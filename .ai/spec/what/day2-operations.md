# Day-2 Operations

## Behavioral Rules

### Troubleshooting

1. Troubleshooting sessions MUST accept attachments: alert, log, event, metric query, API object (aligned with Intelligent Assistant attachment types).

2. Correlation across clusters MUST use shared labels (`app`, `service`, `environment`) when present.

3. Root cause narratives MUST cite evidence IDs; unsupported claims MUST be labeled `hypothesis`.

### OpenShift GitOps

4. Fleet view aggregates Application, ApplicationSet, AppProject health per cluster.

5. Remediation proposals MAY include: sync retry, resource patch, ignore difference (with justification field required).

6. GitOps changes default to **Git PR proposal** not direct cluster apply (configurable per landing zone).

### OpenShift Pipelines

7. Pipeline failure analysis MUST link TaskRun/PipelineRun UID, failed step logs, and recent cluster events.

8. Fix proposals MUST NOT store secrets in proposal body; reference Secret names only.

### OpenShift Service Mesh

9. Mesh proposals MUST identify control plane revision, dataplane version skew, and mTLS mode impacts.

10. Canary traffic changes require mesh-specific gate: error rate and latency thresholds.

### OLM Operators

11. Operator health degradation MUST surface in fleet inventory; upgrade proposals respect OLM dependency constraints.

## Constraints

- Read-only troubleshooting tools usable in `proposeOnly` tenant mode.
- Direct cluster mutation for GitOps only with `gitOpsDirectApply: true` landing zone flag (default false).
