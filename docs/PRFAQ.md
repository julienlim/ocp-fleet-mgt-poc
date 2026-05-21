# PRFAQ: Red Hat OpenShift Fleet Intelligence for Agentic Multi-Cluster Operations

**Working name:** Red Hat OpenShift Fleet Intelligence (OFI)  
**Document type:** Press Release + Frequently Asked Questions (Amazon PR/FAQ style)  
**Status:** Draft for product discovery  
**Audience:** Executive sponsors, product, engineering, field, and regulated enterprise buyers

---

## Press Release

### Red Hat Announces OpenShift Fleet Intelligence to Operate Agentic Workflows Across the Entire Cluster Estate

**Raleigh, NC — [Future GA date]** — Red Hat today announced **Red Hat OpenShift Fleet Intelligence**, an opt-in, enterprise-grade capability that extends Red Hat OpenShift, Red Hat Advanced Cluster Management (RHACM), and Red Hat OpenShift Lightspeed with **fleet-scoped, policy-governed agentic operations**. Fleet Intelligence helps platform teams install, upgrade, troubleshoot, secure, and scale workloads consistently across self-managed and managed OpenShift clusters, Hosted Control Planes topologies, disconnected and connected environments, and strict compliance regimes—without replacing existing consoles or GitOps workflows.

Organizations running dozens to thousands of OpenShift clusters face the same operational gravity: version skew, policy drift, slow incident correlation, and change risk that compounds with every new cluster. Fleet Intelligence addresses this by introducing a **fleet control plane for agentic work**: AI-generated **plans and proposals** that are always human-approvable, auditable, and bounded by customer policy—executed against live fleet inventory, RHACM placement rules, OpenShift GitOps applications, OpenShift Pipelines runs, and operator lifecycle state.

"Platform engineering is no longer a single-cluster craft—it is a supply chain," said **[Platform executive name]**, **[title]**, **[customer organization]**. "We need the same rigor for cluster lifecycle, security posture, and application delivery across regions and tenants that we already expect in CI/CD. Fleet Intelligence gives us a governed path from observation to approved change across our entire OpenShift footprint."

Fleet Intelligence is **complementary and opt-in**. Operators continue to use the OpenShift Console for cluster-local tasks and RHACM for fleet governance, placement, and policy. When enabled, Fleet Intelligence surfaces **incident-oriented troubleshooting**, **upgrade readiness**, **security and compliance remediation proposals**, **GitOps and pipeline coordination**, and **landing-zone alignment checks**—all scoped to the clusters and namespaces a user is permitted to touch.

Key capabilities shipping at launch include:

- **Fleet inventory and health fabric** unified across RHACM-managed and stand-alone clusters, with version, topology, connectivity, and compliance labels.
- **Agentic plan mode** for multi-step operations (install, upgrade, scale, remediate) with explicit approval gates, rollback guidance, and change windows.
- **Operational playbooks** for Hosted Control Planes, OpenShift Service Mesh, autoscaling, cluster lifecycle, and top Day-2 concerns—grounded in OpenShift documentation and live telemetry.
- **Policy-as-code enforcement** so no agent action violates customer guardrails (regions, data residency, maintenance windows, SOX/HIPAA/PCI profiles).
- **Zero-downtime change patterns** for application and platform rollouts, coordinated with OpenShift GitOps and OpenShift Pipelines.
- **Disconnected and air-gapped** operation with on-cluster inference and local RAG corpora; no dependency on public internet for plan generation when so configured.

Fleet Intelligence will be available as part of the Red Hat OpenShift platform portfolio for enterprise subscriptions. Early access begins **[date]** for select multi-cluster customers.

---

## The Customer Problem

Enterprise platform teams operating OpenShift at scale report recurring pain:

