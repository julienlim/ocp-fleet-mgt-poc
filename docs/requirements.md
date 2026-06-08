# OpenShift Fleet Intelligence — Requirements (Full Vision)

**Document type:** Lean agile requirements catalog  
**Version:** 0.2 | **Status:** Draft

---

## Goal (Why)

Enterprise OpenShift customers need a **fleet-scoped Cluster Nervous System** that moves from reactive fixes to **anticipatory self-healing, self-optimization, and self-tuning**—with **cost management as a strength**—while proving constitutional bounds, risk scores, token costs, and human sovereignty over destructive change.

## Target users

| Persona | Needs |
|---------|--------|
| **Platform / Fleet SRE** | Lifecycle, upgrade, capacity, zero-downtime, kill/pause control |
| **Security / compliance engineer** | Constitutional trust, policy remediation, audit export, adversarial testing |
| **Application developer / DevOps** | GitOps, Pipelines, Developer Hub, multi-cluster promotion |
| **FinOps / capacity planner** | Right-sizing, Carpenter, Cost Management, token/inference budgets |
| **Enterprise architect** | Landing zones, topology standards, federation |
| **Regulated enterprise customer** | Immutable logs, disconnected AI, SoD, transparency notices |

## Desired state

Always-on **PersonaPacks** maintain a fleet world model and spawn evidence-backed **Plans** with **risk scores**, **token estimates**, and **recovery strategies**. Humans approve destructive change. **Memory flywheel** learns patterns. **Live agent observability** enables pause/kill. **UI, CLI, API parity** across containers, VMs, and Serverless.

## Success measures

| Measure | Target (12 mo post-GA) |
|---------|-------------------------|
| MTTR reduction (fleet P1) | ≥30% |
| Proactive proposals before ticket | ≥40% of P1 class |
| Upgrade wave success without rollback | ≥95% |
| Drift detected pre-incident | +50% |
| Audit + trace completeness | 100% sampled pass |
| Plans showing risk + token estimate | 100% |
| UI/CLI/API parity P1 defects | 0 |
| Identifiable cost savings (EA self-report) | ≥10% |
| Memory-influenced successful replays | ≥25% of repeat incidents |

---

## Feature categories

### A. Cluster Nervous System
- Always-on PersonaPacks (SRE Watchdog, Security Guardian, Cost Analyzer)
- Live world model per partition
- Anomaly-triggered proposals; predictive signals
- Recovery strategies: contain, restore, remediate, optimize

### B. Constitutional trust
- Persona/skill constitutions (never-rules, approval classes)
- Agent-aware policy engine (admission + runtime)
- Risk score (0–100) on every plan/proposal
- Estimated token cost on every plan/proposal
- Destructive actions always require human approval
- Adversarial red-team PersonaPack (post-MVP GA)

### C. Agent observability
- Live cognition dashboard (tools, tokens/sec, latency)
- Pause, inspect, resume, kill controls
- Cost attribution per persona/skill/model

### D. Memory flywheel
- Episodic, pattern, and playbook memory
- Cross-cluster learning with permeability controls
- Proactive proposals from high-confidence patterns (opt-in)

### E. Interpretability
- Structured reasoning traces; rejected alternatives
- Proof artifacts; causal replay
- Query API for compliance scenarios

### F. Inference economics
- Token budgets as fleet resources
- Model routing (capable vs efficient vs on-cluster)
- Sub-second cold start for read-only analysis (target)

### G. Fleet foundation
- Inventory, health, partitions, landing zones
- Multi-version, multi-cloud, self-managed + managed
- Federation across hubs (post-MVP)

### H. Day-1 / day-2 operations
- Install, import, upgrade waves, troubleshoot
- GitOps drift, Pipelines, Service Mesh, HCP, OVN-K
- OADP, Migration Toolkit, autoscaling/Carpenter
- OLM operator health and remediation

### I. Security & policy
- ACS remediation; configuration drift; self-healing
- Continuous configuration refactoring proposals
- Policy-driven security remediation

### J. Observability & SLO
- Curation, SLO management, bottleneck detection
- Resource exhaustion identification

