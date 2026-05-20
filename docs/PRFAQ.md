# PRFAQ: Red Hat OpenShift Multi-Cluster Agentic Workflows

**Working name:** Fleet Agent  
**Document type:** Press Release + Frequently Asked Questions (Amazon PRFAQ style)  
**Target length:** ~3 pages  
**Status:** Draft — working backwards from customer outcomes

---

## PRESS RELEASE

### Red Hat Announces Multi-Cluster Agentic Workflows for OpenShift, Giving Platform Teams a Governed Path from Intent to Fleet-Wide Action

**Seattle — May 20, 2026** — Red Hat today announced **Red Hat OpenShift Multi-Cluster Agentic Workflows**, an opt-in capability that extends how platform and site reliability engineering teams operate fleets of OpenShift clusters. Fleet Agent complements the existing OpenShift Console and Red Hat Advanced Cluster Management (ACM) experiences by adding an agent-first layer: AI-generated **plans** and **proposals** that operators review, approve, and execute across self-managed and managed clusters, multiple OpenShift versions, and every supported topology—including Hosted Control Planes (HCP).

Fleet Agent is built for the reality of modern OpenShift estates: heterogeneous versions, mixed deployment models, landing-zone-driven governance, and day-2 operations that span installation, upgrade, troubleshooting, GitOps, CI/CD pipelines, security posture, autoscaling, and cluster lifecycle. Instead of replacing established UIs or automation, Fleet Agent **orchestrates** them—surfacing fleet-wide context, proposing remediation and change plans grounded in Red Hat product knowledge and live cluster signals, and routing approved actions through the same RBAC, policy, and audit paths operators already trust.

"Platform teams told us they don't need another dashboard—they need a way to turn fleet complexity into **reviewable, repeatable workflows**," said a Red Hat OpenShift product leader. "Fleet Agent meets operators where they already work: Console for single-cluster depth, ACM for policy and placement, and now an optional agentic layer when the question is 'what should we do across the fleet, and is it safe?'"

Key capabilities shipping in the initial release include:

- **Fleet context plane** — Unified inventory of clusters, versions, topology labels, landing-zone membership, and attached OLM operator health across the hub and managed clusters.
- **Agentic workflow modes** — *Advise* (read-only analysis and plans), *Propose* (generated change sets with diffs and blast-radius estimates), and *Execute* (approved actions via integrated controllers and APIs), all strictly opt-in per fleet and per persona.
- **Operational playbooks** — Pre-built agent skills for install/upgrade readiness, upgrade path validation, incident triage, GitOps drift, pipeline failures, security policy violations, autoscaling anomalies, and HCP-specific lifecycle checks.
- **Governed execution** — Human-in-the-loop approval, policy gates aligned with ACM governance, full audit transcripts, and automatic fallback to non-agentic Console and ACM flows.

Fleet Agent integrates with **OpenShift Lightspeed** (Red Hat OpenShift Intelligent Assistant) for natural-language interaction and with ACM for placement, policy, and observability. It supports disconnected and regulated environments, FIPS-enabled clusters, and multi-cloud OpenShift deployments without requiring operators to change their existing GitOps or pipeline tooling.

Red Hat OpenShift Multi-Cluster Agentic Workflows will be available as a Technology Preview for OpenShift platform and ACM subscribers. Pricing and packaging will align with existing OpenShift platform entitlements.

---

## EXTERNAL FAQ

### 1. What is Fleet Agent?

Fleet Agent is an **optional**, agent-first multi-cluster operations layer for Red Hat OpenShift. It helps teams understand fleet-wide state, generate actionable plans, and—when explicitly enabled—execute approved changes through governed automation. It does not replace the OpenShift Console or ACM.

### 2. Who is this for?

- **Platform engineering / fleet SRE** — Fleet health, upgrades, landing-zone compliance, lifecycle automation.  
- **Application platform teams** — GitOps, pipelines, autoscaling across clusters.  
- **Security and compliance** — Policy drift, vulnerability posture, audit evidence.  
- **Support and operations** — Faster triage with evidence-backed investigation plans.

### 3. How is this different from ACM or the OpenShift Console?

| Concern | OpenShift Console | ACM | Fleet Agent |
|--------|-------------------|-----|-------------|
| Primary scope | Single cluster | Multi-cluster policy, apps, governance | Multi-cluster **agentic workflows** |
| Interaction | UI + YAML | Policies, placements, observability | **Plans & proposals** + optional execution |
| AI | Cluster assistant (Lightspeed) | — | Fleet-wide agentic orchestration (opt-in) |
| Change model | Direct edit / apply | Policy & GitOps driven | **Propose → approve → execute** |

Fleet Agent **deep-links** into Console and ACM for drill-down; it does not fork their data models.

### 4. Is AI required? Can we use this without agents?

Yes. **Non-agentic** fleet views (inventory, health matrices, runbook links, manual workflows) work with agents disabled. Agentic features require explicit enablement at the hub fleet level and per user role.

### 5. What OpenShift deployments are supported?

- Self-managed and managed OpenShift (including ROSA and Azure Red Hat OpenShift)  
- Single-cluster, standard multi-cluster, and Hosted Control Planes topologies  
- Multiple concurrent OpenShift versions in one fleet (with version-aware guidance)  
- Optional OLM operators surfaced in fleet inventory and workflow context  
- Disconnected / air-gapped with on-cluster or customer-managed inference

