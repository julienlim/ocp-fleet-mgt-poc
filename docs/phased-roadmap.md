# OpenShift Fleet Intelligence — Phased Roadmap

**Document type:** Release train roadmap  
**Version:** 0.1 | **Status:** Draft  
**Cadence:** **3 releases per calendar year** (`.R1`, `.R2`, `.R3`)  
**Related:** [vision-2027-beyond.md](vision-2027-beyond.md) · [requirements-mvp.md](requirements-mvp.md) · [PRFAQ.md](PRFAQ.md)

---

## How to read this roadmap

| Phase | Era | User mental model |
|-------|-----|-------------------|
| **0** | Single-cluster OpenShift | “My cluster” — Console, `oc`, GitOps per cluster |
| **1** | Fleet visibility | “My fleet” — inventory, health, drift, audit |
| **2** | Fleet Intelligence (GA) | “My approved plans” — agentic assist, waves, compliance |
| **3** | Converged experience | “One Console” — fleet + cluster seamless pivot |
| **4** | Vision 2027 | “My intent” — simulate, reflex, Pipelines-first |
| **5** | Beyond | “Fleet factory” — manufacturing line, flywheel, federation writes |

Each release lists **primary outcomes**, **representative deliverables**, and **pattern shifts** for platform SREs and application developers.

**Legend:** ✅ customer-facing · 🔧 platform/internal · 📋 doc/compliance

---

## Phase 0 — Single-cluster baseline (pre–Fleet Intelligence)

*Starting point: what enterprises run today before hub install.*

| Capability | Typical tools |
|------------|---------------|
| Workload management | OpenShift Console, `oc`, Helm/Kustomize |
| GitOps (optional) | OpenShift GitOps per cluster or hub |
| Multi-cluster (optional) | ACM — inventory, policies, placement |
| AI assist (optional) | Lightspeed / cluster-local assistant |

**Limitations that motivate Phase 1+:** No fleet-scoped plans, no unified AI audit chain, no cross-cluster troubleshoot in one approval flow.

---

## 2026 — Phase 1: Fleet foundation (MVP track)

*Goal: Prove fleet lens + plan/approve/audit + parity in pilot partitions.*

### 2026.R1 — Hub bootstrap & fleet lens

**Target:** Platform teams register a hub and see managed clusters in one place.

| Deliverable | Type |
|-------------|------|
| Fleet Intelligence operator on ACM hub (opt-in CR) | ✅ |
| Fleet inventory: version, connectivity, critical alert counts | ✅ |
| `oc fleet list` + `GET .../v1alpha1/clusters` | ✅ |
| Console Fleet tab (inventory only, agents off) | ✅ |
| Partitions + RBAC (`fleet-admin`, `fleet-viewer`, …) | ✅ |
| Connected install guide | 📋 |

**Ops shift:** Stop logging into N clusters for inventory.  
**Dev shift:** Minimal — fleet is platform-owned.

---

### 2026.R2 — Trust layer & read-first agents

**Target:** Regulated pilots can enable agents with exportable audit.

| Deliverable | Type |
|-------------|------|
| Plan → approve → execute state machine (low-risk writes: GitOps PR) | ✅ |
| Agentic troubleshoot (read-only tool profile) | ✅ |
| Audit ledger + transparency notice + token metering | ✅ |
| GitOps drift summary (fleet-wide report) | ✅ |
| ACS context in plans (read integration) | ✅ |
| P0 UI / CLI / API parity contract tests | 🔧 |

**Ops shift:** Incidents produce **plan IDs** with evidence, not chat logs.  
**Dev shift:** Drift visible fleet-wide; remediation via approved plan.

---

### 2026.R3 — Upgrade advisory & disconnected pilot

**Target:** Complete MVP exit criteria; EA ready for wave execution.

| Deliverable | Type |
|-------------|------|
| Upgrade wave **advisory** plans with canary grouping | ✅ |
| Approved wave execution hook (wave 1 scope per MVP) | ✅ |
| Disconnected install + on-cluster LLM (single profile) | ✅ |
| Non-agentic paths for inventory, drift, audit export | ✅ |
| Security review: tool gateway default read-only | 🔧 |
| MVP release notes + known limitations | 📋 |