### K. Cost & capacity (strength)
- OpenShift Cost Management integration
- Right-sizing, orphaned resources, inference spend
- Best practices recommendations

### L. Trust & compliance
- Immutable audit; transparency notices
- AI regulations alignment; token reporting
- SPIFFE/SPIRE status when deployed

### M. Experience
- Console plugin (opt-in), `oc fleet`, REST API
- Agent Skills-compatible skill packs
- Non-agentic parity; Cursor-inspired iterative plan UX

### N. Deployment
- Multi-tenant hub; connected/disconnected/air-gap
- FIPS; zero-downtime patterns

---

## Requirements (template)

---

### REQ-FI-001: Fleet inventory and health lens

**Title:** Unified fleet inventory and health aggregation

**Problem:** Operators lack a single normalized view of cluster identity, version, topology, and health.

**Outcome / Success:** 100% registered clusters in inventory within 5 minutes; health rollups within SLA.

**User story:** As a **platform SRE**, I want **a fleet-wide inventory with health rollups** so that **I can prioritize incidents without per-cluster login**.

**Considerations and constraints:** Landing zone labels; HCP/edge/standard; read-only default; RBAC partitions; disconnected cache.

**Acceptance criteria:**
- Given ACM-managed clusters, when I query via UI/CLI/API, then IDs, versions, topology match.
- Given unreachable cluster, then status `Unreachable` with timestamp.
- Given RBAC limit to partition P, then only P visible on all surfaces.

**Open questions:** Federated inventory across hubs?

**Dependencies:** ACM ManagedCluster API.

**Assumptions / risks:** Stale cache in long disconnects.

---

### REQ-FI-002: Cluster Nervous System personas

**Title:** Always-on agent ensembles with world model

**Problem:** Operations are reactive; humans discover issues after customer impact.

**Outcome / Success:** ≥40% P1-class issues have Draft proposal before ticket filed (EA benchmark).

**User story:** As a **platform SRE**, I want **always-on watchdog personas** so that **anomalies trigger evidence-backed proposals automatically**.

**Considerations:** PersonaPacks opt-in per partition; default Draft state; anomaly IDs in proposals.

**Acceptance criteria:**
- Given SRE Watchdog enabled, when SLO burn detected, then Draft plan within 60s with evidence.
- Given persona disabled, when anomaly occurs, then no auto proposal.

**Dependencies:** Metrics, GitOps, ACS feeds.

**Assumptions / risks:** Alert noise → proposal fatigue; mitigate with confidence thresholds.

---

### REQ-FI-003: Constitutional trust and risk scoring

**Title:** Constitution-enforced agent actions with risk and token estimates

**Problem:** RBAC alone cannot prove agents stayed within organizational values.

**Outcome / Success:** 100% plans show risk score and token estimate; 0 constitution bypass in pen test.

**User story:** As a **compliance officer**, I want **every proposal evaluated against a declared constitution** so that **we prove agents never violated never-rules**.

**Considerations:** Destructive actions always need approval; organizational overlays can only tighten.

**Acceptance criteria:**
- Given delete prod namespace proposed, when submitted, then blocked at admission with rule citation.
- Given any plan, when displayed, then risk score and estimated token cost visible on UI/CLI/API.
- Given high risk (>70), when simulation required, then Approve disabled until simulation completes.

**Dependencies:** OPA-compatible engine; PersonaPack constitutions.

**Assumptions / risks:** Customer constitution sprawl.

---

### REQ-FI-004: Plan-first orchestration with recovery strategies

**Title:** Diagnosis-driven healing plans

**Problem:** Remediation without diagnosis linkage causes rollbacks and audit gaps.

**Outcome / Success:** ≥95% executed heal plans include recovery strategy mapped to evidence.

**User story:** As a **platform SRE**, I want **recovery strategies derived from diagnosis** so that **contain and restore precede blind remediate**.

**Considerations:** States Draft → PendingApproval → Approved → Running → terminal; SoD; simulation for high blast.

**Acceptance criteria:**
- Given troubleshoot hypothesis, when promoted to remediate, then new plan with recovery class per step.
- Given unapproved plan, when executor invoked, then denied.

**Dependencies:** Plan engine; MCP gateway.

---

