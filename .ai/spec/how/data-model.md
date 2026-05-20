# Data Model

## ClusterRecord

```yaml
name: string          # ACM name
version: string       # OpenShift x.y.z
topology: enum
deployment_model: enum
landing_zones: [string]
labels: map
operators:
  - name: string
    version: string
    healthy: bool
connectivity: enum    # healthy | degraded | unreachable
```

## LandingZone

```yaml
id: string
display_name: string
allowed_versions: [string]
required_operators: [string]
policy_bundles: [string]   # ACM policy names
change_windows: [cron]
labels: map
```

## Plan (excerpt)

```yaml
apiVersion: fleet.agent.openshift.io/v1alpha1
kind: FleetPlan
metadata:
  name: {workflow-id}
spec:
  workflow_type: upgrade-readiness
  mode: advise
  landing_zone: prod
  openshift_versions: ["4.16.12", "4.17.5"]
  steps:
    - order: 1
      title: Check ClusterVersion
      cluster_scope: ["cluster-a"]
      integration: api
  evidence:
    - uri: /api/fleet/v1/evidence/{id}
      summary: ClusterVersion Progressing=False
  risks:
    - severity: high
      description: OLM operator foo unhealthy on 3 clusters
```

## Proposal Mutation Types

| type | execute_via |
|------|-------------|
| `acm-policy` | ACM API |
| `gitops-sync` | OpenShift GitOps |
| `manifest-patch` | Hub-approved PR or ACM addon `[PLANNED]` |
| `upgrade-target` | ACM upgrade policy / documented procedure |

## ApprovalRecord

```yaml
approver: string
decision: approved | rejected
policy_gate_snapshot: object
timestamp: RFC3339
```