1. **Fragmented context** — An alert, support case, or compliance finding on one cluster cannot be correlated with fleet-wide version skew, recent upgrades, or GitOps drift without manual tab switching and runbooks.
2. **Change fear at scale** — Upgrades, security remediations, and autoscaling changes that are safe on one cluster are risky when multiplied across regions, tenants, and HCP footprints.
3. **Regulatory burden** — Financial services, healthcare, and public sector require immutable audit trails, segregation of duties, and proof that automation did not bypass change control.
4. **Topology complexity** — Self-managed vs managed OpenShift, HCP vs traditional control planes, and multi-tenant cloud landing zones each impose different constraints; generic assistants lack placement and policy awareness.
5. **Operator and platform sprawl** — OLM-managed operators, OpenShift GitOps, OpenShift Pipelines, Service Mesh, and security tooling each have distinct APIs; troubleshooting spans multiple UIs and CLIs.

Customers want **speed without surrendering control**: assistance that proposes, explains, and simulates—but does not silently mutate production.

---

## External FAQ (Customer-Facing)

### What is Red Hat OpenShift Fleet Intelligence?

Fleet Intelligence is an **opt-in** Red Hat OpenShift capability that adds **fleet-scoped, policy-governed agentic assistance** for multi-cluster installation, upgrade, troubleshooting, security, GitOps, pipelines, autoscaling, and lifecycle operations. It produces **plans and proposals** for human approval; it does not replace RHACM, the OpenShift Console, or your existing change-management process.

### How is this different from Red Hat OpenShift Lightspeed?

OpenShift Lightspeed (Intelligent Assistant) excels at **cluster-local** Q&A and troubleshooting. Fleet Intelligence extends that model to **fleet scope**: correlated incidents, placement-aware changes, batch upgrade readiness, and cross-cluster GitOps/pipeline coordination—while reusing Lightspeed patterns for RAG, MCP tools, approval, and audit.

### Do I have to use the AI features?

No. Fleet Intelligence includes **non-agentic** fleet dashboards, inventory, and guided workflows. Agentic features require explicit enablement per fleet, cluster, or persona.

### Which deployment environments are supported?

- Multi-tenant cloud landing zones (shared and dedicated)
- Connected, disconnected, and air-gapped
- Strict compliance (SOX, HIPAA, PCI-DSS, FedRAMP-oriented controls)
- Zero-downtime deployment patterns for platform and workloads

### Which OpenShift topologies are supported?

All supported OpenShift topologies: self-managed and managed (ROSA, OSD), traditional and Hosted Control Planes, single- and multi-network, and multi-version fleets during supported skew windows.

### Does Fleet Intelligence replace RHACM or the OpenShift Console?

**No.** It complements them. RHACM remains the source of truth for fleet governance, policies, and placement. The OpenShift Console remains the primary cluster-local UX. Fleet Intelligence adds an **agent-first plan layer** and fleet-scoped operational workflows where customers opt in.

### How are changes actually executed?

Approved plans generate **actionable artifacts**: RHACM policies or placements, OpenShift GitOps Application/Set changes, OpenShift Pipelines TaskRuns, or documented manual steps—never silent execution unless the customer configures fully automated stages within policy bounds.

### How do you support zero-downtime requirements?

Plans include **canary, surge, and rollback** steps; maintenance window checks; PodDisruptionBudget and availability guardrails; and coordination with GitOps sync waves and pipeline gates.

### What about security and compliance?

Integration with Red Hat Advanced Cluster Security for Kubernetes risk signals; policy-as-code validation before approval; full audit logs; data redaction; and optional on-prem inference for air-gapped sites.

### Who is this for?

- **Platform SRE / fleet operators** — upgrades, lifecycle, capacity
- **Application platform teams** — GitOps, pipelines, mesh, autoscaling
- **Security and compliance officers** — evidence, remediation proposals
- **Managed service providers** — multi-tenant operations with strong isolation

### How is success measured for my organization?

Customers typically track: mean time to remediate fleet incidents (MTTR), upgrade completion within policy windows, policy drift reduction, percentage of changes executed via approved plans, and audit finding closure time.

---

## Internal FAQ (Amazon-Style Working Backwards)

### 1. Why now?

Multi-cluster OpenShift adoption has crossed from "pilot" to "production supply chain." RHACM, Hosted Control Planes, and OpenShift GitOps matured the **control plane**; customers now need a **decision plane** that turns fleet signals into safe, explainable actions. Competitor-adjacent patterns (fleet consoles, AI SRE, multi-cluster runtimes) validate demand; Red Hat's differentiation is **OpenShift-native depth + enterprise policy + optional agents**.

