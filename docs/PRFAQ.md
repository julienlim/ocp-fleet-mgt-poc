# PRFAQ: Red Hat OpenShift Fleet Intelligence

**Working backwards document** | Target release narrative: OpenShift 4.20+ fleet capabilities  
**Authors:** OpenShift Fleet & Multi-cluster Product | **Status:** Draft for review  
**Companion docs:** [REQUIREMENTS.md](REQUIREMENTS.md) | [TENETS.md](TENETS.md) | [UI-WORKFLOWS.md](UI-WORKFLOWS.md)

---

## Press Release (Future-Dated)

**FOR IMMEDIATE RELEASE — Red Hat Announces OpenShift Fleet Intelligence for Agentic Multi-Cluster Operations**

**Raleigh, NC — [Future Date]** — Red Hat, Inc., the world's leading provider of open source solutions, today announced **Red Hat OpenShift Fleet Intelligence**, an opt-in, agent-first fleet management experience that helps platform, security, and application teams operate hundreds of OpenShift clusters with the same rigor they apply to a single cluster—across connected, disconnected, and air-gapped environments.

Fleet Intelligence complements the existing OpenShift Console and Red Hat Advanced Cluster Management (ACM) experiences. It introduces **propose → review → approve → execute** workflows powered by Red Hat OpenShift Intelligent Assistant (formerly OpenShift Lightspeed), with full audit trails, token usage reporting, and regulatory-aligned AI transparency notices.

"Enterprise customers told us fleet operations cannot be a chat box on top of a dashboard," said [Executive Name], vice president, OpenShift. "They need governed automation for installation, upgrade, troubleshooting, GitOps, pipelines, security posture, autoscaling, Hosted Control Planes, Service Mesh, configuration drift, right-sizing, and cost optimization—without sacrificing zero-downtime deploys or compliance in multi-tenant cloud estates."

Key capabilities shipping in the initial release include:

- **Fleet-wide agent workspace** with scoped plans across self-managed and managed OpenShift, multiple versions, and all supported topologies including Hosted Control Planes and landing-zone-aligned estates.
- **Lifecycle operations** for install, upgrade, scale, and decommission with canary and wave strategies and rollback proposals.
- **Day-2 operations** spanning Argo CD (OpenShift GitOps), Tekton (OpenShift Pipelines), security policy remediation, autoscaling and capacity (including Carpenter-class node provisioning patterns), and OpenShift Service Mesh health.
- **Continuous governance** with configuration drift detection, best-practice and right-sizing recommendations, and cost optimization insights tied to measurable outcomes.
- **AI operations compliance** with immutable audit logs, explainable action transcripts, token metering, and jurisdiction-aware transparency notices.

Fleet Intelligence is available as an optional capability for Red Hat OpenShift Platform Plus and ACM subscribers. It requires explicit tenant-level enablement and integrates with existing RBAC, OAuth, and policy engines.

---

## External FAQ (Customer-Facing)

### 1. What is OpenShift Fleet Intelligence?

OpenShift Fleet Intelligence is an **opt-in**, **agent-first** multi-cluster experience for Red Hat OpenShift. It helps teams propose, validate, and execute fleet-wide changes—installation, upgrades, troubleshooting, GitOps sync health, pipeline remediation, security fixes, autoscaling, mesh operations, drift correction, and optimization—while preserving human approval and enterprise audit requirements.

It does **not** replace OpenShift Console or ACM. It adds a governed agent layer that reads fleet context and produces actionable plans customers approve before execution.

### 2. Who is this for?

| Persona | Primary value |
|---------|----------------|
| **Platform / SRE** | Fleet lifecycle, upgrades, capacity, HCP operations, zero-downtime waves |
| **Security / compliance** | Policy drift, CVE remediation proposals, audit-ready AI action logs |
| **Application / DevOps** | GitOps and Tekton health across clusters, deployment promotion |
| **FinOps / IT leadership** | Cost and right-sizing recommendations with fleet-level rollups |
| **Regulated enterprise** | AI transparency notices, data residency controls, disconnected/air-gap |

### 3. How is this different from asking OpenShift Intelligent Assistant a question?

Intelligent Assistant answers product and cluster questions. Fleet Intelligence **orchestrates multi-cluster plans** with:

