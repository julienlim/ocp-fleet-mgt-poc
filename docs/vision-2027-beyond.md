# OpenShift Fleet Intelligence — Vision 2027 and Beyond

**Document type:** Strategic product vision (beyond MVP and GA)  
**Version:** 0.1 | **Status:** Draft  
**Audience:** Product, engineering, field, executive stakeholders  
**Related:** [PRFAQ.md](PRFAQ.md) · [requirements.md](requirements.md) · [requirements-mvp.md](requirements-mvp.md) · [tenets.md](tenets.md) · [phased-roadmap.md](phased-roadmap.md)

---

## Executive summary

The [MVP and GA scope](requirements-mvp.md) establishes **Fleet Intelligence** as an opt-in fleet command layer: inventory, plan → approve → execute, audit, GitOps drift, upgrade advisory, and UI/CLI/API parity on the ACM hub. That is the **control plane** enterprises need in 2027.

This document describes the **next horizon**: making clusters disappear behind **intent**, **simulation**, and **reflex**—while preserving [product tenets](tenets.md) (human sovereignty, parity, compliance-first, OpenShift-native).

**The shift:**

| Era | Mental model | Primary surface |
|-----|--------------|-----------------|
| Today | Cluster-centric | OpenShift Console per cluster + ACM for inventory |
| Fleet Intelligence (GA) | Fleet-centric, plan-first | Console plugin + `oc fleet` + API on hub |
| Vision 2027+ | Intent-centric, simulate-first | IDE / Pipelines / API; Console for approvers and auditors |

---

## Where the current POC ends

