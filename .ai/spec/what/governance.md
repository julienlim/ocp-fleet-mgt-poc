# Governance

Policy-as-code, GitOps, placement, and drift — drawing from RHACM, Kyverno/Nirmata EKS fleet patterns, Karmada propagation, and Azure/GKE fleet governance.

## Behavioral Rules

### Policy Engines

1. Before any **mutating** tool executes, the system MUST run a **pre-flight policy check** against configured engines.

2. Supported engines (one or more):

   | Engine | Source | Pre-flight data |
   |--------|--------|-----------------|
   | RHACM governance | `Policy` / `PolicyReport` on hub or spoke | Compliance, violations |
   | Kyverno | `PolicyReport`, admission labels | Deny/warn rules |
   | OPA/Gatekeeper | Constraint violations | [PLANNED] |
   | Custom Rego bundle | `governance.rego_bundle_url` | [PLANNED] |

3. If engines disagree, `governance.primary_engine` wins for deny; warnings from secondary engines MUST be appended to user-visible output.

4. Policy denial MUST return: rule name, severity, remediation doc link, and whether break-glass is available.

### GitOps Alignment

5. When `governance.gitops_first=true` (default), mutating tools on resources with `argocd.argoproj.io/*` or `app.kubernetes.io/managed-by: openshift-gitops` labels MUST:

   a. Block direct patch by default  
   b. Offer: open PR, trigger Application sync, or show diff  
   c. Allow break-glass only with `REMEDIATE` + `break_glass_reason` + approval

6. Fleet agent MUST read Application health from OpenShift GitOps (or Flux CRs) for drift questions without mutating.

7. **Bootstrap flows** (PROVISION mode) MUST commit to declared fleet repo structure (cluster-init, policies, apps) per AWS/Nirmata workshop patterns — not ad-hoc cluster edits.

### Placement and Propagation

8. RHACM placement MUST be evaluated before fleet-wide mutations: only clusters in bound `PlacementDecision` are eligible.

9. Karmada-style overrides [PLANNED: FLEET-170] — cluster-specific field overrides in GitOps MUST be respected when comparing drift.

10. Policy propagation status MUST be explainable: "policy X is pending on cluster Y because Z".

### Drift Detection

11. **Configuration drift** queries MUST compare: Git declared state vs live API (last-synced) per cluster.

12. Drift reports MUST categorize: `Missing`, `Extra`, `Different`, `Orphaned`.

13. Remediation suggestions MUST prefer Git revert over live patch unless break-glass.

### Fleet Standards Catalog

14. Administrators MAY define **fleet standards** — named bundles of policies (e.g., `baseline-4.16`, `pci-segment`).

15. Natural language "is my fleet compliant with baseline?" MUST map to standard → policies → per-cluster reports.

16. Standards MUST be versioned; upgrading a standard MUST not retroactively delete historical compliance snapshots.

### Audit and Change Records

17. Every approved mutation MUST emit a **change record**: who, when, mode, tools, clusters, before/after hashes, policy evaluation result.

18. Change records MUST be exportable to SIEM (CEF/JSON) and retained per `security.audit.retention_days`.

## Configuration Surface

| Field Path | Type | Default | Purpose |
|------------|------|---------|---------|
| `governance.primary_engine` | enum | `acm` | Primary deny authority |
| `governance.engines.acm.enabled` | bool | true | ACM policies |
| `governance.engines.kyverno.enabled` | bool | false | Kyverno reports |
| `governance.gitops_first` | bool | true | Prefer GitOps path |
| `governance.standards[]` | list | [] | Named policy bundles |
| `governance.break_glass.roles` | list | `fleet_admin` | Roles allowed break-glass |

## Constraints

1. **Deny wins** — Any engine deny blocks execution; warn-only does not block unless configured.

2. **No policy bypass via LLM** — Tool implementations MUST call policy service; LLM cannot pass `skip_policy=true`.

3. **Read-only policy queries** — Compliance reads MUST work without mutating permissions.

## Planned Changes

| Key | Summary |
|-----|---------|
| FLEET-170 | Karmada override-aware drift |
| FLEET-171 | OPA/Gatekeeper adapter |
| FLEET-172 | Automated policy remediation PRs |
