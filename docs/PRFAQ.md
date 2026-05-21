# PRFAQ: Red Hat OpenShift Fleet Intelligence

**Working backwards document** | Version 0.1 | May 2026  
**Audience:** Executive leadership, product, engineering, field, legal, compliance  
**Status:** Draft for review

---

## Page 1 — Press Release (Future Dated)

**FOR IMMEDIATE RELEASE — November 2027**

### Red Hat Announces OpenShift Fleet Intelligence: Agentic Multi-Cluster Operations at Enterprise Scale

**Raleigh, NC — November 12, 2027** — Red Hat, Inc., the world's leading provider of open source solutions, today announced **Red Hat OpenShift Fleet Intelligence**, a fleet-wide, agentic operations layer for Red Hat OpenShift that unifies installation, lifecycle, security, delivery, observability, and cost optimization across hundreds of clusters—without sacrificing compliance, auditability, or human control.

Fleet Intelligence extends the OpenShift platform with an **opt-in, plan-first agent experience** that complements the OpenShift Console and Red Hat Advanced Cluster Management (ACM). Platform teams, SREs, security engineers, and application developers can describe outcomes in natural language or structured intent; the system proposes evidence-backed plans, executes only after explicit approval, and records every AI-generated and AI-performed action for regulatory transparency.

"Enterprises no longer operate a single cluster—they operate a fleet," said [Executive Name], vice president, OpenShift. "Fleet Intelligence meets operators where they work: across self-managed and managed OpenShift, connected and disconnected environments, containers and VMs and serverless workloads, with the same controls in the UI, CLI, and API."

**Key capabilities shipping in the initial release:**

- **Fleet command plane** — Register, classify, and govern OpenShift clusters across versions, topologies, and landing zones with a unified inventory and health model.
- **Agentic runbooks** — Installation, upgrade, troubleshooting, GitOps reconciliation, pipeline remediation, policy-driven security fixes, drift detection, and self-healing—with human-in-the-loop approval gates.
- **Unified developer experience** — Application delivery workflows spanning containers, OpenShift Virtualization, and OpenShift Serverless, integrated with OpenShift GitOps and OpenShift Pipelines.
- **Trust layer** — Token usage reporting, immutable audit logs, transparency notices aligned with AI regulations, and RBAC-scoped agent identities compatible with zero-trust and air-gapped deployments.
- **Operational excellence** — Observability curation, SLO management, right-sizing and capacity recommendations, continuous configuration refactoring, and cost optimization insights—scoped per tenant and per fleet partition.

Fleet Intelligence is available as an OpenShift operator and ACM hub integration for Red Hat OpenShift 4.x and later, with parity across web console extension, `oc fleet` CLI, and REST API. Early access customers include regulated financial services, public sector, and global manufacturers operating disconnected and multi-tenant cloud fleets.

Learn more at [redhat.com/openshift/fleet-intelligence].

**About Red Hat**  
Red Hat is the world's leading provider of enterprise open source software solutions.

---

## Page 2 — Customer FAQ

### What is OpenShift Fleet Intelligence?

Fleet Intelligence is Red Hat's fleet management and multi-cluster agentic operations capability for OpenShift. It provides a single place to understand fleet health, propose changes, approve executions, and audit outcomes—across cluster lifecycle, security, delivery, observability, and cost.

### How is this different from Advanced Cluster Management?

ACM remains the policy, governance, and placement backbone for multi-cluster Kubernetes. Fleet Intelligence adds an **agentic, plan-first operations layer** with natural-language and structured intent, deeper runbooks for day-2 operations, AI auditability, and UX optimized for iterative investigation—while reusing ACM placement, policies, and managed cluster credentials where deployed.

### Is AI required?

No. Every workflow supports **non-agentic** (traditional forms, wizards, YAML, and CLI) and **agentic** (propose → review → approve → execute) modes. Agentic features are **opt-in** per cluster, namespace, fleet partition, and role.

### Does it work in disconnected and air-gapped environments?

Yes. Models and knowledge indices can run on-cluster or in approved enclaves. No outbound telemetry is required for core operation. Optional Red Hat Insights integration respects disconnected mirroring and export policies.

### What platforms and workloads are supported?

- Self-managed and managed OpenShift (including Hosted Control Planes topologies)
- Multi-version fleets with supported upgrade skew policies
- Containers, OpenShift Virtualization VMs, OpenShift Serverless
- OLM-installed operators and platform add-ons (GitOps, Pipelines, Service Mesh, Advanced Cluster Security, etc.)

### How do you prevent autonomous chaos?

1. **Plans before mutations** — Agents produce diffable plans with blast-radius estimates.  
2. **Policy gates** — OPA/Gatekeeper, ACM policies, and fleet guardrails must pass before execution.  
3. **Approval workflows** — Role-based approvers, separation of duties, emergency break-glass with enhanced logging.  
4. **Rollback contracts** — Zero-downtime strategies declare rollback steps; failed steps halt and surface evidence.

