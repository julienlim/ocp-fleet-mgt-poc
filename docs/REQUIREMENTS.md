# Requirements: Red Hat OpenShift Fleet Intelligence

**Version:** 0.1 (draft)  
**Scope:** Multi-cluster fleet management with opt-in agentic workflows

---

## Goal (Why)

Enterprise OpenShift customers operate **large, heterogeneous fleets** (multi-version, multi-topology, regulated, connected and disconnected). Today, fleet operations are fragmented across RHACM, cluster consoles, GitOps, pipelines, security tools, and runbooks—slowing incident response, upgrades, and compliance closure.

We are building Fleet Intelligence to provide a **unified, policy-governed fleet operations layer** that:

1. Correlates signals across clusters and operators
2. Produces **explainable plans and proposals** (agentic, opt-in)
3. Integrates with existing Red Hat execution paths (RHACM, OpenShift GitOps, OpenShift Pipelines)
4. Supports **landing-zone-aware**, zero-downtime, compliance-heavy environments

---

## Target Users

| Persona | Needs |
|---------|--------|
| **Fleet platform engineer / SRE** | Lifecycle, upgrades, capacity, HCP operations |
| **Application platform lead** | GitOps, pipelines, mesh, autoscaling |
| **Security & compliance officer** | Evidence, drift detection, approved remediation |
| **MSP / multi-tenant operator** | Strong isolation, per-tenant policy, audit |
| **Enterprise architect (regulated)** | SOX/HIPAA/PCI/FedRAMP-aligned controls, SOD, data residency |

**Enterprise regulatory requirement:** All agentic actions must be **opt-in, approvable, auditable, and deny-by-default** outside declared policy. Non-agentic fleet views must remain fully usable without AI enablement.

---

## Desired State

1. **Single fleet operational picture** — inventory, version, health, compliance, and topology (self-managed, managed, HCP) across the estate
2. **Plan-first agentic UX** — AI generates ranked plans with evidence; humans approve; system executes via RHACM/GitOps/Pipelines
3. **Operational depth** — installation, upgrade, troubleshooting, Argo CD (OpenShift GitOps), Tekton (OpenShift Pipelines), security (ACS), autoscaling, cluster lifecycle, HCP, Service Mesh, OLM operators
4. **Environment parity** — multi-tenant cloud, connected/disconnected/air-gapped, strict compliance, zero-downtime patterns
5. **Complementary UX** — extends OpenShift Console and RHACM; does not replace them
6. **Landing zone alignment** — detects and remediates drift against declared baselines

---

## Feature Categories

### Fleet fabric & inventory

| ID | Requirement |
|----|-------------|
| F-01 | Unified fleet inventory via RHACM ManagedCluster / ClusterSet APIs |
| F-02 | Labels: version, topology (HCP/traditional), connectivity, zone, compliance profile |
| F-03 | Support multi-version fleets within supported skew matrix |
| F-04 | Cluster inventory API alignment (health, capacity, operators) |

### Installation & lifecycle

| ID | Requirement |
|----|-------------|
| L-01 | Guided cluster provisioning plans (IPI/UPI/HCP/agent-based) with policy checks |
| L-02 | Deprovision / hibernate workflows with approval gates |
| L-03 | Cluster import and bare-metal / edge enrollment patterns |
| L-04 | Landing-zone bootstrap validation (policySet, placement, governance) |

### Upgrade & versioning

| ID | Requirement |
|----|-------------|
| U-01 | Fleet upgrade readiness dashboard (CV, operators, PDB, workloads) |
| U-02 | Wave-based upgrade plans with maintenance windows |
| U-03 | Rollback and pause triggers per cluster |
| U-04 | OLM operator upgrade coordination across fleet |

### Troubleshooting & observability

| ID | Requirement |
|----|-------------|
| T-01 | Cross-cluster incident correlation (alerts, logs, metrics, events) |
| T-02 | Root-cause plans with evidence attachments (agentic opt-in) |
| T-03 | Integration with cluster monitoring/logging stack |
| T-04 | Support bundle orchestration across selected clusters |

### GitOps & pipelines

