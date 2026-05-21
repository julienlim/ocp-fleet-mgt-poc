# Requirements: Red Hat OpenShift Fleet Intelligence

**Version:** 0.1-draft | **Date:** 2026-05-20

---

## Goal (Why)

Enterprise customers operate Red Hat OpenShift at fleet scale across connected, disconnected, and air-gapped estates with strict compliance and zero-downtime requirements. Today, lifecycle, GitOps, pipeline, security, mesh, autoscaling, and optimization work is fragmented across consoles and runbooks, while ad-hoc AI tools create **audit and regulatory risk**.

We are building Fleet Intelligence to provide a **governed, opt-in, agent-first** multi-cluster layer that unifies propose → approve → execute workflows—without replacing OpenShift Console or ACM—while meeting AI transparency and logging obligations for regulated industries.

---

## Target Users

| Segment | Needs |
|---------|--------|
| **Enterprise platform teams (regulated)** | Audit trails, approval chains, air-gap, data residency, transparency notices |
| **Enterprise security & GRC** | Drift detection, policy remediation proposals, attributable AI actions |
| **Managed service providers** | Multi-tenant isolation, per-customer token budgets, landing zone templates |
| **Application delivery teams** | Cross-cluster GitOps and Tekton health, promotion safety |
| **FinOps / IT governance** | Cost and right-sizing with fleet rollups |

---

## Desired State

A platform engineer opens a **fleet workspace**, selects scope (clusters, versions, landing zones, environments), and receives **evidence-backed proposals** for upgrades, troubleshooting, drift remediation, security fixes, autoscaling, mesh config, and optimization. Approved plans execute via **wave orchestration** with rollback and zero-downtime gates. Every AI and human action is **logged, metered, and explainable**. Non-agentic paths remain fully supported.

---

## Success Metrics

| Metric | Target (12 mo) | Measurement |
|--------|----------------|-------------|
| Fleet upgrade planning adoption | ≥40% of customer upgrade windows | Hub telemetry: proposals created vs manual |
| Critical drift MTTR | −30% vs baseline cohort | Time from violation detect → close |
| AI action audit coverage | 100% in regulated SKUs | Ledger completeness audit |
| Rightsizing / utilization | +25% fleet utilization index | Aggregated recommendation adoption |
| Zero-downtime success | ≥99.5% wave promotions without SLO breach | SLO gate pass rate |
| Customer trust (AI) | ≥80% CSAT on transparency clarity | In-product survey post-enablement |
| Token governance | 100% tenants with quotas configured | Policy CR applied |

---

## Feature Categories

### A. Fleet Foundation & Scope

| ID | Requirement | Priority |
|----|-------------|----------|
| A1 | Register self-managed and managed OpenShift clusters across versions | P0 |
| A2 | Fleet scope by label, landing zone, environment, topology (incl. HCP) | P0 |
| A3 | Multi-hub and hub-spoke awareness via ACM | P0 |
| A4 | Connected, disconnected, air-gapped deployment profiles | P0 |
| A5 | Landing zone templates and baseline policy binding | P1 |

### B. Agent Control Plane (Opt-In)

| ID | Requirement | Priority |
|----|-------------|----------|
| B1 | Tenant-level enablement: off / propose-only / approve-to-execute | P0 |
| B2 | Integration with OpenShift Intelligent Assistant (modes, MCP, quota) | P0 |
| B3 | Fleet-scoped MCP tools (read → mutate with approval) | P0 |
| B4 | Structured proposal objects (diff, blast radius, rollback, prerequisites) | P0 |
| B5 | Skills library for fleet workflows (upgrade, drift, cost, etc.) | P1 |
| B6 | Non-agentic parity for all propose/execute paths | P0 |

### C. Lifecycle Operations

| ID | Requirement | Priority |
|----|-------------|----------|
| C1 | Install and import guidance agents with pre-flight checks | P1 |
| C2 | Upgrade planning across versions with canary waves | P0 |
| C3 | Scale and decommission proposals with dependency checks | P1 |
| C4 | Hosted Control Planes lifecycle visibility and remediation | P1 |
| C5 | Zero-downtime wave gates (health, SLO, compliance) | P0 |
| C6 | Rollback proposals on gate failure | P0 |