### How is AI usage logged for compliance?

All prompts, retrieved context summaries, tool calls, plan revisions, approvals, denials, and executions are written to an **immutable audit stream** with retention policies, legal hold, and export for eDiscovery. Transparency notices are shown at first use and configurable per jurisdiction. Token usage is metered per user, team, cluster, and fleet partition.

### UI, CLI, and API parity?

Yes. The same operations, plans, approvals, and audit IDs are available in the OpenShift Console extension, `oc fleet` commands, and versioned REST API. No capability is UI-only.

---

## Page 3 — Internal / Stakeholder FAQ

### Why now?

Fleet scale has outpaced human attention. Operators report 40–60% of incident time spent gathering context across clusters. Peer ecosystems validated fleet control planes, inventory APIs, and agent+MCP patterns; Red Hat must deliver this **on OpenShift terms**: ACM integration, compliance-first audit, and optional disconnected AI.

### What is in scope for v1 vs later?

**v1 (MVP):** Fleet inventory, health aggregation, agentic troubleshoot + upgrade advisory, GitOps drift summary, policy violation remediation *proposals*, audit/quotas, UI/CLI/API parity for core flows.  
**Later:** Full autonomous remediation, multi-fleet analytics mesh, advanced cost chargeback, cross-region failover orchestration.

### Build vs integrate?

- **Integrate:** ACM hub, OpenShift GitOps, Pipelines, ACS, Insights, Lightspeed/Intelligent Assistant inference patterns, cluster inventory APIs.  
- **Build:** Fleet agent orchestrator, plan/approval state machine, fleet-scoped MCP tool gateway, unified audit ledger, console extension UX.

### Pricing and metering?

Token and agent-minute metering for chargeback; included entitlements for OpenShift Platform Plus SKUs under definition (TBD with finance).

### Open source?

Core APIs and agent contracts will align with upstream-friendly patterns (inventory, multicluster runtime concepts) where Red Hat participates; commercial differentiation in compliance packs, supported models, and enterprise runbooks.

### Biggest risks?

Model hallucination on remediation, approval fatigue, disconnected model size, and cross-version API drift. Mitigated by evidence attachments, simulation/dry-run, and version-aware RAG.

### Success metrics (Year 1)?

| Metric | Target |
|--------|--------|
| Mean time to remediate (MTTR) for P1 fleet incidents | −30% vs baseline |
| Clusters with drift detected before outage | +50% |
| Approved agent plans executed without rollback | ≥95% |
| Enterprise customers with audit export enabled | ≥80% of EA |
| UI/CLI/API parity defects | 0 P1 at GA |

---

## Page 4 — Problem / Solution Narrative

### The problem

Enterprise OpenShift customers operate **50–5,000+ clusters** across:

- Landing zones (dev → prod, regulated enclaves, edge)
- Mixed versions during rolling platform upgrades
- Connected SaaS, private cloud, disconnected, and air-gapped sites
- Strict compliance (SOX, HIPAA, FedRAMP, EU AI Act logging expectations)

Today, teams stitch together ACM policies, GitOps repos, pipeline runs, ACS dashboards, Service Mesh configs, HCP day-2 guides, and ad hoc scripts. **Agentic assistants** help on single clusters but lack fleet context, shared approval, audit parity, and workload coverage (VMs, serverless).

**Jobs to be done:**

| Persona | Job | Pain today |
|---------|-----|------------|
| Platform SRE | Safe fleet-wide upgrade | Version skew, change windows, rollback fear |
| Security engineer | Prove remediation | Ticket ping-pong, no fleet audit trail |
| App developer | Ship through GitOps/Tekton | Multi-cluster promotion opaque |
| FinOps / capacity | Right-size fleet | Data scattered, no agent proposals |
| Compliance officer | Prove AI did no harm | No unified AI action log |

### The solution (working backwards)

**Fleet Intelligence** = *Fleet control plane* + *Agent orchestrator* + *Trust layer* + *Experience layer*

```mermaid
flowchart TB
  subgraph Experience
    UI[Console Extension]
    CLI[oc fleet]
    API[REST API]
  end
  subgraph Control
    INV[Fleet Inventory]
    PLN[Plan Engine]
    APR[Approval]
    AUD[Audit Ledger]
  end
  subgraph Execution
    ACM[ACM Policies]
    GIT[OpenShift GitOps]
    PL[OpenShift Pipelines]
    OPS[Cluster Operators / OLM]
  end
  UI --> PLN
  CLI --> PLN
  API --> PLN
  PLN --> APR
  APR --> GIT
  APR --> ACM
  APR --> OPS
  PLN --> INV
  APR --> AUD
```