### REQ-FI-005: Kill, pause, and interrupt

**Title:** Operator control over in-flight agent workflows

**Problem:** Runaway agent loops cannot be stopped safely.

**Outcome / Success:** Kill terminates session within 5s; 100% kill events audited.

**User story:** As a **platform SRE**, I want **to pause or kill any agent run** so that **I stop unsafe loops immediately**.

**Acceptance criteria:**
- Given running session, when kill issued via UI/CLI/API, then plan Cancelled and tools aborted.
- Given paused session, when resume, then continues with same IDs.

**Dependencies:** Agent observability plane.

---

### REQ-FI-006: Live agent observability

**Title:** Real-time cognition dashboard

**Problem:** Operators cannot debug agent failures without visibility into tools and token burn.

**Outcome / Success:** P0 flows visible in live dashboard; token/sec accuracy ±5%.

**User story:** As an **SRE**, I want **htop-like visibility into agent runs** so that **I debug cost and latency in real time**.

**Acceptance criteria:**
- Given in-flight run, when I watch via CLI, then tool graph and token debit stream match Console.
- Given token budget exceeded, when detected, then session stops with audited event.

**Dependencies:** WebSocket API; inference router metrics.

---

### REQ-FI-007: Memory flywheel

**Title:** Cross-run learning and playbook promotion

**Problem:** Every incident solved from scratch; no institutional memory.

**Outcome / Success:** ≥25% repeat incidents cite memory in trace (EA).

**User story:** As a **platform SRE**, I want **the system to remember what worked** so that **future proposals are smarter and proactive**.

**Acceptance criteria:**
- Given successful drift fix, when similar signature detected, then new proposal cites memory entry ID.
- Given partition opt-out, when session runs, then no cross-run retrieval.

**Dependencies:** Memory store; see `how/memory-store.md`.

---

### REQ-FI-008: Interpretability and replay

**Title:** Queryable reasoning traces and proof artifacts

**Problem:** Black-box failures unacceptable at scale and for regulators.

**Outcome / Success:** 100% executed plans have reasoning trace; compliance queries answered in export.

**User story:** As a **compliance officer**, I want **to query runs where delete was considered but not done** so that **we prove restraint**.

**Acceptance criteria:**
- Given completed run, when export includes trace, then rejected alternatives listed.
- Given verification failure, when viewed, then trace excerpt explains why.

**Dependencies:** Audit ledger; trace index.

---

### REQ-FI-009: Inference economics and model routing

**Title:** Token budgets and schedulable inference

**Problem:** Uncontrolled LLM spend and latency undermine fleet ops.

**Outcome / Success:** Token attribution ±5%; budget block before overrun.

**User story:** As a **FinOps lead**, I want **token budgets per partition** so that **inference is a managed resource**.

**Acceptance criteria:**
- Given budget exhausted, when new session starts, then 429 with retry-after.
- Given log-parse task, when routed, then efficient on-cluster model selected per policy.

**Dependencies:** Intelligent Assistant; inference router.

---

### REQ-FI-010: UI / CLI / API parity

**Title:** Surface parity for all fleet operations

**Problem:** Automation requires API; operators need UI—divergence causes defects.

**Outcome / Success:** Zero P1 parity gaps at GA.

**User story:** As an **enterprise architect**, I want **identical plan IDs on all surfaces** so that **pipelines integrate cleanly**.

**Acceptance criteria:**
- Given plan from API, when opened in UI, then state matches.
- Given kill from CLI, when Console refreshed, then run shows Cancelled.

**Dependencies:** Single state store; OpenAPI.

---

### REQ-FI-011: AI audit, transparency, tokens

**Title:** Regulatory-ready logging

**Problem:** Regulated customers cannot adopt fleet AI without provable logs.

**Outcome / Success:** 100% audit chain pass in compliance suite.

**User story:** As a **compliance officer**, I want **exportable AI and human action logs** so that **we meet transparency obligations**.

**Acceptance criteria:**
- Given first agent use, when notice accepted, then version stored.
- Given export, then includes constitution version, risk scores, token totals, trace manifest.

**Dependencies:** Immutable storage.

---

### REQ-FI-012: Cost optimization strength

