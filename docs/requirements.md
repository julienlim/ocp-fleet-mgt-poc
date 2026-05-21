# OpenShift Fleet Intelligence — Requirements (Full Vision)

**Document type:** Lean agile requirements catalog  
**Version:** 0.1 | **Status:** Draft

---

## Goal (Why)

Enterprise OpenShift customers operate large, regulated, multi-version fleets across connected and disconnected environments. They need a **fleet-scoped, agentic operations capability** that reduces MTTR and operational toil while proving **who approved what, what AI suggested, and what actually ran**—without replacing ACM or the OpenShift Console.

## Target users

| Persona | Needs |
|---------|--------|
| **Platform / Fleet SRE** | Lifecycle, upgrade, capacity, zero-downtime changes |
| **Security / compliance engineer** | Policy remediation, audit export, AI transparency |
| **Application developer / DevOps** | GitOps, Pipelines, multi-cluster promotion |
| **FinOps / capacity planner** | Right-sizing, cost optimization |
| **Enterprise architect** | Landing zones, topology standards, version skew |
| **Regulated enterprise customer** | Immutable logs, data residency, disconnected AI, SoD |

## Desired state

A single **fleet command experience** (UI + CLI + API) where users discover fleet health, receive evidence-backed agent **plans**, approve executions under policy, and audit all actions—including AI—in parity across surfaces; supporting containers, OpenShift Virtualization, OpenShift Serverless, HCP, Service Mesh, autoscaling/Carpenter, and OLM operators.

## Success measures

| Measure | Target (12 mo post-GA) |
|---------|-------------------------|
| MTTR reduction (fleet P1) | ≥30% |
| Upgrade wave success without rollback | ≥95% |
| Drift detected before customer-reported incident | +50% |
| Audit completeness (agent actions with full chain) | 100% sampled pass |
| UI/CLI/API parity P1 defects | 0 |
| Enterprise EA customers with agentic opt-in | ≥60% |
| Token/cost attribution accuracy | ±5% vs billing source |

---

## Feature categories

### A. Fleet foundation
- Unified inventory (clusters, versions, topology, landing zone, labels)
- Health aggregation (operators, nodes, APIs, critical alerts)
- Fleet partitions (tenant, region, compliance zone)
- Multi-version and multi-cloud OpenShift support (self-managed + managed)

### B. Agentic operations (opt-in)
- Plan → review → approve → execute state machine
- Modes: advisory, troubleshoot (read-heavy), remediate (write)
- Skills/runbooks: install, upgrade, troubleshoot, GitOps, Pipelines, mesh, HCP day-2
- Simulation / dry-run and blast-radius scoring

### C. Lifecycle & landing zones
- Install/bootstrap templates per landing zone
- Upgrade planning (waves, canaries, skew rules)
- Cluster import, decommission, HCP-specific flows
- Zero-downtime deploy patterns for platform and apps

### D. Security & policy
- ACS-integrated context; remediation proposals
- Policy-as-code gates (ACM, Gatekeeper)
- Configuration drift detection and self-healing (GitOps-led)
- Continuous configuration refactoring recommendations
- SPIFFE/SPIRE workload identity guidance where deployed

### E. Delivery & developer experience
- OpenShift GitOps drift and promotion visibility
- OpenShift Pipelines failure correlation and fix proposals
- Application templates across container / VM / Serverless

### F. Observability & reliability
- Observability curation (dashboards, alerts, logs)
- SLO/error budget management fleet-wide
- Troubleshooting with attached evidence (metrics, logs, events)

### G. Capacity, autoscaling, cost
- Carpenter / cluster autoscaler / HPA-VPA recommendations
- Resource and capacity optimization
- Cost optimization views and chargeback hooks
- Token usage reporting for AI workloads

### H. Trust, AI governance, compliance
- Immutable audit ledger (AI + human actions)
- Transparency notices; jurisdictional logging profiles
- PII/secrets redaction in prompts and logs
- RBAC, SoD, break-glass with enhanced audit
- Quota and rate limits per user/team/fleet

### I. Experience & interfaces
- Console extension (opt-in), complementary to ACM UI
- `oc fleet` CLI plugin
- Versioned REST API
- Non-agentic parity for all P0 flows

### J. Deployment topologies
- Multi-tenant cloud hub
- Connected, disconnected, air-gapped
- FIPS-compatible crypto paths

---

## Requirements (template)

---

### REQ-FI-001: Fleet inventory and health lens

**Title:** Unified fleet inventory and health aggregation

**Problem:** Operators lack a single normalized view of cluster identity, version, topology, and health across ACM and standalone clusters.

**Outcome / Success:** 100% of registered clusters appear in inventory within 5 minutes of registration; health rollups match source APIs within defined SLA.

**User story:** As a **platform SRE**, I want **a fleet-wide inventory with health rollups** so that **I can prioritize incidents without logging into each cluster**.

**Considerations and constraints:**
- Desired: Labels for landing zone, compliance tier, criticality; support HCP, edge, standard topologies.
- Constraints: Read-only by default; RBAC-scoped; works disconnected (cached inventory).

