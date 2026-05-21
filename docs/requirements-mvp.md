# OpenShift Fleet Intelligence — MVP Requirements

**Scope:** First shippable increment (≈6–9 months)  
**Principle:** Prove fleet lens + plan/approve/audit + parity before broad autonomy

---

## MVP goal

Deliver an **opt-in fleet command layer** on the ACM hub (or dedicated management cluster) that lets platform teams **see fleet health**, **run agent-assisted troubleshooting and upgrade advisory**, **detect GitOps drift**, and **audit every AI and human action** with **UI/CLI/API parity**—in connected and disconnected environments, without mandatory auto-remediation.

## MVP target users

- Platform / Fleet SRE (primary)
- Security engineer (audit, read-only agent)
- Regulated enterprise customer (audit export, transparency)
- DevOps engineer (drift visibility; plan-only remediation)

## MVP desired state

Customer registers ≤500 clusters in one hub partition, enables agentic mode for a pilot partition, completes one **approved upgrade wave plan** and one **troubleshooting session** with exported audit bundle, using UI or CLI interchangeably.

## MVP success measures

| Measure | MVP target |
|---------|------------|
| EA clusters onboarded | ≥10 |
| End-to-end plan→approve→execute (upgrade advisory OR drift PR) | ≥1 per EA |
| Audit export passes internal compliance checklist | 100% |
| P0 UI/CLI/API parity | 100% |
| Disconnected install in lab | Pass |
| P1 production incidents caused by MVP | 0 |

---

## MVP in scope / out of scope

| In scope | Out of scope (post-MVP) |
|----------|-------------------------|
| Fleet inventory + health for ACM-managed clusters | Federated multi-hub inventory |
| Plan → approve → execute for **low-risk** remediations (GitOps PR, sync) | Unattended auto-remediation |
| Agentic troubleshoot (read-first) + upgrade **advisory** plans | Full install greenfield automation |
| GitOps drift summary fleet-wide | Continuous config refactoring auto-apply |
| ACS read integration in plans | Full ACS auto-quarantine |
| Audit ledger + token metering + transparency notice | Advanced FinOps chargeback |
| Console plugin + `oc fleet` + REST v1alpha1 | Full Service Mesh lifecycle agent |
| On-cluster LLM for disconnected (single supported profile) | Customer BYOK multi-vendor |
| Non-agentic paths for inventory, drift, export | HCP install automation |
| Partitions + RBAC | Carpenter auto-apply |

---

## MVP requirements

---

### MVP-001: Hub operator and fleet registration

**Title:** Install Fleet Intelligence operator on management hub

**Problem:** No bootstrap component for fleet agent and API.

**Outcome / Success:** Operator healthy on hub within 30 min of install guide.

**User story:** As a **platform admin**, I want **to install Fleet Intelligence via OLM on the ACM hub** so that **I can register fleet features without replacing ACM**.

**Considerations and constraints:**
- Opt-in CR `FleetIntelligence`; disabled by default.
- Supports connected and disconnected mirror install.

**Acceptance criteria:**
- Given OLM on hub, when I install operator, then CR becomes `Available`.
- Given `spec.enabled: false`, when installed, then no agent pods run.

**Open questions:** Co-install with Lightspeed operator?

**Dependencies:** ACM 2.14+ (target version TBD); OLM.

**Assumptions / risks:** Single hub per MVP.

---

### MVP-002: Fleet inventory (ACM-managed)

**Title:** MVP fleet inventory view

**Problem:** Need minimal unified list before agents.

**Outcome / Success:** All ACM managed clusters visible <5 min after import.

**User story:** As a **platform SRE**, I want **cluster list with version and health** so that **I know where to pilot agents**.

**Acceptance criteria:**
- Given ManagedClusters, when I `oc fleet list`, then name, version, connectivity, critical alerts count display.
- Same data in console Fleet tab and `GET /apis/fleet.openshift.io/v1alpha1/clusters`.

**Dependencies:** ACM.

---

### MVP-003: Agentic troubleshoot (read-first)

**Title:** Fleet troubleshooting with evidence plans

**Problem:** Multi-cluster incidents require manual context gathering.

**Outcome / Success:** Median troubleshoot session produces plan with ≥3 evidence citations (EA).

**User story:** As an **SRE**, I want **an agent to gather metrics/logs/GitOps status across selected clusters** so that **I get a hypothesis plan without auto-fix**.

**Considerations:** Read-only tools default; write tools disabled in MVP agent profile.

**Acceptance criteria:**
- Given 3 unhealthy clusters selected, when troubleshoot completes, then plan includes cited events/metrics and no mutation without separate REQ.
- Token usage recorded on plan.

**Dependencies:** Intelligent Assistant service patterns; MCP read tools.

---

### MVP-004: Upgrade advisory plans

**Title:** Fleet upgrade wave planner (advisory + approved execution hook)