**Title:** Fleet cost analysis and optimization proposals

**Problem:** Spend fragmented across clusters; no agent-led savings plans.

**Outcome / Success:** ≥10% identifiable savings in EA reviews.

**User story:** As a **FinOps lead**, I want **Cost Analyzer proposals with savings and risk** so that **I prioritize safe optimizations**.

**Acceptance criteria:**
- Given idle capacity detected, when plan generated, then dollar estimate and Carpenter/MachineSet steps included.
- Given data volume delete proposed, then `confirmDataLoss` required.

**Dependencies:** OpenShift Cost Management; metrics.

---

### REQ-FI-013: Skills and PersonaPacks (Agent Skills)

**Title:** Extensible certified skills

**Problem:** Hard-coded runbooks do not scale across versions and domains.

**Outcome / Success:** All bundled skills pass Agent Skills validation.

**User story:** As a **platform engineer**, I want **versioned skills with constitutions** so that **I extend fleet ops safely**.

**Acceptance criteria:**
- Given custom skill bundle, when constitution invalid, then install rejected.
- Given skill invocation, when trace exported, then skillId and version present.

**Dependencies:** Skill sidecars; OLM bundles.

---

### REQ-FI-014: Full day-2 coverage

**Title:** GitOps, Pipelines, Mesh, HCP, migration, backup

**Problem:** Fleet tools ignore delivery and data protection paths.

**Outcome / Success:** P0 domains have at least advisory skill at GA.

**User story:** As a **DevOps engineer**, I want **fleet correlation across GitOps and Pipelines** so that **promotion failures are fleet-visible**.

**Acceptance criteria:**
- Given PipelineRun failure, when troubleshoot runs, then TaskRun evidence cited.
- Given mesh revision skew, when plan created, then upgrade sequence documented.

**Dependencies:** OpenShift GitOps, Pipelines, Service Mesh operators.

---

### REQ-FI-015: Workload coverage

**Title:** Containers, VMs, Serverless

**Problem:** VM and Serverless invisible to container-only ops.

**Outcome / Success:** Inventory and plans declare workload type.

**User story:** As an **application owner**, I want **VM and Knative issues in fleet plans** so that **I use one toolchain**.

**Acceptance criteria:**
- Given unhealthy VMI, when troubleshoot runs, then Virt context cited.
- Given KSVC scaling issue, then concurrency settings in evidence.

**Dependencies:** Virt, Serverless operators.

---

### REQ-FI-016: Disconnected and air-gapped

**Title:** Core function without public internet

**Problem:** Regulated sites cannot use cloud-only AI.

**Outcome / Success:** Lab disconnected install pass.

**User story:** As a **regulated admin**, I want **on-cluster inference and mirrored skills** so that **agents work air-gapped**.

**Acceptance criteria:**
- Given air-gap hub, when troubleshoot runs, then no egress required.
- Given memory export/import, then bundle installs offline.

**Dependencies:** Mirrored LLM; RAG bundles.

---

### REQ-FI-017: Non-agentic coexistence

**Title:** Traditional operations remain first-class

**Problem:** Mandating AI blocks adoption.

**Outcome / Success:** 100% P0 flows work with agents disabled.

**User story:** As a **platform engineer**, I want **inventory and drift without AI** so that **I adopt incrementally**.

**Acceptance criteria:**
- Given agents disabled, when using fleet tab, then inventory and drift reports work.

---

### REQ-FI-018: Adversarial resilience

**Title:** Red-team agent ensemble

**Problem:** Agent attack surface grows with capabilities.

**Outcome / Success:** Quarterly pen test findings generate Draft hardening proposals.

**User story:** As a **security engineer**, I want **agents that probe our agents** so that **gaps are found before attackers**.

**Acceptance criteria:**
- Given adversarial persona enabled, when bypass attempt found, then Draft proposal with finding ID.
- Given bypass in prod path, when pen tested, then 0 critical unmitigated.

**Dependencies:** Adversarial PersonaPack (post-MVP GA).

---

*Backlog: federation (REQ-FI-019), meta-agent self-upgrade (REQ-FI-020), reflex contracts (REQ-FI-021).*