| ID | Requirement |
|----|-------------|
| G-01 | OpenShift GitOps Application/ApplicationSet fleet visibility |
| G-02 | Propose sync/rollback/revert plans with blast-radius analysis |
| G-03 | OpenShift Pipelines run status and failure correlation |
| G-04 | Coordinate promotion across clusters (canary → prod waves) |

### Security & compliance

| ID | Requirement |
|----|-------------|
| S-01 | Advanced Cluster Security risk and violation surfacing |
| S-02 | Policy-as-code validation on every proposed change |
| S-03 | Compliance profile packs (PCI, HIPAA, CIS, custom) |
| S-04 | Audit export (immutable log, SIEM-friendly) |
| S-05 | Workload identity / mTLS posture checks (Service Mesh, SPIFFE-compatible patterns) |

### Autoscaling & capacity

| ID | Requirement |
|----|-------------|
| A-01 | MachineSet / autoscaler / HCP node pool visibility |
| A-02 | Workload autoscaling proposals (HPA, VPA, custom metrics) |
| A-03 | Capacity forecasting plans from historical metrics |
| A-04 | Carpenter-compatible node provisioning guidance where platform supports it |

### Service Mesh & networking

| ID | Requirement |
|----|-------------|
| M-01 | OpenShift Service Mesh health across fleet |
| M-02 | mTLS, gateway, and traffic policy drift detection |
| M-03 | Multi-cluster mesh federation troubleshooting plans |

### Agentic orchestration (opt-in)

| ID | Requirement |
|----|-------------|
| AG-01 | Modes: **Observe**, **Plan**, **Execute** (customer-configured) |
| AG-02 | Skills for install, upgrade, troubleshoot, secure, scale, lifecycle |
| AG-03 | MCP tools scoped by RBAC; no cross-tenant leakage |
| AG-04 | Human approval workflow with timeout and escalation |
| AG-05 | Simulation / dry-run before execute |
| AG-06 | Reuse Lightspeed patterns (RAG, redaction, quota, streaming) |

### Deployment & platform

| ID | Requirement |
|----|-------------|
| P-01 | Deploy on management hub (RHACM) or dedicated fleet control namespace |
| P-02 | Disconnected/air-gapped: on-cluster LLM + local RAG |
| P-03 | FIPS-compatible cryptography |
| P-04 | Multi-cloud infrastructure (via OpenShift / ACM integrations) |
| P-05 | Zero-downtime rollout of Fleet Intelligence itself |

### UX & integration

| ID | Requirement |
|----|-------------|
| X-01 | Console plugin + RHACM perspective (deep links both ways) |
| X-02 | Non-agentic workflows for all critical paths |
| X-03 | Notification hooks (PagerDuty, ServiceNow, webhook) |
| X-04 | API for CI/CD and external automation (plan submission, status) |

---

## Success Metrics

| Metric | Target (12 months post-GA) |
|--------|----------------------------|
| **MTTR reduction** | ≥40% for fleet-correlated incidents (enrolled customers) |
| **Upgrade velocity** | ≥30% faster fleet upgrade completion within policy windows |
| **Plan acceptance rate** | ≥60% of generated plans approved or partially adopted |
| **Policy violations from automation** | <0.1% of executed actions trigger compliance exception |
| **Adoption** | ≥50% of RHACM-managed fleets enable Fleet Intelligence (any mode) |
| **Safety** | Zero Sev-1 attributed to unapproved agent execution |
| **Disconnected parity** | Feature parity ≥90% vs connected for core observe/plan flows |
| **Customer satisfaction** | Platform NPS +10 vs baseline for fleet operations |

---

## Non-Goals (v1)

- Replacing RHACM, OpenShift GitOps, or OpenShift Pipelines controllers
- Silent unattended production changes without explicit policy allow-list
- Managing non-OpenShift Kubernetes distributions
- Training custom models on customer production telemetry

---

## Constraints

- Red Hat OpenShift and ancillary products only (RHACM, ACS, GitOps, Pipelines, Lightspeed, Service Mesh, HCP, etc.)
- Compatible with self-managed and managed OpenShift
- All topologies and OLM operators within supported lifecycle matrix