**Ops shift:** Fleet upgrades planned as waves with halt semantics.  
**Dev shift:** Unchanged for core delivery; platform owns upgrade waves.

**Phase 1 exit criteria:** ≥10 EA clusters; ≥1 plan→approve→execute per EA; audit checklist pass; 0 P1 incidents from MVP.

---

## 2027 — Phase 2: Fleet Intelligence GA + Phase 3 start (convergence)

*Goal: GA in PRFAQ window; begin Console convergence and first vision pillars.*

### 2027.R1 — Fleet Intelligence GA

**Target:** Generally available fleet command layer (opt-in).

| Deliverable | Type |
|-------------|------|
| GA operator + console plugin + `oc fleet` 1.0 | ✅ |
| REST API `v1` stable for P0 resources (plans, clusters, audit) | ✅ |
| Upgrade execution across waves with SLO halt | ✅ |
| Security remediation plans (ACS ranked proposals) | ✅ |
| FinOps **advisory** recommendations (Carpenter/HPA/VPA) | ✅ |
| Virt + Serverless inventory in fleet troubleshoot | ✅ |
| Legal/compliance packs (retention profiles, export bundles) | 📋 |

**Ops shift:** Fleet Intelligence is production control plane for pilots expanding to prod partitions.  
**Dev shift:** Contextual “Fleet action” from Console workloads (read/troubleshoot).

**GA metrics (Year 1):** MTTR −30%; ≥95% approved plans without rollback; ≥80% EA with audit export.

---

### 2027.R2 — Console convergence (Level 1–2)

**Target:** One navigation model; fleet features are Console plugin, not a separate app.

| Deliverable | Type |
|-------------|------|
| `FleetContextProvider` + plugin SDK hooks (`useFleetContext`) | 🔧 |
| Unified `/fleet/:partition/*` routes + breadcrumbs | ✅ |
| Cluster pivot: fleet row → single-cluster Console | ✅ |
| Contextual “Ask fleet” on workloads (scoped plans) | ✅ |
| Plan inbox UX (approver SoD, blast radius card) | ✅ |
| Manual wave builder (non-agentic) | ✅ |

**Ops shift:** ACM + Fleet in one tab strip; reduced context switching.  
**Dev shift:** Same Plan card from Deployment view and Fleet tab.

---

### 2027.R3 — Simulation & Pipelines bridge (vision kickoff)

**Target:** First **simulate-before-approve** and **CI-native** plans.

| Deliverable | Type |
|-------------|------|
| Digital twin **alpha** (partition-scoped, upgrade + quota scenarios) | ✅ |
| Simulate gate on upgrade plans (policy: block if regression > X%) | ✅ |
| OpenShift Pipelines task: emit plan ID + diff in pipeline log | ✅ |
| Plan artifact export (PDF/markdown for compliance) | ✅ |
| Reflex policy CRD **preview** (GitOps rollback + wave halt only) | ✅ |
| Temporal replay **alpha** (single workload, 3 clusters) | ✅ |

**Ops shift:** Upgrade approvers see simulation report attached to plan.  
**Dev shift:** Pipeline failures link to fleet plan, not wiki runbooks.

---

## 2028 — Phase 4: Vision 2027 core

*Goal: Intent, reflex production, federated read, manufacturing line beta.*

### 2028.R1 — Intent compiler & reflex GA

| Deliverable | Type |
|-------------|------|
| `FleetDesiredState` API **beta** (compile to GitOps + ACM) | ✅ |
| Intent → Plan diff review in Console and API | ✅ |
| Reflex policies GA (rollback, halt, quarantine contracts) | ✅ |
| Enhanced reflex audit tier + break-glass override | ✅ |
| Private plan template library per organization | ✅ |

