# PRFAQ: Red Hat OpenShift Fleet Intelligence

**Working backwards document** | Version 0.2 | June 2026  
**Audience:** Executive leadership, product, engineering, field, legal, compliance  
**Status:** Draft for review

---

## Page 1 — Press Release (Future Dated)

**FOR IMMEDIATE RELEASE — November 2027**

### Red Hat Announces OpenShift Fleet Intelligence: The Cluster Nervous System for Agentic Fleet Operations

**Raleigh, NC — November 12, 2027** — Red Hat, Inc., the world's leading provider of open source solutions, today announced **Red Hat OpenShift Fleet Intelligence**, a fleet-wide agentic operations layer that transforms multi-cluster OpenShift management from reactive ticket response to **anticipatory, self-healing, self-optimizing, and self-tuning** operations—with **cost management and optimization as a first-class strength**.

Fleet Intelligence deploys always-on **agent ensembles**—SRE Watchdog, Security Guardian, Cost Analyzer—that maintain a live world model of fleet health and propose evidence-backed plans before humans open incidents. Every proposal carries a **risk score** and **estimated token cost**. Destructive actions require **human-in-the-loop approval**. Operators can **pause, inspect, or kill** any agent workflow in real time.

"Enterprises operate fleets, not clusters," said [Executive Name], vice president, OpenShift. "Fleet Intelligence gives the fleet reflexes—while proving every agent stayed inside declared constitutional boundaries. That is the enterprise moat for regulated industries."

**Key capabilities:**

- **Cluster Nervous System** — Always-on PersonaPacks sense, reason, and propose across installation, upgrade, troubleshooting, GitOps, Pipelines, security, autoscaling, Carpenter, Hosted Control Planes, Service Mesh, OVN-Kubernetes, OADP, Migration Toolkit for OpenShift, Developer Hub, and OpenShift Cost Management.
- **Constitutional trust** — Each persona ships a machine-readable constitution; inline policy engine enforces never-rules at admission and runtime; tamper-evident audit for every action.
- **10× agent observability** — Live cognition dashboard: reasoning steps, tool graphs, tokens per second, cost attribution, latency heatmaps; one keystroke to pause or kill.
- **Memory flywheel** — Cross-cluster institutional knowledge: what worked, certified playbooks, proactive patterns for smarter prediction and self-healing.
- **Interpretability** — Replayable reasoning traces, proof artifacts, causal debugging—answer *why*, not only *what*.
- **Inference economics** — Token budgets as fleet resources; automatic routing between capable models and efficient on-cluster inference.
- **Trust layer** — UI, CLI (`oc fleet`), and API parity; AI logging aligned with transparency regulations; workload coverage for containers, OpenShift Virtualization, and OpenShift Serverless.

Fleet Intelligence is an **opt-in** operator on the Advanced Cluster Management hub, with a complementary OpenShift Console dynamic plugin. It supports connected, disconnected, and air-gapped deployments, multi-tenant cloud hubs, zero-downtime patterns, and **Agent Skills**-compatible skill packs.

Learn more at [redhat.com/openshift/fleet-intelligence].

**About Red Hat**  
Red Hat is the world's leading provider of enterprise open source software solutions.

---

## Page 2 — Customer FAQ

### What is OpenShift Fleet Intelligence?

The **Cluster Nervous System** for OpenShift fleets: inventory, health, agentic plans, approvals, execution, audit, cost optimization, and learning—across day-1 (install, landing zones) and day-2 (upgrade, troubleshoot, remediate, optimize) operations.

### How is this different from Advanced Cluster Management?

ACM provides policy, placement, and governance. Fleet Intelligence adds **always-on agent ensembles**, plan-first remediation with **recovery strategies from diagnosis**, constitutional policy enforcement, live agent observability, memory flywheel, and cost-aware inference routing—while reusing ACM credentials, policies, and managed cluster APIs.

### Is AI required?

No. **Non-agentic** paths (forms, YAML, CLI) remain first-class. **Agentic** mode is opt-in per fleet partition.

### What about destructive actions?

**Always require human approval** (or pre-authorized audited policy contracts with separation of duties). Operators can **kill** in-flight workflows. Rollback steps are declared in plans before approval.

### Risk scores and token costs?

Every plan and proposal displays **risk score (0–100)** with factor breakdown and **estimated token cost** before approval. Token usage is reported per user, team, cluster, and partition.

### Does it work disconnected and air-gapped?

Yes. On-cluster inference, mirrored skills, offline memory bundles, and exportable audit—no mandatory public internet.

### What workloads and topologies?