**Acceptance criteria:**
- Given clusters registered via ACM or direct import, when I query fleet inventory via UI/CLI/API, then I receive consistent IDs, versions, and topology metadata.
- Given a managed cluster loses connectivity, when health is computed, then status shows `Unreachable` with last-known timestamp.
- Given RBAC limits me to partition P, when I list clusters, then I only see partition P (UI = CLI = API).

**Open questions:** Federated inventory across multiple hubs?

**Dependencies:** ACM ManagedCluster API; cluster inventory alignment.

**Assumptions / risks:** Risk—stale cache in long disconnected windows. Assume ACM present for most enterprise fleets.

---

### REQ-FI-002: Plan-first agent orchestration

**Title:** Agent plans with mandatory approval for mutations

**Problem:** Ad hoc AI chat on single clusters causes unapproved changes and no fleet blast-radius view.

**Outcome / Success:** ≥99% of production mutations originate from approved plan IDs; rollback rate <5%.

**User story:** As a **security engineer**, I want **agents to produce diffable plans before any change** so that **I can enforce separation of duties**.

**Considerations and constraints:**
- Desired: Evidence attachments, simulation, policy pre-check.
- Constraints: Opt-in per scope; tenant-isolated agent context; token budget.

**Acceptance criteria:**
- Given agentic mode enabled, when I ask for remediation, then I receive a plan ID and no mutation occurs until approval.
- Given a plan violates ACM policy, when submitted for approval, then it is blocked with policy violation detail.
- Given approval timeout, when no action taken, then plan expires and audit records `expired`.

**Open questions:** Auto-approve for severity < low in dev partitions?

**Dependencies:** Intelligent Assistant / Lightspeed patterns; MCP tool gateway.

**Assumptions / risks:** Risk—approval fatigue. Assume policy pre-check reduces noise.

---

### REQ-FI-003: UI / CLI / API parity

**Title:** Surface parity for fleet operations

**Problem:** Enterprise automation requires API/CLI; operators need UI—divergence causes defects and audit gaps.

**Outcome / Success:** Zero P1 parity gaps at GA; contract tests cover P0 scenarios.

**User story:** As an **enterprise architect**, I want **the same plan and audit IDs in UI, CLI, and API** so that **our pipelines integrate without one-off workarounds**.

**Considerations and constraints:**
- Desired: OpenAPI spec; stable resource names; watch/stream for long operations.
- Constraints: Feature flags synchronized across surfaces.

**Acceptance criteria:**
- Given a plan created in CLI, when I open the same plan ID in UI, then state and diffs match.
- Given an API approval, when I export audit CSV, then the approval actor and method (`api`) are recorded.

**Open questions:** GraphQL subset for console only?

**Dependencies:** API aggregation layer; CLI plugin release train.

**Assumptions / risks:** Assume single backend state store.

---

### REQ-FI-004: AI audit, transparency, and token reporting

**Title:** Regulatory-ready AI action logging and token metering

**Problem:** Regulated customers cannot adopt fleet AI without provable logs and usage accounting.

**Outcome / Success:** 100% audit chain completeness in compliance test suite; token reports within ±5%.

**User story:** As a **compliance officer**, I want **exportable audit of all AI-generated and AI-performed actions** so that **we satisfy internal and EU AI Act-style transparency obligations**.

**Considerations and constraints:**
- Desired: Legal hold, retention tiers, redaction profiles, transparency notice versioning.
- Constraints: No PII in clear text logs; air-gapped export bundle.

**Acceptance criteria:**
- Given first-time agent use, when a user consents, then transparency notice version is stored.
- Given an executed plan, when audit is exported, then chain includes prompt hash, tools, approvals, executions, outcome.
- Given monthly close, when token report runs, then usage is broken down by team and fleet partition.

**Open questions:** Default retention period by industry vertical?

**Dependencies:** Cluster logging stack; object storage for immutable ledger.

**Assumptions / risks:** Legal interpretation varies by region—configurable profiles required.

---

### REQ-FI-005: Fleet upgrade orchestration

**Title:** Wave-based fleet upgrades with canaries

**Problem:** Fleet upgrades fail when waves, skew, and operator readiness are not coordinated.

**Outcome / Success:** ≥95% wave success; automatic halt on SLO regression.

**User story:** As a **platform SRE**, I want **upgrade plans with canary clusters and automatic halt** so that **I reduce fleet-wide outage risk**.

**Considerations and constraints:**
- Desired: Version skew policy; maintenance windows; Integration with upgrade channels.
- Constraints: Zero-downtime for workloads where policy requires.

**Acceptance criteria:**
- Given 100 clusters on version N, when I approve wave 1 (5 canaries), then only wave 1 upgrades and others remain.
- Given canary SLO burn exceeds threshold, when detected, then wave halts and audit shows `halted_slo`.

**Open questions:** Who owns default wave sizing—product or customer template?

**Dependencies:** OpenShift upgrade tooling; ACM policies.

**Assumptions / risks:** Risk—long-running waves across time zones.

---