**Ops shift:** Reflex contains P1; humans approve durable fixes via Plan.  
**Dev shift:** Teams promote `spec.intent.version`, not scattered YAML.

---

### 2028.R2 — Federated read mesh & developer ambient fleet

| Deliverable | Type |
|-------------|------|
| Multi-hub **read federation** (regional hubs, global health) | ✅ |
| Cryptographic audit chain across hubs (export) | ✅ |
| IDE/MR integration: plan approval from GitHub/GitLab checks | ✅ |
| “Ship to prod” gesture (multi-cluster promotion summary) | ✅ |
| Digital twin **GA** (drift + ACS + upgrade scenarios) | ✅ |
| Capacity **slice** API beta (partition allocates cluster) | ✅ |

**Ops shift:** EU/US sovereign hubs with correlated incidents.  
**Dev shift:** Default delivery path is git + pipeline; Console optional.

---

### 2028.R3 — Cluster manufacturing & flywheel

| Deliverable | Type |
|-------------|------|
| Landing-zone intent → cluster birth pipeline **beta** | ✅ |
| HCP + standard topology templates in manufacturing line | ✅ |
| Post-birth twin quarantine (24h validation) | ✅ |
| Opt-in anonymized plan outcome flywheel (wave sizing hints) | ✅ |
| Carbon/energy fleet recommendations | ✅ |
| Service Mesh fleet agent (lifecycle plans) | ✅ |

**Ops shift:** New region = manufacturing order, not ticket queue.  
**Dev shift:** Request slice; platform returns partition binding.

---

## 2029 — Phase 5: Beyond vision

*Goal: Autonomous fleet factory within policy; global scale.*

### 2029.R1 — Autonomous waves under twin governance

| Deliverable | Type |
|-------------|------|
| Auto-execute low-risk plans when twin + policy pass (dev partitions) | ✅ |
| Continuous twin reconciliation SLA | 🔧 |
| Full install + decommission in manufacturing line GA | ✅ |
| Red Hat certified plan marketplace (curated templates) | ✅ |

**Ops shift:** Nonprod partitions self-heal; prod remains approval-gated.  
**Dev shift:** Certified templates for standard promotions.

---

### 2029.R2 — Federation writes & advanced FinOps

| Deliverable | Type |
|-------------|------|
| Federated placement writes (policy-bound cross-hub) | ✅ |
| Chargeback integration (token + infra cost per partition) | ✅ |
| BYOK multi-vendor LLM profiles (connected) | ✅ |
| Cross-fleet analytics mesh (opt-in telemetry) | ✅ |

**Ops shift:** Global fleet with regional mutation sovereignty.  
**Dev shift:** Cost caps enforced at intent compile time.

---

### 2029.R3 — Fleet immune system at scale

| Deliverable | Type |
|-------------|------|
| ML-assisted reflex tuning within contract bounds | ✅ |
| Predictive drift prevention (pre-sync plans) | ✅ |
| Zero-UI partition ops scorecards for two-pizza teams | ✅ |
| Continuous config refactoring auto-apply (governed) | ✅ |

**Ops shift:** Fleet ops becomes exception management.  
**Dev shift:** Intent violations caught pre-merge in CI.

---

## 2030+ — Horizon (illustrative)

| Theme | Direction |
|-------|-----------|
| Edge fleet autonomy | Reflex + twin at disconnected edge hubs without hub round-trip |
| Regulatory AI packs | Jurisdiction-specific compiler + audit profiles per industry |
| Hardware-aware scheduling | Fleet-wide accelerator / GPU pool optimization plans |
| Partner ecosystem | ISV operators publish certified intent modules |

---

## Release train overview (Gantt-style)