- Explicit **fleet scope** (clusters, versions, labels, landing zones, environments)
- **Structured proposals** (diffs, blast radius, prerequisites, rollback)
- **Approval workflows** integrated with ACM policies and Kubernetes RBAC
- **Execution runbooks** that respect maintenance windows and zero-downtime constraints
- **Fleet audit ledger** distinct from single-cluster chat transcripts

### 4. Is AI required to use fleet management features?

No. Every capability supports **non-agentic** operation through familiar ACM and Console flows. Agentic mode is opt-in per tenant, per team, and per workflow class (e.g., "propose only" vs "execute after approval").

### 5. What topologies and deployment models are supported?

- Self-managed and managed Red Hat OpenShift clusters
- Multi-version fleets (N, N-1 supported concurrently with version-aware RAG and APIs)
- Hosted Control Planes, standard, and compact topologies
- Connected, disconnected, and air-gapped (with local model endpoints via Intelligent Assistant BYO-LLM patterns)
- Multi-tenant cloud with strict compliance partitions
- Landing zone patterns (account/OU/subscription segmentation, policy baselines, shared services hubs)

### 6. How do you support zero-downtime deploys?

Fleet Intelligence models changes as **waves** with health gates: pre-flight checks, canary clusters, synthetic and SLO-based promotion criteria, and automatic halt proposals when error budgets or compliance checks fail. Agents **propose** wave plans; controllers **enforce** gates; humans **approve** promotion.

### 7. What about AI regulations, logging, and transparency?

Fleet Intelligence implements:

- **Transparency notices** at enablement and before first agent execution per jurisdiction template
- **Purpose limitation** flags per workflow (troubleshooting vs optimization vs cost)
- **Immutable audit records** for every model invocation, tool call, and executed change
- **Token usage reports** per user, team, cluster, and fleet partition
- **PII/secret redaction** before model egress (aligned with Intelligent Assistant query filters)
- **Retention policies** configurable per compliance tier

### 8. How does this work in air-gapped environments?

All agent inference, RAG indexes, and MCP tool gateways can run **entirely within the customer boundary**. No outbound calls are required when local LLM endpoints and on-cluster MCP servers are configured. Token accounting and audit logs remain on-cluster or in customer-managed object stores.

### 9. What Red Hat products does it integrate with?

- Red Hat OpenShift (core platform and OLM operators)
- Red Hat Advanced Cluster Management
- OpenShift GitOps, OpenShift Pipelines, OpenShift Service Mesh
- OpenShift Intelligent Assistant (Lightspeed service and operator)
- Red Hat Advanced Cluster Security (StackRox)
- Red Hat Insights (where enabled)
- Submariner and multicluster networking assets as exposed via ACM

### 10. How do I get started?

1. Enable Fleet Intelligence at the **management hub** (ACM or dedicated fleet control plane).
2. Register clusters and assign **landing zone** and **environment** labels.
3. Choose **agent policy**: disabled, propose-only, or approve-to-execute.
4. Connect MCP tool servers for read-only discovery, then expand to approved mutation tools.
5. Run the **Fleet Health onboarding** workflow to baseline drift, security, and cost posture.

---

## Internal FAQ (Stakeholder-Facing)

### 1. Why are we building this now?

Fleet scale has outpaced UI-only operations. Customers operating 50–5,000 clusters report:

- **Toil** on repetitive upgrade and drift remediation tasks
- **Fragmented tooling** between Console, ACM, GitOps, pipelines, and security
- **Audit gaps** when engineers use ad-hoc AI tools outside governed channels
- **Regulatory pressure** for AI transparency in critical infrastructure

Working backwards from enterprise PRs: customers want **governed autonomy**, not uncontrolled autonomy.

### 2. What is the problem statement?

| Pain | Evidence pattern |
|------|------------------|
| Slow, risky fleet upgrades | Manual wave planning in spreadsheets; uneven rollback readiness |
| Drift and policy debt | ACM policies report violations; remediation is cluster-by-cluster |
| Ops silos | GitOps, mesh, HCP, and node autoscaling viewed in separate consoles |
| Unmetered AI usage | Shadow AI assistants with no token or action audit trail |
| Compliance exposure | AI-generated changes without attributable approval chain |

### 3. What is the solution in one sentence?

**A fleet-scoped, opt-in agent control plane that turns multi-cluster intent into reviewed plans and measurable executions—compatible with all OpenShift topologies and deployment constraints.**