The [ocp-fleet-mgt-poc](https://github.com/julienlim/ocp-fleet-mgt-poc) repository already defines:

- Fleet inventory, health aggregation, partitions, RBAC
- Agentic troubleshoot (read-first), upgrade waves (advisory → approved execution)
- GitOps drift summary and governed remediation plans
- ACS-informed security remediation **proposals**
- Immutable audit, token metering, transparency notices
- Console convergence strategy (plugin, progressive disclosure, plan-centric UX)
- Explicit **post-MVP** deferrals: federated multi-hub writes, unattended auto-remediation, full install automation, advanced FinOps chargeback, Carpenter auto-apply, BYOK multi-vendor LLM

**Vision 2027+** does not replace that spine—it **compresses time-to-safe-action** and **removes cluster selection from the developer path**.

---

## Strategic themes (three lenses)

The following themes synthesize “first principles” product pressure: delete unnecessary ops toil, compose boring fleet primitives, and hide complexity from creators.

### Theme A — Simulate before you mutate (digital twin)

**Problem:** Fleet-wide upgrades and remediations fail when blast radius is guessed from dashboards, not validated against realistic topology and policy.

**Vision:** Every mutation plan runs against a **Fleet Digital Twin** of the target partition before approval:

- Twin is continuously reconciled from ACM inventory, GitOps desired state, ClusterVersion/operator health, and representative metrics/traffic shape
- Upgrade waves, ACS mitigations, and quota changes are **Monte Carlo / dry-run experiments** on the twin with SLO regression probability
- Execution is blocked or rewritten when simulation exceeds policy thresholds

**OpenShift-native inputs:** ManagedCluster API, Application/ApplicationSet status, ClusterVersion, OLM ClusterServiceVersion health, optional metrics via platform monitoring.

**Ops pattern change:** Canary clusters remain valuable; **simulation gates** replace “hope and 5-cluster canary” as the primary safety mechanism.

---

### Theme B — Intent and primitives, not more YAML repos (fleet compiler)

**Problem:** Developers and platform teams maintain parallel repos (GitOps, ACM policies, quotas, SLOs, pipelines) with no single “what we want” artifact.

**Vision:** **`FleetDesiredState`** (or equivalent intent CRD/API) declares outcomes:

```yaml
apiVersion: fleet.openshift.io/v1alpha1
kind: FleetDesiredState
metadata:
  name: payment-api-prod-eu
spec:
  partition: prod-eu
  workload:
  intent: "payment-api meets p99<200ms, SOX tier, max $X/month"
  constraints:
    complianceTier: sox
    maxMonthlyCostUSD: 12000
```

Fleet Intelligence **compiles** intent into GitOps commits, ACM policies, quota/SLO objects, and maintenance windows—each step still materializes as a **Plan** with evidence and approval.

**Developer pattern change:** Promotion is **intent version bump** (`1.4 → 1.5`), not manual ApplicationSet wave choreography.

**Platform pattern change:** Landing zones export **intent templates** per compliance tier; clusters are allocated, not chosen.

---

### Theme C — Reflex, replay, and invisible fleet (immune system + ambient UX)

**Problem:** Plan-first workflows add latency for incidents that demand sub-minute response; developers still context-switch across Console, ACM, and CI.

**Vision (two halves):**

1. **Fleet reflex policies** — Pre-authorized, audited **contracts** for sub-minute actions: GitOps rollback to last good revision, ACS quarantine, upgrade wave halt, node drain. No human in the loop; **full immutable audit** and strict policy bounds (extends [Tenet 1](tenets.md) via explicit contracts, not default autonomy).

2. **Ambient fleet for creators** — Primary UX is **IDE + OpenShift Pipelines + Git**: failed runs return Plan diffs inline; approvers use Console or API. **Temporal replay** synchronizes metrics, GitOps revision, ACS events, and rollouts at T−Δ across the fleet for narrative root-cause analysis.

**Ops pattern change:** P1 becomes **reflex contain → post-incident Plan**; bridge calls shrink.

**Developer pattern change:** Multi-cluster promotion is one gesture (“ship to prod”); Fleet Intelligence expands to cluster sets with a single human-readable summary.

---

## Capability catalog (beyond GA)

| ID | Capability | Summary | Depends on |
|----|------------|---------|------------|
| V27-01 | Fleet Digital Twin | Partition-scoped simulation environment for plans | Inventory, GitOps, metrics |
| V27-02 | Simulate-before-approve gate | Block or rewrite plans when twin SLO regression > threshold | V27-01 |
| V27-03 | FleetDesiredState / intent API | Outcome-oriented declarations compiled to platform objects | Plan engine, GitOps, ACM |
| V27-04 | Reflex policy contracts | Sub-minute auto-actions within audited bounds | Audit ledger, ACS, GitOps |
| V27-05 | Pipelines-first Plan delivery | Plans as Tekton results / PR comments | API parity, GitOps |
| V27-06 | Temporal fleet replay | Time-aligned incident reconstruction | Audit, metrics, GitOps history |
| V27-07 | Federated hub read mesh | Regional write sovereignty; global read correlation | Multi-hub inventory (post-MVP) |
| V27-08 | Plan marketplace / flywheel | Certified and private plan templates from fleet outcomes | Audit analytics (opt-in) |
| V27-09 | Cluster manufacturing line | Landing-zone intent → validated cluster lifecycle | Assisted install, HCP, ACM |
| V27-10 | Capacity slice API | Developers request slices, not cluster names | Carpenter, HCP, partitions |
| V27-11 | Carbon / energy optimization | Joules-per-transaction fleet recommendations | Metrics, Virt, Serverless |
| V27-12 | Plan artifacts (export) | PDF/markdown/OCI bundles for executives and regulators | Audit export |

---

## Architecture sketch (2027 target state)

```mermaid
flowchart TB
  subgraph Surfaces["Creator & operator surfaces"]
    IDE[IDE / Git]
    PL[OpenShift Pipelines]
    UI[Console Fleet plugin]
    CLI[oc fleet]
  end

  subgraph Core["Fleet Intelligence core"]
    INT[Intent compiler]
    TWN[Digital twin]
    PLN[Plan engine]
    REF[Reflex executor]
    AUD[Audit ledger]
  end

  subgraph OCP["OpenShift platform"]
    ACM[ACM]
    GIT[GitOps]
    ACS[ACS]
    OPS[Operators / OLM]
  end

  IDE --> INT
  PL --> PLN
  UI --> PLN
  CLI --> PLN
  INT --> TWN
  PLN --> TWN
  TWN -->|simulate| PLN
  PLN --> AUD
  REF --> AUD
  PLN --> GIT
  PLN --> ACM
  PLN --> OPS
  REF --> GIT
  REF --> ACS
```

---

## How operational patterns transform

| Pattern today | Vision 2027+ |
|---------------|--------------|
| Alert → login per cluster → gather context | Alert → reflex contain → twin-validated Plan for durable fix |
| Upgrade: manual wave spreadsheets | Upgrade: simulated waves with automatic halt + audit |
| Drift: discover per cluster in GitOps UI | Drift: fleet report → single approved PR/sync plan |
| Security: ticket ping-pong across teams | Security: ACS → ranked plan → SoD approve → execute |
| Compliance: scrape logs after the fact | Compliance: Plan artifact + chained audit export |
| Developer: pick cluster + namespace | Developer: declare intent; partition allocates capacity |

---

## How developer patterns transform

| Pattern today | Vision 2027+ |
|---------------|--------------|
| `kubectl` / Console per cluster | Git push → Pipeline → Plan in MR → merge |
| ApplicationSet copy-paste per env | Intent promotion across partitions |
| “Which cluster is prod-eu?” | Partition + slice; cluster is implementation detail |
| Runbooks in wikis | Certified Plan templates + private marketplace |
| AI chat on single cluster | AI as **compiler** with citations, twin validation, same audit IDs |

---

## Alignment with product tenets

| Tenet | Vision expression |
|-------|-------------------|
| Human sovereignty | Reflex only via **pre-authorized contracts**; all other mutations remain plan-approved |
| UI / CLI / API parity | Intent and replay APIs match Console; Pipelines emits same plan IDs |
| Compliance is a feature | Twin runs, reflex actions, and intent compilations are audit events |
| OpenShift-native | Compile to GitOps/ACM/ACS—not bespoke orchestrators |

---

## Risks and mitigations

| Risk | Mitigation |
|------|------------|
| Twin drift from reality | Continuous reconciliation; mandatory freshness SLA; fail closed |
| Reflex causes collateral damage | Narrow contracts; automatic halt; enhanced audit tier |
| Intent compiler wrong | Human-readable diff; policy pre-check; simulation gate |
| Federation complexity | Read mesh before write federation; sovereign hubs first |
| Approval fatigue (unchanged) | Reflex for containment; simulation reduces bad approvals |

---

## Success measures (24 months post-GA)

| Measure | Target |
|---------|--------|
| Production mutations with prior twin simulation | ≥80% |
| P1 incidents with reflex containment <5 min | ≥70% |
| Developer promotions via intent/Pipelines (no Console) | ≥50% of app teams |
| Upgrade wave rollback rate | ≤3% (vs baseline) |
| Plan template reuse (marketplace/private) | ≥40% of executed plans |

---

## Open questions

1. Twin fidelity: full API emulation vs sampled critical paths only?  
2. Minimum reflex set at launch: GitOps rollback only, or include ACS quarantine?  
3. Intent API governance: who owns compilation errors—platform or app team?  
4. Red Hat certified plan marketplace vs customer-only?  
5. Regulatory acceptance of reflex actions without per-incident human approval?

---

## References

- [phased-roadmap.md](phased-roadmap.md) — Release train from single-cluster to this vision  
- [fleet-intelligence-convergence-strategy.md](../ocp-fleet-ui-concepts/fleet-intelligence-convergence-strategy.md) — Console convergence phases  
- [ui-workflows.md](ui-workflows.md) — Plan-first UX patterns  

---

*End of vision document*
