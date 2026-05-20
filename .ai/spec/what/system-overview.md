# System Overview

**Fleet Agent** is the multi-cluster control-plane service for agentic and non-agentic OpenShift fleet operations. It runs on the ACM hub (or equivalent fleet management cluster) and coordinates workflows across registered OpenShift clusters.

## Behavioral Rules

### Identity and Scope

1. Fleet Agent is a **hub-scoped** service. It does not run user workloads on member clusters except via explicit, approved integration calls (ACM, GitOps, APIs).

2. Fleet Agent **complements** OpenShift Console (single-cluster UX) and ACM (policy, placement, observability). It must deep-link to both; it must not reimplement their primary editors.

3. Fleet Agent integrates **OpenShift Lightspeed** for natural-language interaction and per-cluster evidence gathering via MCP. Lightspeed scope remains per-cluster; Fleet Agent adds fleet orchestration and cross-cluster correlation.

4. All agentic capabilities are **opt-in** at fleet scope. When disabled, only non-agentic inventory and navigation features are available.

### Personas

5. Supported personas: **Platform SRE**, **Application Platform Engineer**, **Security/Compliance Officer**, **Support Engineer**. Each persona has RBAC-scoped workflow catalogs and tool permissions.

### Deployment Models

6. Supported cluster types: self-managed OpenShift, Red Hat OpenShift on AWS (ROSA), Azure Red Hat OpenShift (ARO), and other managed OpenShift offerings in the support matrix.

7. Supported topologies: single-cluster hub, standard multi-cluster, **Hosted Control Planes (HCP)** management and hosted clusters, and mixed fleets.

8. Supported version policy: multiple concurrent OpenShift minor versions in one fleet; every plan step MUST declare `min_compatible_version` and `target_version`.

9. **Disconnected** operation: all features work without public internet when Lightspeed and LLM endpoints are reachable on-cluster or via customer proxy.

10. **FIPS**: cryptographic modules and TLS profiles align with OpenShift FIPS guidance on hub and spokes.

### Landing Zones

11. A **landing zone** is a named fleet partition with: allowed version sets, mandatory OLM operators, ACM policy bundles, network baseline labels, and change-window calendars.

12. Workflows default scope to the operator's authorized landing zone(s). Expanding scope requires elevated RBAC and explicit UI confirmation.

### Non-Agentic Baseline

13. With agents disabled, Fleet Agent MUST still provide: cluster inventory, health aggregation, landing-zone filters, and deep links to Console/ACM resources.

## Configuration Surface

| Section | Purpose |
|---------|---------|
| `fleet.hub_cluster` | Hub API endpoint and credentials reference |
| `fleet.agentic_enabled` | Master switch for agent features |
| `fleet.default_mode` | `advise` \| `propose` \| `execute` (max mode allowed) |
| `fleet.landing_zones[]` | Zone definitions and inherited baselines |
| `lightspeed.endpoint` | Lightspeed service URL on hub |
| `acm.integration` | ACM API/placement/policy endpoints |
| `transcripts.retention_days` | Audit retention |
| `approval.policy_gate` | ACM policy evaluation before execute |

## Constraints

1. **No silent mutation** — Execute mode never applies changes without recorded human approval (except `[PLANNED: FA-0100]` policy-auto-remediate for labeled non-prod zones).

2. **Git source of truth** — GitOps changes flow through OpenShift GitOps Applications, not Fleet Agent internal stores.

3. **Version honesty** — Advice for version N must not use RAG or tools scoped only to version M without explicit labeling.

4. **Hub failure isolation** — Member cluster workloads continue if Fleet Agent is unavailable.

## Planned Changes

| Key | Summary |
|-----|---------|
| FA-0100 | Optional auto-remediate for labeled dev landing zones |
| FA-0200 | Cross-hub federation for very large estates |
| FA-0300 | Embedded evaluation harness for plan quality |