Self-managed and managed OpenShift; Hosted Control Planes; standard, compact, edge; containers, VMs (OpenShift Virtualization), Serverless; multi-version fleets with skew policies; landing zones for regulated enclaves.

### Skills compatibility?

Fleet skills use the **Agent Skills** open format (`agentskills.io` compatible manifests) with Red Hat-certified PersonaPacks for upgrade, GitOps, security, cost, mesh, migration, and more.

### UI, CLI, and API parity?

Yes. Same plan IDs, approval IDs, audit events, and kill/pause controls across OpenShift Console plugin, `oc fleet`, and REST API.

### How is AI logged for compliance?

Immutable audit: prompts (redacted + hashed), tools, constitution checks, reasoning traces, approvals, executions, token debits. Transparency notices per jurisdiction. Export for eDiscovery.

---

## Page 3 — Internal / Stakeholder FAQ

### Why now?

Fleet scale exceeds human attention. Peers validated fleet control planes and agent patterns; Red Hat must deliver **OpenShift-native** agentic ops with **constitutional trust**—the regulated-enterprise moat.

### Strategic pillars

| Pillar | TLDR |
|--------|------|
| Cluster Nervous System | Always-on ensembles; anomalies trigger proposals |
| Constitutional trust | Policy-as-code per persona; prove agents stayed in bounds |
| Agent observability | Real-time cognition dashboard; pause/kill |
| Memory flywheel | Cross-cluster learning and playbooks |
| Interpretability | Replayable traces and proof artifacts |
| Inference economics | Token budgets; model routing |
| Fleet federation | Hub coordinates spoke remediation; shared patterns |
| Adversarial resilience | Red-team personas probe gaps 24/7 |
| Self-improving platform | Meta-agent proposes hub/upgrades (post-MVP) |

### v1 (MVP) vs GA vs 2028

**MVP:** Inventory, read-first troubleshoot, upgrade advisory, GitOps drift, audit/tokens/risk estimates, pause/kill, constitutional baseline, live run watch (basic), partition RBAC, disconnected profile.  
**GA:** PersonaPacks, memory flywheel, full reasoning traces, cost optimization integration, Carpenter recommendations, Service Mesh day-2 skills.  
**2028:** Federated fleet intelligence, reflex contracts, adversarial ensemble, sub-second cold start at scale, meta-agent platform self-care.

### Build vs integrate?

**Integrate:** ACM, OpenShift GitOps, Pipelines, ACS, Lightspeed/Intelligent Assistant, Cost Management, OADP, Migration Toolkit, Developer Hub, Insights (optional).  
**Build:** Persona orchestrator, constitution engine, plan/approval state machine, memory flywheel, agent observability plane, audit ledger, console plugin.

### Success metrics (Year 1)

| Metric | Target |
|--------|--------|
| MTTR fleet P1 | −30% |
| Drift detected pre-incident | +50% |
| Approved plans without rollback | ≥95% |
| Audit chain completeness | 100% sample pass |
| UI/CLI/API parity P1 defects | 0 |
| Plans with risk + token estimate shown | 100% |

### Risks?

Hallucinated remediation, approval fatigue, disconnected model footprint, federation complexity. Mitigated by constitution engine, simulation, memory of failures, adversarial testing.

---

## Page 4 — Problem / Solution Narrative

### The problem

Enterprise OpenShift customers operate **50–5,000+ clusters** across landing zones, mixed versions, connected and air-gapped sites, and strict compliance (SOX, HIPAA, FedRAMP, EU AI Act logging). Teams stitch ACM, GitOps, Pipelines, ACS, Service Mesh, HCP runbooks, Cost Management, and ad hoc scripts. Single-cluster AI helps but lacks fleet context, constitutional bounds, kill switches, learning, and cost attribution.

### Jobs to be done

| Persona | Job | Pain |
|---------|-----|------|
| Platform SRE | Self-healing fleet | Reactive tickets, no reflex |
| Security engineer | Prove remediation | No fleet AI audit trail |
| FinOps | Optimize spend | Fragmented data, no agent proposals |
| Developer | Ship via GitOps/Pipelines | Multi-cluster promotion opaque |
| Compliance officer | Prove AI boundaries | Black-box agents |

### The solution

**Fleet Intelligence** = Cluster Nervous System + Constitutional trust + Plan engine + Memory flywheel + Agent observability + Trust layer

