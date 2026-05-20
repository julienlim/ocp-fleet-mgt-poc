# Workflow Engine

Orchestrates multi-step, multi-cluster plans from trigger to completion.

## Behavioral Rules

### Workflow Types

1. Built-in workflow types (skills):

   | Type | Purpose |
   |------|---------|
   | `install-readiness` | Bootstrap/import validation |
   | `upgrade-readiness` | Pre-upgrade blockers, operator checks |
   | `upgrade-wave` | Ordered upgrade across landing zone |
   | `incident-triage` | Cross-cluster correlation |
   | `gitops-drift` | Application sync status |
   | `pipeline-failure` | Tekton/OpenShift Pipelines analysis |
   | `security-posture` | Policy and image compliance |
   | `autoscale-health` | HPA/VPA/cluster autoscaler review |
   | `lifecycle-decommission` | Safe cluster removal |
   | `hcp-lifecycle` | HCP-specific checks |

2. Custom workflows via **WorkflowTemplate** CR (admin-defined skill chain). `[PLANNED: FA-0400]`

### Plan Schema

3. A **Plan** contains: `id`, `workflow_type`, `mode`, `landing_zone`, `clusters[]`, `steps[]`, `evidence[]`, `risks[]`, `rollback_narrative`, `created_by`, `openshift_versions[]`.

4. Each **step** has: `order`, `title`, `description`, `cluster_scope`, `requires_approval`, `integration` (acm \| gitops \| lightspeed \| api), `status`, `logs[]`.

5. Plans are versioned; edits after partial execute create a new plan revision.

### Proposals

6. A **Proposal** extends a Plan with `mutations[]`: typed change descriptors (policy, manifest patch, gitops sync, upgrade target).

7. Policy evaluation runs at proposal creation and again pre-execute.

### Correlation

8. Incident workflows accept triggers: alert fingerprint, incident ID, or NL description. Engine correlates by: namespace, workload, operator, node condition, and recent change events (ConfigMaps, deployments, upgrades) within configurable time window.

9. Correlation results rank clusters by confidence score; low-confidence clusters are listed separately.

### Waves

10. Upgrade-wave workflows order clusters by: landing zone policy, dependency graph (hub before spokes optional), and maintenance window.

11. Wave pause on blocker; operator may skip cluster with documented waiver.

### State Machine

```
draft → planning → awaiting_approval → approved → executing → completed
                  ↘ rejected          ↘ failed → (rollback | manual)
```

12. Terminal states emit fleet-level notification (configurable webhook).

## Constraints

1. Maximum clusters per wave defaults to landing-zone policy; hard cap configurable.

2. Long-running executes heartbeat every 30s; stale workflows marked failed.

## Planned Changes

| Key | Summary |
|-----|---------|
| FA-0400 | User-defined WorkflowTemplate CRD |
| FA-0410 | Workflow scheduling (cron advise) |