### 6. How do upgrades and installs work?

Fleet Agent provides **readiness assessments** and **generated upgrade plans** per cluster and per fleet wave, including pre-checks (operators, storage, networking, HCP control-plane health), compatible target versions, and suggested maintenance windows. Execution routes through existing install/upgrade mechanisms (ACM policies, Agent-based Installer flows, or documented manual procedures)—never silent cluster mutation.

### 7. What about security and compliance?

All agent proposals pass **policy evaluation** (ACM configuration policies, compliance operators, and customer-defined gates). Security workflows include image assurance, network policy drift, admission violations, and exportable evidence for audits. Sensitive data is redacted before LLM prompts; execution requires RBAC no broader than the operator's existing permissions.

### 8. How does GitOps (OpenShift GitOps) and Tekton fit in?

Fleet Agent detects **drift** and **pipeline failures** across managed clusters, proposes sync or rollback plans, and links to the authoritative GitOps Application or PipelineRun in Console. It does not become the Git source of truth.

### 9. What is a "landing zone" in this product?

A **landing zone** is a logical fleet partition (environment, business unit, regulatory boundary) with inherited defaults: allowed versions, mandatory operators, network baselines, and policy sets. Agentic workflows scope plans and blast-radius to a landing zone unless the operator expands scope.

### 10. How do we get started?

1. Enable Fleet Agent on the ACM hub (Technology Preview).  
2. Register clusters and label landing zones.  
3. Choose default mode: **Advise only**.  
4. Connect Lightspeed inference (if using natural language).  
5. Pilot one workflow (e.g., fleet upgrade readiness) before enabling Propose or Execute.

---

## INTERNAL FAQ

### 1. Why are we building this now?

Customers operating 10–500+ OpenShift clusters report **coordination cost** as the bottleneck—not lack of UIs. Agentic workflows, when governed, compress time-to-diagnosis and time-to-safe-change. Competitor fleet platforms validate demand; our differentiation is **native OpenShift + ACM + Lightspeed integration** and support for the full Red Hat portfolio topology matrix.

### 2. What is the north-star customer quote?

*"Show me what's wrong across my fleet, tell me what you'd do, let me approve it, and prove it in audit—without learning a new product for every task."*

### 3. What are the three release phases?

| Phase | Scope | Success metric |
|-------|--------|----------------|
| **TP1 — Advise** | Inventory, health, NL plans, Console/ACM deep links | 50% faster MTTR on pilot fleets |
| **TP2 — Propose** | Diffs, blast-radius, policy pre-check, wave planning | 30% reduction in failed upgrade attempts |
| **TP3 — Execute** | Approved automation via ACM/GitOps/operators | 80% operator satisfaction on governed execution |

### 4. What components do we build vs. integrate?

| Build | Integrate (do not duplicate) |
|-------|------------------------------|
| Fleet workflow engine & plan schema | ACM hub registration & policies |
| Agent orchestration & approval UX | OpenShift Console plugins & resources |
| Fleet inventory aggregation API | OpenShift Lightspeed query/MCP |
| Transcript & audit store | OpenShift GitOps, Pipelines, OLM |
| Landing-zone & version matrix | Existing install/upgrade tooling |

### 5. What are the top technical risks?

1. **Version skew** — Incorrect advice across mixed versions → mandatory version tagging on every plan step.  
2. **Over-automation** — Execute mode bypassing change control → default Advise; Execute behind feature gate + ACM policy.  
3. **Token/cost blowout** on large fleets → scoped context (landing zone, cluster subset), summarization, caching.  
4. **HCP blast radius** — Control-plane operations need isolated skills and stricter approval tiers.

### 6. How does this relate to OpenShift Lightspeed?

Lightspeed remains the **per-cluster intelligent assistant**. Fleet Agent consumes Lightspeed APIs/MCP on hub and spokes for cluster-local evidence, and adds **fleet orchestration**, **wave planning**, and **cross-cluster correlation**. One brand family; distinct scopes.

### 7. What KPIs define success?

- Mean time to fleet-wide incident understanding (target: −40% vs. baseline)  
- Upgrade readiness assessment coverage (% clusters with automated pre-check)  
- Proposal acceptance rate and rollback rate  
- Policy gate block rate (should be non-zero—proves governance works)  
- Opt-in adoption (% fleets with agentic mode enabled)

### 8. What is explicitly out of scope for v1?

- Replacing ACM application delivery or governance UX  
- Becoming a multi-cluster ingress or networking SDN controller  
- Unapproved autonomous remediation in production landing zones  
- Non-OpenShift Kubernetes management

### 9. Packaging and entitlement?

Technology Preview bundled with OpenShift platform + ACM entitlements. Agentic inference may consume Lightspeed quota; disconnected customers use on-cluster models per Lightspeed deployment models.

### 10. Open questions for leadership

1. Single console entry point (ACM plugin vs. standalone Fleet Agent UI) for TP?  
2. Minimum OpenShift/ACM versions for TP1?  
3. Certification path for regulated industries (transcript retention, data residency)?

---

*End of PRFAQ*