```mermaid
flowchart TB
  subgraph Nervous["Cluster Nervous System"]
    WD[SRE Watchdog]
    SG[Security Guardian]
    CA[Cost Analyzer]
    WM[World Model]
  end
  subgraph Trust["Constitutional Trust"]
    CON[Constitution]
    POL[Policy Engine]
    AUD[Audit Ledger]
  end
  subgraph Experience
    UI[Console Plugin]
    CLI[oc fleet]
    API[REST API]
    LIVE[Live Run Dashboard]
  end
  WD --> WM
  SG --> WM
  CA --> WM
  WM --> PLN[Plan Engine]
  PLN --> CON
  CON --> POL
  POL --> APR[Approval]
  APR --> EXE[Execution]
  EXE --> MEM[Memory Flywheel]
  PLN --> LIVE
  APR --> AUD
  MEM --> WM
  UI --> PLN
  CLI --> PLN
  API --> PLN
```

Customers achieve: **fleet reflexes**, **provable trust**, **one approval model**, **learned playbooks**—via UI, CLI, or API.

---

## Page 5 — Use Cases

### 1. Landing zone bootstrap (day 1)

Agent proposes node sizing, network, policy bundles, prerequisite operators (GitOps, ACS, Service Mesh). Plan includes install checklist, risk score, token estimate. Human approves; ACM placement executes.

### 2. Rolling upgrade with recovery strategy

Agent analyzes operator health, skew, maintenance windows; proposes waves with canaries. Diagnosis links to **restore** rollback if gate fails. Kill halts wave; audit captures reasoning trace.

### 3. Multi-cluster troubleshoot

SRE Watchdog detects SLO burn; gathers metrics, logs, GitOps sync, ACS context. Hypothesis plan with evidence; optional remediation plan with **contain → remediate** strategy. Memory cites prior similar incident.

### 4. GitOps drift self-healing

Drift across 14 clusters; agent proposes PR bundle ranked by risk. Constitution blocks direct prod sync without approval. Successful merge feeds playbook memory.

### 5. ACS security remediation

Critical CVE fleet-wide; Security Guardian ranks mitigations (image bump, quarantine, network policy). Security approves; platform executes. Adversarial persona validated no bypass.

### 6. Pipeline promotion failure

OpenShift Pipelines failure correlated with quota and GitOps state; Developer Hub context optional. Fix proposal via PR; token cost shown.

### 7. Cost optimization (strength)

Cost Analyzer identifies idle nodes, oversized Serverless concurrency, orphaned PVCs; OpenShift Cost Management data enriches savings estimate. FinOps approves Carpenter/MachineSet adjustment plan.

### 8. HCP + Service Mesh day-2

Sequence control plane upgrade before node pools; mesh revision skew flagged. Plan simulation required (high risk).

### 9. OADP / Migration Toolkit

Backup validation failure or migration wave blocker → advisory plan with dependency ordering.

### 10. Observability curation

Noisy alerts; agent proposes SLO/recording rule tuning promoted via GitOps.

### 11. Live agent intervention

Operator watches cognition dashboard; pauses run to inspect tool graph; kills run after repeated tool failures.

### 12. Compliance export

Quarterly bundle: traces, constitution versions, risk scores, token totals, transparency acceptances.

---

## Page 6 — Go-to-Market, Dependencies, Open Questions

### Positioning

**For** regulated enterprises running large OpenShift fleets,  
**who** need self-healing and cost optimization with proof,  
**Fleet Intelligence** is the Cluster Nervous System  
**that** senses, proposes, and learns with constitutional trust,  
**unlike** ad hoc scripts or unbounded agents,  
**because** it is OpenShift-native, opt-in, and audit-complete.

### Packaging

- OLM operator on ACM hub
- Console dynamic plugin (opt-in)
- `oc fleet` CLI plugin
- REST API (`fleet.openshift.io/v1alpha1`)
- PersonaPack and Skill bundles (Agent Skills format)

### Dependencies

Advanced Cluster Management · OpenShift GitOps · OpenShift Pipelines · Advanced Cluster Security · OpenShift Lightspeed / Intelligent Assistant · OpenShift Cost Management · OpenShift Console · Migration Toolkit for OpenShift · OADP · Developer Hub (optional correlation)

### Open questions

1. Default persona enablement at GA—watchdog only vs full ensemble?  
2. Federated hubs: read mesh before write coordination?  
3. Reflex contracts: which actions qualify without per-incident approval?  
4. Memory sharing across partitions: default deny?  
5. SKU: Platform Plus inclusion vs add-on?

### GA checklist

- [ ] Legal: transparency notices and retention defaults  
- [ ] Security: pen test + adversarial PersonaPack run  
- [ ] Parity: P0 matrix UI/CLI/API  
- [ ] Disconnected lab sign-off  
- [ ] Constitution templates for regulated landing zones  
- [ ] Kill/pause/load test on 500-cluster partition

---

*End of PRFAQ*
