# Requirements: Red Hat OpenShift Multi-Cluster Agentic Workflows

**Product:** Fleet Agent (working name)  
**Version:** 0.1-draft  
**Principle:** Opt-in, complementary to OpenShift Console and ACM; supports agentic and non-agentic paths.

---

## 1. Fleet Foundation

| ID | Requirement | Priority |
|----|-------------|----------|
| F-01 | Register and inventory self-managed and managed OpenShift clusters from ACM hub | P0 |
| F-02 | Track cluster version, topology (incl. HCP), cloud/provider metadata, connectivity | P0 |
| F-03 | Model **landing zones** with inherited policy, version, and operator baselines | P0 |
| F-04 | Support multiple concurrent OpenShift versions with version-aware workflow routing | P0 |
| F-05 | Aggregate OLM operator health and version across fleet | P1 |
| F-06 | Non-agentic fleet dashboard: health matrix, filters, drill-down to Console/ACM | P0 |

## 2. Agentic Core

| ID | Requirement | Priority |
|----|-------------|----------|
| A-01 | Three modes: **Advise**, **Propose**, **Execute** — fleet-level enablement + RBAC | P0 |
| A-02 | Generate structured **plans** (steps, evidence, risks, rollback) from NL or UI triggers | P0 |
| A-03 | Human approval before Propose export or Execute; configurable timeout and escalation | P0 |
| A-04 | Integrate OpenShift Lightspeed for NL and per-cluster MCP evidence | P0 |
| A-05 | Skills/playbooks for install, upgrade, troubleshoot, GitOps, pipelines, security, scale, lifecycle, HCP | P0 |
| A-06 | Blast-radius and landing-zone scope on every proposal | P0 |
| A-07 | Full audit transcript: prompts, tools, decisions, outcomes (retention configurable) | P0 |
| A-08 | Disable all agent features fleet-wide; degrade to F-06 only | P0 |

## 3. Installation & Lifecycle

| ID | Requirement | Priority |
|----|-------------|----------|
| L-01 | Pre-install / bootstrap readiness for hub and member clusters | P1 |
| L-02 | Cluster import validation (credentials, network, supported topology) | P0 |
| L-03 | Decommission and detach workflows with checklist | P1 |
| L-04 | HCP-specific lifecycle checks (control plane, node pools, etcd health) | P0 |
| L-05 | Scale-out/scale-in guidance for node pools and machine sets | P1 |

## 4. Upgrade

| ID | Requirement | Priority |
|----|-------------|----------|
| U-01 | Fleet upgrade readiness report (blockers per cluster) | P0 |
| U-02 | Version path validation against supported upgrade graph | P0 |
| U-03 | Wave planning by landing zone with maintenance window hints | P1 |
| U-04 | Operator compatibility and OLM dependency checks pre-upgrade | P0 |
| U-05 | Post-upgrade verification playbook (API, operators, workloads) | P1 |

## 5. Troubleshooting & Operations

| ID | Requirement | Priority |
|----|-------------|----------|
| T-01 | Correlate alerts/events across clusters; rank by landing zone impact | P0 |
| T-02 | Investigation plans with evidence links (logs, metrics, resources) | P0 |
| T-03 | Runbook and KB augmentation via Lightspeed RAG (version-matched) | P0 |
| T-04 | Support case context export (sanitized) | P2 |
| T-05 | Top operational concerns: scheduling, storage, networking, quota, image pull | P0 |

## 6. GitOps & Pipelines

| ID | Requirement | Priority |
|----|-------------|----------|
| G-01 | Detect OpenShift GitOps Application drift across fleet | P0 |
| G-02 | Propose sync/rollback with diff preview; execute via GitOps only when approved | P1 |
| G-03 | OpenShift Pipelines (Tekton) failure aggregation and fix proposals | P1 |
| G-04 | Never override Git as source of truth | P0 |

## 7. Security & Compliance

| ID | Requirement | Priority |
|----|-------------|----------|
| S-01 | ACM policy compliance status in fleet context | P0 |
| S-02 | Security posture workflows (images, admission, network policies) | P0 |
| S-03 | Policy gate on Propose/Execute; block with explicit reason | P0 |
| S-04 | PII/secret redaction in LLM prompts; FIPS-compatible deployment | P0 |
| S-05 | Role-scoped tool access; no privilege elevation via agent | P0 |

## 8. Autoscaling & Capacity

| ID | Requirement | Priority |
|----|-------------|----------|
| C-01 | Fleet view of HPA/VPA/cluster autoscaler anomalies | P1 |
| C-02 | Capacity recommendations (advisory) per landing zone | P2 |
| C-03 | Machine/autoscaling group health in lifecycle workflows | P1 |

## 9. Platform Integration

| ID | Requirement | Priority |
|----|-------------|----------|
| P-01 | OpenShift Console deep links for single-cluster resources | P0 |
| P-02 | ACM UI deep links for policies, placements, observability | P0 |
| P-03 | MCP/tool bridge to hub and member APIs (read-first; write gated) | P0 |
| P-04 | Disconnected/air-gapped: no mandatory external SaaS | P0 |
| P-05 | Multi-cloud provider metadata without provider-specific controllers | P0 |

## 10. Non-Functional

| ID | Requirement | Priority |
|----|-------------|----------|
| N-01 | Hub HA; stateless workers; Postgres for transcripts/plans | P0 |
| N-02 | p95 plan generation &lt; 60s for scoped landing zone (≤20 clusters) | P1 |
| N-03 | Observable: metrics, logs, tracing per workflow ID | P0 |
| N-04 | API versioning; backward compatible plan schema | P1 |

---

## Acceptance Themes (Release Gates)

1. **Opt-in:** Fleet with agents off behaves as inventory + links only.  
2. **Governed:** Execute impossible without approval + policy pass.  
3. **Compatible:** Works on mixed versions, HCP and non-HCP, managed and self-managed.  
4. **Complementary:** No duplicate of ACM policy editor or Console resource browser.
