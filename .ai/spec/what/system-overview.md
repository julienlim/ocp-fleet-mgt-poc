# System Overview

**Red Hat OpenShift Fleet Intelligence** is a fleet-scoped operations and agentic orchestration layer for OpenShift. It answers: *What is the state of my fleet? What should we change? Who approved it? What ran?*

## Behavioral Rules

### Identity and Scope

1. Fleet Intelligence is a **hub-resident capability** (Advanced Cluster Management management cluster or equivalent) that coordinates **many OpenShift clusters**. It does not replace cluster-local kube-apiserver.

2. The product is **opt-in** via `FleetIntelligence` CR `spec.enabled` and partition-level `agentMode` (`disabled` | `advisory` | `propose` | `execute-with-approval`).

3. **Non-agentic operations are always available** when the operator is enabled. Agent features require explicit partition enablement.

4. All user-facing capabilities expose **UI (console dynamic plugin), CLI (`oc fleet`), and REST API** with identical resource IDs and state transitions.

5. Supported workload planes: **containers**, **OpenShift Virtualization**, **OpenShift Serverless**. Inventory and plans must declare workload type when scoped.

6. Supported cluster types: **self-managed OpenShift**, **managed OpenShift offerings**, **Hosted Control Planes** topologies, **edge/compact/standard**—recorded in inventory metadata.

7. **Multi-version fleets** are supported with configurable `maxSkew` policy; plans violating skew are rejected at approval pre-check.

### Fleet Command Plane

8. The system maintains a **Fleet Inventory** of clusters with: identity, OpenShift version, topology, landing zone label, partition, connectivity, operator health summary, optional GitOps/ACS summaries.

9. **Fleet partitions** isolate RBAC, agent settings, quotas, and audit retention. A cluster belongs to exactly one partition.

10. **Health rollups** aggregate: API availability, critical alerts, failed operators, GitOps out-of-sync count, upgrade availability. Rollups refresh on interval and on demand.

### Plan-First Agent Model

11. All agent-initiated **mutations** flow through a **Plan** resource with states: `Draft` → `PendingApproval` → `Approved` → `Running` → `Succeeded` | `Failed` | `Cancelled` | `Expired`.

12. **Troubleshoot** sessions default to read-only tools. Promoting to remediation creates a new Plan.

13. Plans include: title, description, steps, evidence references, blast-radius class (`low`|`medium`|`high`), affected cluster list, estimated duration, token budget consumed.

14. **Simulation** (dry-run) when enabled must complete before `Approve` is enabled for `high` blast-radius plans.

15. **Policy pre-check** runs ACM and Gatekeeper evaluations against proposed manifests/actions; failures block approval.

16. **Execution** applies only approved steps. Partial failure halts remaining steps unless `continueOnError` explicitly set in approved plan (default false for production partitions).

### Trust Layer

17. **Audit events** are append-only for: transparency notice acceptance, session start/end, prompt submission (redacted storage), tool invocation, plan state change, approval/denial, execution step, token debit.

18. **Token metering** records per: user, team (from RBAC/group mapping), partition, model, plan/session.

19. **Transparency notices** display on first agent use per user per partition; version stored in audit.

20. **Export** produces signed bundles (JSON Lines + manifest) for date range and partition filters.

### Integrations (read/write boundaries)

21. **ACM** is the source of truth for managed cluster registration and placement policies.

22. **OpenShift GitOps** provides application sync status; approved plans may create PRs or trigger sync per policy.

23. **OpenShift Pipelines** runs are correlated in troubleshoot evidence; approved plans may patch resources or trigger re-run.

24. **Red Hat Advanced Cluster Security** supplies vulnerability and runtime policy context; MVP read-only.

25. **OpenShift Lightspeed / Intelligent Assistant** supplies LLM inference and MCP patterns; Fleet Intelligence adds fleet scope and plan/audit envelope.

26. **OLM operators** (Service Mesh, Carpenter, Serverless, Virt, etc.) are managed via approved plans referencing Subscription/CR changes—not direct unapproved API calls.

### Deployment Constraints

27. **Connected, disconnected, and air-gapped** hubs supported. No mandatory public internet for core inventory, plans, audit.

28. **Multi-tenant cloud** hubs enforce partition isolation at API and datastore layers.

29. **Zero-downtime** application patterns are recommended via plans; platform upgrades use wave/canary semantics with halt on SLO regression.

30. **FIPS mode** must be supported when hub cluster runs in FIPS mode.

## Configuration Surface

| Field | Purpose |
|-------|---------|
| `spec.enabled` | Master enable |
| `spec.partitions[]` | Partition name, agentMode, quotas |
| `spec.inference` | LLM endpoint, model, TLS, disconnected bundle |
| `spec.audit.retention` | Per-partition retention days |
| `spec.audit.redactionProfile` | PII/secret patterns |
| `spec.policy.preCheck` | Enable ACM/Gatekeeper gates |
| `spec.integrations` | GitOps, ACS, Pipelines endpoints |

## Constraints

1. Does not replace OpenShift Console or ACM UIs—complements via plugin and deep links.
2. Does not store long-term metrics; queries observability backends.
3. Agent write tools disabled when `agentMode=advisory`.
4. Cross-partition plan references forbidden.
5. Maximum clusters per hub MVP: 500 (soft); GA target: 5000.

## Planned Changes

| Key | Summary |
|-----|---------|
| FI-PLANNED-001 | Federated hub inventory |
| FI-PLANNED-002 | Auto-remediation for `low` risk with policy contract |
| FI-PLANNED-003 | Full HCP install automation |
| FI-PLANNED-004 | Service Mesh fleet lifecycle agent skills |