Customers achieve: **one fleet lens**, **one approval model**, **one audit story**—whether they click, script, or automate.

---

## Page 5 — Use Cases (Inspired by Fleet Operations Patterns)

### 1. Fleet installation & landing zone bootstrap

**Trigger:** New region or tenant partition.  
**Flow:** Non-agentic wizard defines topology (standard, compact, HCP, edge); optional agent proposes node sizing, network, and policy bundles from landing zone templates. Plan includes prerequisite operators (GitOps, ACS, Service Mesh). Execute via ACM placement + assisted installer hooks. **Zero-downtime** not applicable; **audit** records template version and approvers.

### 2. Rolling upgrade with evidence

**Trigger:** Platform version N→N+1 across 200 clusters.  
**Flow:** Agent analyzes compatibility, operator health, and maintenance windows; produces wave plan with canaries. Human approves wave 1. CLI `oc fleet upgrade approve --wave 1`. API streams status. Failed cluster auto-halts wave.

### 3. Troubleshooting multi-cluster incident

**Trigger:** SLO burn across three clusters.  
**Flow:** Agent gathers metrics, logs (curated), ACS alerts, GitOps sync status; proposes root cause hypothesis with citations. TROUBLESHOOTING mode allows read-only tools first; remediation plan separate approval.

### 4. GitOps drift & self-healing

**Trigger:** Configuration drift detector finds 14 clusters out of sync.  
**Flow:** Plan shows diff per cluster; policy check for auto-sync eligibility. Approved plan opens PR or triggers sync per governance.

### 5. Policy-driven security remediation

**Trigger:** ACS critical CVE on workload class spanning fleet.  
**Flow:** Agent proposes network policy, image bump, or quarantine steps ranked by risk. Separation of duties: security approves, platform executes.

### 6. Pipeline & delivery failure

**Trigger:** OpenShift Pipelines failure on promotion.  
**Flow:** Agent correlates failed tasks with cluster capacity and GitOps state; proposes fix (resource quota, retry, config patch).

### 7. Autoscaling & Carpenter right-sizing

**Trigger:** Cost optimization review.  
**Flow:** Recommendations for node pools, Carpenter provisioners, HPA/VPA, and Serverless concurrency—presented as plan with projected savings.

### 8. Observability & SLO management

**Trigger:** Error budget policy.  
**Flow:** Curated dashboards and SLO definitions promoted fleet-wide; agent detects noisy alerts and proposes tuning.

### 9. AI transparency & token governance

**Trigger:** Quarterly compliance review.  
**Flow:** Export audit bundle: prompts (redacted), tools, plans, executions, token usage by team. Transparency notice acceptance log included.

---

## Page 6 — Go-to-Market, Dependencies, and Open Questions

### Positioning statement

**For** enterprise platform teams running large OpenShift fleets,  
**who** must prove safe, compliant, efficient operations,  
**Fleet Intelligence** is an agentic fleet operations layer  
**that** unifies plan-first automation with immutable audit and UI/CLI/API parity,  
**unlike** ad hoc scripts or single-cluster assistants,  
**because** it is built on ACM governance, OpenShift-native operators, and regulatory-ready AI logging.

### Packaging

- Operator on hub cluster (ACM or dedicated management cluster)
- Console plugin (opt-in enablement)
- CLI plugin distributed via `oc` plugin mechanism
- API behind Kubernetes API aggregation or dedicated gateway with mTLS

### Key dependencies

| Dependency | Role |
|------------|------|
| Advanced Cluster Management | Placement, policies, managed cluster API |
| OpenShift Lightspeed / Intelligent Assistant | Inference patterns, MCP, quota |
| OpenShift GitOps | Drift, sync, remediation |
| OpenShift Pipelines | CI/CD correlation |
| Advanced Cluster Security | Vuln and runtime policy context |
| Cluster inventory / multicluster APIs | Normalized fleet object model |
| Insights (optional) | Telemetry and knowledge refresh |

### Open questions (leadership)

1. Default agent autonomy level at GA—propose-only vs auto-remediate for low-risk classes?  
2. Single hub vs federated hubs for sovereign/regional partitions?  
3. Which LLM deployments are supported in FIPS/disconnected—on-cluster vLLM only at MVP?  
4. SKU bundling with Platform Plus vs standalone add-on?  
5. Certification timeline for regulated sectors (FedRAMP, IRAP)?

### Approval checklist before GA

- [ ] Legal review: AI transparency notices and retention defaults  
- [ ] Security: pen test on agent tool gateway and approval bypass attempts  
- [ ] Parity test matrix: 100% P0 scenarios across UI / CLI / API  
- [ ] Disconnected install guide validated in lab  
- [ ] Zero-downtime upgrade playbooks signed by SRE field

---

*End of PRFAQ*