### D. Day-2 Operations

| ID | Requirement | Priority |
|----|-------------|----------|
| D1 | Troubleshooting agents with correlated logs, events, metrics | P0 |
| D2 | OpenShift GitOps (Argo CD) sync health and remediation proposals | P1 |
| D3 | OpenShift Pipelines (Tekton) failure analysis and fix proposals | P1 |
| D4 | OpenShift Service Mesh config and health fleet views | P1 |
| D5 | OLM operator health across fleet | P1 |
| D6 | Submariner / multicluster networking status in scope | P2 |

### E. Security & Compliance

| ID | Requirement | Priority |
|----|-------------|----------|
| E1 | Integration with Red Hat Advanced Cluster Security findings | P0 |
| E2 | ACM policy violation aggregation and remediation proposals | P0 |
| E3 | Configuration drift detection vs declared baseline | P0 |
| E4 | CVE and advisory-aware upgrade recommendations | P1 |
| E5 | SPIFFE/SPIRE workload identity posture reporting (where deployed) | P2 |

### F. Capacity, Autoscaling & Optimization

| ID | Requirement | Priority |
|----|-------------|----------|
| F1 | Cluster autoscaling and node provisioning (Carpenter-class) recommendations | P1 |
| F2 | Right-sizing recommendations (CPU/mem/request/limit) | P0 |
| F3 | Best-practice recommendations (PSA, quotas, PDBs, etc.) | P1 |
| F4 | Cost optimization views and action proposals | P1 |
| F5 | Resource utilization fleet dashboards | P0 |
| F6 | Multi-cluster queue / batch scheduling awareness (Kueue-style patterns) | P2 |

### G. AI Operations, Logging & Audit

| ID | Requirement | Priority |
|----|-------------|----------|
| G1 | Immutable audit ledger for AI and human fleet actions | P0 |
| G2 | Token usage reporting per user, team, cluster, tenant | P0 |
| G3 | Jurisdiction-aware AI transparency notices | P0 |
| G4 | Purpose tags per session (troubleshoot / optimize / cost / lifecycle) | P0 |
| G5 | PII/secret redaction before model egress | P0 |
| G6 | Configurable retention and export for eDiscovery | P1 |
| G7 | Explainable transcripts linked to proposals and executions | P0 |

### H. Developer Experience & Delivery

| ID | Requirement | Priority |
|----|-------------|----------|
| H1 | Application promotion proposals across environments | P1 |
| H2 | Workflow automation hooks (webhooks, Tekton triggers post-approval) | P2 |
| H3 | IDE/MCP exposure for approved fleet tools (policy-bound) | P2 |

### I. UI/UX (Complementary Surfaces)

| ID | Requirement | Priority |
|----|-------------|----------|
| I1 | Standalone Fleet Intelligence UI (agent-first, proposal-centric) | P0 |
| I2 | Embeddable panel in OpenShift Console (opt-in) | P1 |
| I3 | ACM deep links and shared context handoff | P0 |
| I4 | Cursor-inspired: command palette, plan diff, inline evidence | P1 |

### J. Platform & Non-Functional

| ID | Requirement | Priority |
|----|-------------|----------|
| J1 | Multi-tenant isolation on shared management hubs | P0 |
| J2 | FIPS-compatible deployment | P0 |
| J3 | RBAC integration (OAuth, Kubernetes, ACM) | P0 |
| J4 | Rate limiting and hub-safe concurrency | P0 |
| J5 | Observability: Prometheus metrics, alerting | P0 |

---

## Out of Scope (v1)

- Unattended autonomous execution without approval or policy gate
- Non-OpenShift cluster management
- Replacement of ACM placement or GitOps engines

---

## References

- [PRFAQ.md](PRFAQ.md)
- [TENETS.md](TENETS.md)
- [UI-WORKFLOWS.md](UI-WORKFLOWS.md)
- [.ai/spec/what/](../.ai/spec/what/README.md) | [.ai/spec/how/](../.ai/spec/how/README.md)