**Problem:** Customers need safer wave planning before fleet upgrades.

**Outcome / Success:** ≥1 EA completes documented wave execution via approved plan.

**User story:** As a **platform SRE**, I want **recommended upgrade waves with canaries** so that **I approve waves via CLI or UI**.

**Acceptance criteria:**
- Given clusters on version N, when I request upgrade plan to N+1, then waves with canaries are proposed.
- Given I approve wave 1 via API, when execution starts, then only wave 1 clusters are targeted and audit IDs link.

**Dependencies:** OpenShift upgrade channels; ACM maintenance windows (optional).

---

### MVP-005: GitOps drift summary

**Title:** Fleet-wide Application drift report

**Problem:** Operators discover drift only per-cluster.

**Outcome / Success:** Drift report lists out-of-sync apps per cluster.

**User story:** As a **DevOps engineer**, I want **a fleet drift report** so that **I open one approved sync or PR plan**.

**Acceptance criteria:**
- Given GitOps operator healthy, when drift scan scheduled, then report shows app, cluster, revision skew.
- Given approved plan for PR creation, when executed, then PR URL recorded in audit (no direct sync MVP unless policy allows).

**Dependencies:** OpenShift GitOps.

---

### MVP-006: Audit, transparency, tokens

**Title:** MVP trust layer

**Problem:** Cannot ship agents without audit.

**Outcome / Success:** Compliance checklist pass; export <10 min for 30-day window.

**User story:** As a **compliance officer**, I want **CSV/JSON export of AI and human actions** so that **I attach evidence to audits**.

**Acceptance criteria:**
- Transparency notice on first agent enable per user.
- Export includes plan lifecycle and token totals.
- Secrets redacted in stored prompts.

**Dependencies:** Immutable storage (PVC or S3-compatible on-prem).

---

### MVP-007: UI / CLI / API parity (P0 set)

**Title:** MVP surface parity

**Problem:** Automation needs API/CLI.

**Outcome / Success:** Contract test suite green for P0 matrix.

**User story:** As a **platform engineer**, I want **`oc fleet` commands for list, plan, approve, audit export** so that **I automate pilots**.

**Acceptance criteria:**
- P0: list clusters, get plan, approve plan, export audit, enable agent partition — identical outcomes UI/CLI/API.

**Dependencies:** CLI plugin distribution.

---

### MVP-008: Console extension (opt-in tab)

**Title:** Fleet Intelligence console plugin

**Problem:** Users live in OpenShift Console; need complementary UX.

**Outcome / Success:** Plugin loads only when CR enabled; no regression to core console.

**User story:** As a **console user**, I want **a Fleet tab with plan review UX inspired by iterative agent UIs** so that **I review diffs and approve inline**.

**Considerations:** Complements ACM navigation; does not replace Policies/Applications views.

**Acceptance criteria:**
- Given plugin enabled, when I open Fleet tab, then inventory and active plans display.
- Given plugin disabled, when I use console, then no Fleet tab appears.

**Dependencies:** OpenShift Console dynamic plugin SDK.

---

### MVP-009: Disconnected MVP profile

**Title:** Air-gap viable agentic read path

**Problem:** Regulated pilots require disconnected.

**Outcome / Success:** Lab install doc validated without internet.

**User story:** As a **regulated admin**, I want **mirrored operator and on-cluster LLM** so that **troubleshoot works offline**.

**Acceptance criteria:**
- Install from mirrored catalog succeeds.
- Agent inference URL points to on-cluster vLLM only; egress denied by NetworkPolicy still allows core flows.

**Dependencies:** Mirrored images; RAG bundle mirror.

---

### MVP-010: Partitions and RBAC

**Title:** Fleet partitions for pilot isolation

**Problem:** Enterprise needs blast-radius limits for agent pilots.

**Outcome / Success:** Agent enabled on ≤1 partition without affecting others.

**User story:** As a **platform admin**, I want **to enable agents only on partition `pilot-nonprod`** so that **prod remains non-agentic**.

**Acceptance criteria:**
- Given agent disabled on prod partition, when user in prod queries agent API, then 403 with clear message.
- RBAC roles: `fleet-admin`, `fleet-approver`, `fleet-viewer`, `fleet-auditor`.

---

## MVP release criteria

- [ ] Operator + plugin + CLI published
- [ ] Security review: tool gateway read-only default
- [ ] Legal: transparency notice text approved
- [ ] Field install guide: connected + disconnected
- [ ] Known issues doc for post-MVP features

## MVP open questions

1. Minimum OpenShift version skew supported in one hub?  
2. Execute upgrade waves in MVP or advisory-only with manual ACM action?  
3. Single on-cluster LLM size for disconnected—7B vs 70B class?

## MVP dependencies summary

Advanced Cluster Management · OpenShift GitOps · OpenShift Lightspeed / Intelligent Assistant (inference) · OpenShift Console · Cluster logging