### 2. What is the single most important customer outcome in year one?

**Reduce fleet-wide incident resolution and upgrade planning time by 50%** for enrolled customers, without increasing change-related Sev-1 incidents.

### 3. What is explicitly out of scope for v1?

- Replacing RHACM policy engine or GitOps controllers
- Unattended production mutation without approval (except pre-declared low-risk automations)
- Non-OpenShift cluster management
- Custom LLM training on customer production data

### 4. What are the three release phases?

| Phase | Theme | Deliverables |
|-------|--------|--------------|
| **TP1 — Observe & Propose** | Fleet fabric + read-only agents | Inventory, health correlation, upgrade readiness reports, troubleshooting plans |
| **TP2 — Governed Execute** | Approved change integration | RHACM/GitOps/Pipeline execution hooks, maintenance windows, rollback |
| **TP3 — Autonomous within policy** | Bounded automation | Auto-remediation for allow-listed classes; continuous compliance reconciliation |

### 5. What is the business model?

Bundled OpenShift platform entitlement with metered optional **Fleet Intelligence Agent Hours** for managed inference; included baseline for disconnected on-cluster inference.

### 6. What are the top technical risks?

| Risk | Mitigation |
|------|------------|
| Agent proposes unsafe fleet-wide change | Policy engine + blast-radius limits + dry-run simulation |
| Multi-version API skew | Capability matrix per cluster version; feature gates |
| Air-gapped model quality | Version-scoped RAG bundles; optional customer model endpoints |
| Audit failure in regulated accounts | Immutable event store; SOD roles; export to SIEM |
| UX fragmentation | Single Fleet Intelligence entry in Console + RHACM deep links |

### 7. What dependencies on other Red Hat teams?

RHACM (inventory, placement, policies), OpenShift GitOps, OpenShift Pipelines, Advanced Cluster Security, OpenShift Lightspeed, Hosted Control Planes, Service Mesh, insights/telemetry (optional), and documentation/RAG pipelines.

### 8. How does this align with Landing Zone concepts?

Landing zones define **account/tenant structure, network, identity, and policy baselines**. Fleet Intelligence reads landing-zone metadata (labels, policySets, managedClusterSets) and scores drift, proposing remediations that respect zone boundaries.

### 9. What does "agentic" mean in our vocabulary?

An **agent** is a bounded orchestration loop (observe → hypothesize → plan → simulate → request approval → execute staged actions → verify) operating under **skills** and **MCP tools** with iteration caps—analogous to Lightspeed TROUBLESHOOTING mode at fleet scope.

### 10. What metrics define product success (internal)?

- **Adoption:** % fleets with Fleet Intelligence enabled; weekly active operators
- **Efficacy:** plan acceptance rate; mean steps per resolved incident; upgrade wave success rate
- **Safety:** incidents attributed to Fleet Intelligence actions (target: near zero Sev-1)
- **NPS:** platform team score for fleet operations UX

### 11. What will customers say in the press quote?

"We cut cross-cluster war rooms from hours to minutes because the platform proposed a ranked plan with evidence—and our change board approved it with confidence."

### 12. What is the elevator pitch for field?

"RHACM tells you what’s wrong across clusters; Fleet Intelligence tells you **what to do next**, safely, with OpenShift-native execution paths."

---

## Appendix: Narrative Scenarios (Working Backwards)

### Scenario A — Fleet-wide upgrade readiness

A financial services customer runs 120 OpenShift clusters on three versions. Fleet Intelligence correlates **ClusterVersion**, operator health, PDB violations, and GitOps sync status, then proposes a **wave plan** aligned to RHACM placement and maintenance windows—with rollback triggers per wave.

### Scenario B — Multi-cluster troubleshooting

An application team sees elevated 5xx across three regions. Fleet Intelligence correlates **Service Mesh** telemetry, recent **Pipeline** deployments, and **ACS** network policies, producing a **TROUBLESHOOTING plan** with cluster-scoped evidence and a single approval to apply a GitOps revert on affected clusters only.

