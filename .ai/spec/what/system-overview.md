# System Overview

Red Hat OpenShift Fleet Intelligence is a **fleet-scoped control plane** for multi-cluster operations with optional **agent-first** workflows. It complements OpenShift Console and Red Hat Advanced Cluster Management; it does not replace them.

## Behavioral Rules

### Identity and Scope

1. Fleet Intelligence is a **hub-resident** capability (management cluster) that aggregates managed clusters via ACM APIs and in-cluster MCP tools.

2. The product serves **fleet operators** first; developer delivery workflows are secondary but supported via GitOps and pipeline integrations.

3. All agent capabilities are **opt-in** at tenant level. Default for new tenants is **disabled**.

4. Non-agentic operation MUST achieve the same outcomes as agentic paths (parity tenet).

### Proposal-Centric Agent Model

5. Agents MUST NOT apply destructive or mutating changes without an approved `FleetProposal` resource or equivalent policy auto-approval (regulated SKUs default to human approval).

6. Every proposal MUST include: `proposalId`, scope, intent summary, evidence references, planned actions, blast radius, prerequisites, rollback plan, and estimated impact.

7. Proposals are **immutable** once submitted for approval; edits create a new proposal version with parent linkage.

### Integration Boundaries

8. Fleet Intelligence **does not** include: OpenShift Console core, ACM core controllers, Intelligent Assistant service codebase, or RAG content build pipelines. It **integrates** with them.

9. Intelligent Assistant provides LLM orchestration, MCP client, quota, redaction, and conversation modes (ASK / TROUBLESHOOTING). Fleet Intelligence adds fleet scope, proposals, waves, and fleet audit ledger.

10. Red Hat Advanced Cluster Security provides security findings consumed as evidence; remediation flows through approved proposals.

### Deployment Models

11. MUST support: connected, disconnected, air-gapped, multi-tenant cloud, FIPS-enabled clusters.

12. MUST support self-managed and managed Red Hat OpenShift clusters in the same fleet view with clear entitlement markers.

13. MUST support concurrent OpenShift versions (N, N-1) with version-aware documentation retrieval delegated to Intelligent Assistant RAG indexes.

### Zero-Downtime and Waves

14. Lifecycle mutations that affect workload availability MUST be modeled as **waves** with explicit health gates.

15. Failed gates MUST halt promotion and MUST generate a rollback proposal within 60 seconds of halt detection (controller SLO).

## Constraints

1. **OpenShift-only fleet** in v1.
2. **Hub rate limits:** bounded concurrent cluster operations per hub configuration.
3. **Audit append-only:** ledger entries cannot be deleted via API; only retention expiry.
4. **Cross-tenant isolation:** no proposal or audit leakage across tenants on shared hubs.

## Planned Changes

| Key | Summary |
|-----|---------|
| FLEET-001 | FleetAgentConfig CRD and operator |
| FLEET-002 | Console embed plugin |
| FLEET-003 | Four-eyes approval for regulated SKUs |
| FLEET-004 | Predictive maintenance proposals |
