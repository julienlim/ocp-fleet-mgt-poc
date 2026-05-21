# System Overview

Red Hat OpenShift Fleet Intelligence (OFI) is a **fleet-scoped operational layer** for multi-cluster OpenShift estates. It correlates inventory and signals across clusters, produces **policy-governed plans and proposals** (opt-in agentic workflows), and integrates execution with RHACM, OpenShift GitOps, and OpenShift Pipelines.

## Behavioral Rules

### Identity and Scope

1. Fleet Intelligence is a **fleet control service** deployed on the management hub (RHACM) or a dedicated fleet namespace. It does NOT replace RHACM, the OpenShift Console, OpenShift GitOps controllers, or OpenShift Lightspeed—it extends them.

2. The service supports **self-managed and managed** OpenShift (ROSA, OSD), **traditional and Hosted Control Planes**, and **multi-version fleets** within the supported upgrade skew matrix.

3. All REST APIs are versioned under `/api/fleet-intelligence/v1`. Health and metrics endpoints are unversioned.

4. **Non-agentic** fleet operations (inventory, dashboards, guided wizards) MUST function with `agentic.enabled: false`.

### Fleet Fabric

5. Fleet inventory is sourced from RHACM `ManagedCluster`, `ManagedClusterSet`, placement rules, and optional cluster inventory API signals.

6. Each cluster record includes: name, displayName, version, topology type, connectivity mode (connected, disconnected, air-gapped), landing-zone labels, compliance profile, and last-sync timestamps.

7. Users see only clusters permitted by Kubernetes RBAC and RHACM policies. Cross-tenant leakage is forbidden.

### Agentic Operations (Opt-In)

8. When `agentic.enabled` is true, the service may run bounded agent loops (observe → hypothesize → plan → simulate → approval → execute → verify).

9. **Default agentic mode** for new enablement is `plan` (no mutations). `execute` requires explicit administrative configuration.

10. Agent behavior aligns with OpenShift Lightspeed patterns: RAG over version-scoped documentation, MCP tools for live state, PII redaction, quota, and streaming responses.

### Plans and Approvals

11. Every agentic output that could cause mutation is represented as a **Plan** with: summary, evidence[], steps[], policyEvaluation, blastRadius, and rollback.

12. Plans require approval from a user with `fleet-intelligence/plans/approve` unless the action is on the customer's auto-approve allow-list (see `policy-and-compliance.md`).

13. Unapproved plans expire after a configurable timeout (default 7 days). Approved plans awaiting execution expire after a separate timeout (default 24 hours).

### Execution

14. Approved plan steps execute via **adapters**: RHACM policy/placement, OpenShift GitOps Application/ApplicationSet, OpenShift Pipelines TaskRun, or documented manual steps.

15. The service MUST NOT execute steps that fail policy simulation or exceed blast-radius limits configured for the fleet.

16. Each executed step emits an **audit event** with actor, plan ID, step ID, targets, and outcome.

### Deployment Environments

17. **Multi-tenant cloud**: strong namespace isolation; per-tenant FleetIntent and policy profiles.

18. **Disconnected / air-gapped**: on-cluster LLM and local RAG bundles; no mandatory external inference.

19. **Strict compliance**: FIPS cryptography, immutable audit, segregation of duties, export to customer SIEM.

20. **Zero-downtime**: plans MUST declare PDB/surge/canary constraints for workload-impacting steps.

### Landing Zones

21. Landing zones are expressed as RHACM governance (ClusterSets, policies, placements) plus labels. Fleet Intelligence scores **drift** against declared baselines and proposes remediations scoped to a single zone unless a cross-zone operation is explicitly approved.

## Configuration Surface

| Section | Purpose |
|---------|---------|
| `fleet.hubNamespace` | Deployment namespace |
| `fleet.clusterSets` | Default ClusterSet scope |
| `agentic.enabled` | Master opt-in for agents |
| `agentic.defaultMode` | `observe` \| `plan` \| `execute` |
| `agentic.maxIterations` | Tool loop cap per request |
| `policy.profile` | Regulatory / custom policy pack |
| `policy.autoApprove` | Allow-list of low-risk action classes |
| `policy.blastRadius.maxClusters` | Max clusters per plan |
| `llm.provider` | Lightspeed-compatible provider config |
| `rag.bundleVersion` | Documentation corpus version |
| `audit.retentionDays` | Audit log retention |
| `integrations.rhacm` | Hub endpoint, credentials |
| `integrations.gitops` | Argo CD instance mapping |
| `integrations.pipelines` | Pipeline service accounts |
| `integrations.acs` | ACS endpoint for security signals |

## Constraints

1. **Red Hat OpenShift ecosystem only** for managed targets and integrations.
2. **Opt-in agents** — never enabled silently on upgrade.
3. **Deny by default** for mutations without approval or allow-list match.
4. **Version-aware** — plans MUST gate features by cluster OpenShift version.
5. **HCP-safe** — operations distinguish management vs hosted control plane nodes.
6. **FIPS-ready** — deployable on FIPS-enabled clusters.
7. **No production data in model training** — inference only.

## Planned Changes

| Key | Summary |
|-----|---------|
| OFI-100 | GA fleet fabric + observe mode |
| OFI-200 | Plan mode with Lightspeed shared service |
| OFI-300 | Execute adapters for RHACM + GitOps |
| OFI-400 | Autonomous allow-listed remediation |
| OFI-500 | Multi-hub federation for very large estates |