```mermaid
gantt
    title Fleet Intelligence release train (3/year)
    dateFormat YYYY-MM
    axisFormat %Y-%m

    section Phase0
    Single-cluster baseline           :done, p0, 2025-01, 2026-03

    section Phase1_2026
    R1 Hub bootstrap                  :p1r1, 2026-01, 2026-04
    R2 Trust and read agents          :p1r2, 2026-04, 2026-08
    R3 MVP complete                   :p1r3, 2026-08, 2026-12

    section Phase2_2027
    R1 GA                             :p2r1, 2027-01, 2027-04
    R2 Console convergence            :p2r2, 2027-04, 2027-08
    R3 Simulation and Pipelines       :p2r3, 2027-08, 2027-12

    section Phase4_2028
    R1 Intent and reflex GA           :p4r1, 2028-01, 2028-04
    R2 Federated read and ambient     :p4r2, 2028-04, 2028-08
    R3 Manufacturing and flywheel     :p4r3, 2028-08, 2028-12

    section Phase5_2029
    R1 Autonomous waves               :p5r1, 2029-01, 2029-04
    R2 Federation writes FinOps       :p5r2, 2029-04, 2029-08
    R3 Immune system at scale         :p5r3, 2029-08, 2029-12
```

---

## Mapping: MVP requirements → releases

| MVP req | Release |
|---------|---------|
| MVP-001 Hub operator | 2026.R1 |
| MVP-002 Inventory | 2026.R1 |
| MVP-003 Troubleshoot | 2026.R2 |
| MVP-004 Upgrade advisory | 2026.R3 |
| MVP-005 GitOps drift | 2026.R2 |
| MVP-006 Audit / tokens | 2026.R2 |
| MVP-007 Parity | 2026.R2–R3 |
| MVP-008 Console plugin | 2026.R1–R2 |
| MVP-009 Disconnected | 2026.R3 |
| MVP-010 Partitions / RBAC | 2026.R1 |

---

## Mapping: Vision 2027 capabilities → releases

| Vision ID | Capability | Target release |
|-----------|------------|----------------|
| V27-01 | Digital twin | Alpha 2027.R3 · GA 2028.R2 |
| V27-02 | Simulate-before-approve | 2027.R3 |
| V27-03 | FleetDesiredState | Beta 2028.R1 |
| V27-04 | Reflex policies | Preview 2027.R3 · GA 2028.R1 |
| V27-05 | Pipelines-first plans | 2027.R3 · expand 2028.R2 |
| V27-06 | Temporal replay | Alpha 2027.R3 · expand 2028.R2 |
| V27-07 | Federated read mesh | 2028.R2 |
| V27-08 | Plan marketplace | Private 2028.R1 · certified 2029.R1 |
| V27-09 | Manufacturing line | Beta 2028.R3 · GA 2029.R1 |
| V27-10 | Capacity slice API | Beta 2028.R2 |
| V27-11 | Carbon optimization | 2028.R3 |
| V27-12 | Plan artifacts | 2027.R3 |

---

## Dependencies (constant across phases)

| Dependency | Phases |
|------------|--------|
| Advanced Cluster Management | 1–5 |
| OpenShift GitOps | 1–5 |
| OpenShift Pipelines | 3–5 |
| Advanced Cluster Security | 2–5 |
| OpenShift Console dynamic plugins | 2–5 |
| Lightspeed / Intelligent Assistant | 1–5 |
| Cluster monitoring / logging | 1–5 |

---

## Investment guidance by persona

| Persona | Phase 1 (2026) | Phase 2–3 (2027) | Phase 4–5 (2028–29) |
|---------|----------------|------------------|---------------------|
| Platform SRE | Pilot partitions, audit | GA waves, convergence | Twin, reflex, manufacturing |
| Security | Audit export, read agents | SoD plans, ACS remediate | Reflex contracts, federation audit |
| App developer | — | Contextual fleet actions | Intent, Pipelines-first, slices |
| Compliance | Transparency, export | Plan artifacts | Chained federation export |
| FinOps | — | Advisory savings | Chargeback, carbon |

---

## Document maintenance

- Reconcile quarterly with [requirements.md](requirements.md) backlog (REQ-FI-013+).  
- Update release IDs when train dates slip; keep capability IDs stable.  
- Link field enablement guides per `2026.R3`, `2027.R1`, `2028.R1`.

---

*End of roadmap*