### REQ-FI-006: GitOps drift and self-healing

**Title:** Fleet GitOps drift detection with governed self-heal

**Problem:** Configuration drift across clusters causes incidents; blind auto-sync is unsafe.

**Outcome / Success:** Drift detected on ≥90% of out-of-sync clusters before ticket filing (baseline TBD).

**User story:** As a **DevOps engineer**, I want **fleet drift visibility and approved self-heal** so that **I keep clusters aligned to Git without surprise syncs**.

**Acceptance criteria:**
- Given ApplicationSets out of sync, when drift scan runs, then fleet view lists clusters and diffs.
- Given auto-heal not allowed by policy, when agent proposes sync, then plan requires explicit approval.

**Dependencies:** OpenShift GitOps; ACM placement.

**Assumptions / risks:** Assume Git as source of truth.

---

### REQ-FI-007: Security remediation proposals

**Title:** ACS-informed remediation plans

**Problem:** Critical vulnerabilities span many clusters; manual remediation is slow and inconsistent.

**Outcome / Success:** Median time from critical alert to approved plan < 4 hours (EA benchmark).

**User story:** As a **security engineer**, I want **ranked remediation plans with ACS evidence** so that **I approve consistent fixes fleet-wide**.

**Acceptance criteria:**
- Given ACS critical on image X, when agent analyzes fleet, then plan lists affected clusters and proposed mitigations.
- Given quarantine policy, when approved, then NetworkPolicy or export steps execute with audit trail.

**Dependencies:** Red Hat Advanced Cluster Security.

---

### REQ-FI-008: Observability curation and SLO management

**Title:** Fleet SLO and observability hygiene

**Problem:** Alert noise and missing SLOs prevent fleet-wide reliability management.

**Outcome / Success:** Measurable reduction in false-positive alerts per partition (customer-defined baseline).

**User story:** As an **SRE**, I want **curated dashboards and SLO templates promoted fleet-wide** so that **error budgets are comparable across clusters**.

**Acceptance criteria:**
- Given SLO template v2, when promoted to partition P, then all clusters in P receive consistent recording rules (via GitOps plan).
- Given noisy alert, when agent proposes tuning, then plan includes before/after simulation.

**Dependencies:** User workload monitoring / platform monitoring stack.

---

### REQ-FI-009: Capacity, autoscaling, and cost recommendations

**Title:** Right-sizing and cost optimization at fleet scale

**Problem:** Over-provisioned nodes and Serverless concurrency waste spend; data is fragmented.

**Outcome / Success:** Customers report ≥10% identifiable savings in EA reviews (self-attested).

**User story:** As a **FinOps lead**, I want **fleet recommendations for Carpenter, cluster autoscaler, and quotas** so that **I prioritize savings without breaking SLAs**.

**Acceptance criteria:**
- Given 30 days metrics, when recommendation job runs, then plan shows per-cluster savings estimate and risk.
- Given recommendation approved, when applied, then changes go through plan/approval/audit like other mutations.

**Dependencies:** Metrics; optional Insights cost data.

---

### REQ-FI-010: Workload coverage (containers, VMs, serverless)

**Title:** Fleet operations across workload types

**Problem:** VM and Serverless workloads are invisible to container-only tooling.

**Outcome / Success:** Inventory includes VM and Serverless assets where operators installed; troubleshooting plans cite workload type.

**User story:** As an **application owner**, I want **fleet issues on VMs and Knative services included** so that **I do not need a separate tool chain**.

**Acceptance criteria:**
- Given OpenShift Virtualization VM unhealthy, when fleet troubleshoot runs, then plan references VMI and node capacity.
- Given Serverless service scaling failures, when correlated, then plan references revision and autoscaler settings.

**Dependencies:** OVN-Kubernetes; Virt operator; Serverless operator.

---

### REQ-FI-011: Disconnected and air-gapped operation

**Title:** Full core function without public internet

**Problem:** Regulated customers cannot send AI or telemetry off-site.

**Outcome / Success:** Disconnected install docs completed in lab; no mandatory outbound calls for core paths.

**User story:** As a **regulated platform admin**, I want **on-cluster models and mirrored content** so that **agentic fleet ops work in air-gap**.

**Acceptance criteria:**
- Given air-gapped hub, when agentic troubleshoot invoked, then inference uses configured on-cluster endpoint only.
- Given optional Insights disabled, when operating fleet, then all P0 flows succeed.

**Dependencies:** Mirrored LLM images; offline RAG bundles.

---

### REQ-FI-012: Non-agentic and agentic coexistence

**Title:** Traditional operations remain first-class

**Problem:** Mandating AI alienates risk-averse teams.

**Outcome / Success:** 100% P0 flows available without enabling agents.

**User story:** As a **platform engineer**, I want **wizards and YAML/CLI without AI** so that **I can adopt fleet features incrementally**.

**Acceptance criteria:**
- Given agents disabled for partition P, when users operate, then inventory, upgrades, drift views work via classic UX.

**Dependencies:** None.

---

*Additional REQ-FI-013+ may be split from categories D–J in backlog refinement.*