### 4. What are we explicitly NOT building in v1?

- Fully autonomous execution without human or policy approval (v1 is **human-in-the-loop** or **policy-gated** only)
- Replacement of ACM placement, governance, or Submariner networking
- A new GitOps engine (we orchestrate **OpenShift GitOps** health and remediation proposals)
- Cross-cloud non-OpenShift cluster management

### 5. How does this relate to ACM and Console?

| Surface | Role |
|---------|------|
| **OpenShift Console** | Single-cluster depth, developer workflows, operator UIs |
| **ACM** | Policy, placement, observability aggregation, cluster import |
| **Fleet Intelligence** | Agent workspace, cross-cluster plans, audit/token plane, optimization narratives |

Integration pattern: **deep links** and **shared context objects** (cluster ID, policy violation ID, ApplicationSet name) rather than forked data models.

### 6. What is the business model?

- Platform Plus / ACM entitlement uplift (TBD pricing committee)
- Optional **AI operations pack**: token quotas, advanced optimization agents, regulated-industry compliance templates
- Services attach: landing zone + fleet agent enablement workshops

### 7. What are the top risks?

| Risk | Mitigation |
|------|------------|
| Agent executes destructive change | Two-person approval option; blast-radius caps; dry-run mandatory |
| Model hallucination on version skew | Version-scoped RAG; tool calls require live API confirmation |
| Air-gap model quality | Certified local model profiles; fallback to non-agentic runbooks |
| ACM API rate limits | Bounded concurrency; queue per hub; backoff in execution controller |
| Regulatory change | Jurisdiction template packs; legal review gate before enablement strings ship |

### 8. What does success look like at 12 months?

See [REQUIREMENTS.md](REQUIREMENTS.md#success-metrics). North stars:

- ≥40% of fleet upgrade windows planned via Fleet Intelligence proposals
- ≥30% reduction in mean time to remediate critical policy drift (cohort benchmark)
- 100% attributable audit trail for executed agent actions in regulated accounts
- ≥25% improvement in fleet-wide resource utilization index (rightsizing adoption)

### 9. What is the phased delivery plan?

| Phase | Theme | Highlights |
|-------|-------|------------|
| **P0 — Foundation** | Hub, scope, audit | Fleet registry, agent policies, token/audit API, transparency notices |
| **P1 — Observe & propose** | Read-only agents | Drift, security, cost, right-sizing **proposals** only |
| **P2 — Governed execute** | Approved automation | Upgrade waves, GitOps/Tekton remediation, autoscaling changes |
| **P3 — Optimize & predict** | Closed loop | Predictive capacity, maintenance forecasting, SLO-aware planning |

### 10. What dependencies must land first?

- Intelligent Assistant fleet-scoped MCP servers (read cluster + ACM APIs)
- ACM **FleetAgentConfig** CRD (name TBD) for policy and enablement
- Console plugin shell for embedded agent panel (optional; standalone UI also ships)
- Insights correlation IDs for upgrade risk (optional)

---

## Appendix A: Customer Narrative (Hypothetical Quote)

> "We run OpenShift across three regions, two disconnected enclaves, and four versions during migration. Fleet Intelligence gave us one place to **see** drift, **propose** fixes, and **prove** who approved what—without bypassing our change board. The agent didn't replace our SREs; it removed the spreadsheet."  
> — Director of Platform Engineering, global financial services customer

---

## Appendix B: Competitive Positioning (Internal Only)

We win on **integrated OpenShift depth** (HCP, Service Mesh, OLM operators, Carpenter-class autoscaling, GitOps, pipelines) plus **enterprise-grade AI governance** competitors treat as an afterthought. Fleet Intelligence is the only agentic fleet layer native to the Red Hat OpenShift control plane and ACM hub.

---

## Appendix C: Glossary

| Term | Definition |
|------|------------|
| **Fleet hub** | Management cluster hosting ACM and Fleet Intelligence control plane |
| **Proposal** | Immutable agent-generated plan awaiting human or policy approval |
| **Wave** | Ordered subset of clusters receiving the same change with health gates |
| **Landing zone** | Segmented environment baseline (network, IAM, policy, logging) |
| **Agent policy** | Tenant configuration: off / propose-only / approve-to-execute |
| **Audit ledger** | Append-only record of AI and human actions with correlation IDs |

---

*End of PRFAQ — approximately six pages at standard formatting.*