### Scenario C — Air-gapped compliance remediation

A defense customer receives a compliance scan failure. Fleet Intelligence (on-cluster inference) proposes **namespace-scoped** remediation via RHACM policy, generates evidence pack for auditors, and never exfiltrates workload data.

### 13. What is the Total Addressable Market signal?

Every RHACM customer with **≥10 managed clusters** is in-scope. Field estimates **[X]%** of enterprise OpenShift ARR includes multi-cluster expansion in the next 24 months. Fleet Intelligence increases platform stickiness by making RHACM + OpenShift the **decision plane**, not just the registration plane.

### 14. How do we win regulated enterprises?

- **Deny-by-default** agent execution
- **Immutable audit** with hash-chain option
- **On-cluster inference** for air-gapped
- **Segregation of duties** in RBAC templates
- **Evidence packs** exportable for QSA/auditor review
- **No training** on customer production data

### 15. How does Fleet Intelligence treat non-agentic users?

Power users who reject AI still gain: fleet heatmaps, drift reports, manual plan templates, webhook-driven incidents, and GitOps fleet matrices. Agentic features are gated behind a separate admin toggle with acknowledgement text suitable for legal review.

### 16. What is the competitive moat (without naming vendors)?

1. **Depth** — HCP, Service Mesh, OLM operators, and OpenShift-specific upgrade graphs
2. **Governance** — RHACM policy + ACS + compliance packs as first-class inputs to every plan
3. **Execution path** — plans compile to RHACM/GitOps/Pipelines artifacts customers already operate
4. **Optional intelligence** — same UX works with agents off; competitors often AI-only
5. **Red Hat portfolio** — single support stream across OpenShift, RHACM, ACS, GitOps

### 17. What are the launch partners and success criteria for TP1?

**Design partners:** 3–5 customers with ≥50 clusters, at least one each in finance, public sector, and disconnected edge.

**TP1 exit criteria:**
- Fleet fabric for 500+ clusters with <2m sync lag
- 10 documented troubleshooting plans accepted in production war rooms
- Upgrade readiness report adopted by 2 design partners for real maintenance windows
- Zero unapproved mutations in pen-test and red-team exercise

### 18. What could kill the project?

- Agent proposes destructive cross-zone change → mitigated by policy + blast radius
- Regulatory ban on AI in production operations → mitigated by non-agentic parity
- Fragmented UX rejection → mitigated by Console + RHACM integration, not new silo
- Model hallucination in air-gap → mitigated by RAG + simulation + human approval

### 19. How do pricing and packaging work?

Included: fleet fabric, observe mode, manual templates, audit (baseline retention).

Metered optional: agent hours / token quota for cloud inference.

Enterprise add-on: regulated profile pack, extended audit retention, SIEM connectors, 24×7 plan review support.

### 20. What is the 3-year vision?

**Year 1:** Propose safely (TP1–TP2)  
**Year 2:** Bounded auto-remediation for allow-listed classes (TP3)  
**Year 3:** Continuous compliance reconciliation and predictive fleet capacity—still policy-governed, still explainable

---

## Appendix B: Glossary

| Term | Definition |
|------|------------|
| **Fleet fabric** | Unified inventory + health + drift layer |
| **Plan** | Governed multi-step proposal with evidence and rollback |
| **Landing zone** | Governance boundary: ClusterSet + policy + labels |
| **Blast radius** | Count of clusters/namespaces/resources affected |
| **Wave** | Ordered group of clusters for upgrade or promotion |
| **Skill** | Domain-specific agent prompt + tool bundle |
| **Adapter** | Execution bridge to RHACM, GitOps, or Pipelines |

---

## Appendix C: Document Map

| Artifact | Path |
|----------|------|
| Requirements | `docs/REQUIREMENTS.md` |
| Tenets | `docs/TENETS.md` |
| UI Workflows | `docs/UI-WORKFLOWS.md` |
| Behavioral specs | `.ai/spec/what/` |
| Architecture specs | `.ai/spec/how/` |

---

*End of PRFAQ (~6 pages printed)*
