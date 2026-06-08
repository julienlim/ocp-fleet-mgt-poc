# OpenShift Fleet Intelligence — MVP Requirements

**Scope:** First shippable increment (≈6–9 months)  
**Principle:** Prove fleet lens + constitutional baseline + plan/approve/audit + kill/pause + parity before broad autonomy

---

## MVP goal

Deliver an **opt-in fleet command layer** on the ACM hub that lets platform teams **see fleet health**, **run agent-assisted troubleshooting and upgrade advisory**, **detect GitOps drift**, **view risk scores and token estimates on every plan**, **pause or kill agent runs**, and **audit every action** with **UI/CLI/API parity**—connected and disconnected, without mandatory auto-remediation or full PersonaPack ensemble.

## MVP target users

- Platform / Fleet SRE (primary)
- Security engineer (audit, constitution read, read-only agent)
- Regulated enterprise customer (audit export, transparency)
- DevOps engineer (drift visibility; approved low-risk remediation)
- FinOps viewer (token usage; cost recommendations read-only)

## MVP desired state

Customer registers ≤500 clusters in one hub partition, enables agentic mode for a pilot partition, completes one **approved upgrade wave plan** and one **troubleshooting session** with exported audit bundle (including reasoning trace skeleton), kills one run successfully, using UI or CLI interchangeably.

## MVP success measures

| Measure | MVP target |
|---------|------------|
| EA clusters onboarded | ≥10 |
| Plan→approve→execute (upgrade advisory OR drift PR) | ≥1 per EA |
| 100% plans show risk score + token estimate | Yes |
| Kill/pause functional on all surfaces | 100% |
| Audit export passes compliance checklist | 100% |
| P0 UI/CLI/API parity | 100% |
| Disconnected install in lab | Pass |
| P1 production incidents caused by MVP | 0 |

---

## MVP in scope / out of scope

| In scope | Out of scope (post-MVP) |
|----------|-------------------------|
| Fleet inventory + health (ACM-managed) | Federated multi-hub writes |
| Plan → approve → execute for **low-risk** remediations | Unattended auto-remediation |
| Risk score + token estimate on all plans | Full adversarial PersonaPack |
| Constitutional baseline (vendor default constitutions) | Customer constitution editor UI |
| Agentic troubleshoot (read-first) + upgrade advisory | Full install greenfield automation |
| GitOps drift summary fleet-wide | Continuous config refactoring auto-apply |
| ACS read integration in plans | Full ACS auto-quarantine |
| Audit ledger + token metering + transparency notice | Advanced Cost Management chargeback |
| Pause / kill / basic live run watch | Full htop-style latency heatmaps |
| Reasoning trace (structured, not full causal replay) | Cross-partition memory sharing |
| Console plugin + `oc fleet` + REST v1alpha1 | Full Service Mesh lifecycle agent |
| On-cluster LLM for disconnected (single profile) | Multi-model routing beyond 2 tiers |
| Non-agentic paths for inventory, drift, export | Carpenter auto-apply |
| Partitions + RBAC | SRE Watchdog always-on (manual trigger only) |
| Agent Skills format for 3 bundled skills | Full PersonaPack marketplace |
| Memory: episodic store last 90 days, same partition | Fleet-wide knowledge graph |

---

## MVP requirements

---

### MVP-001: Hub operator and fleet registration

**Title:** Install Fleet Intelligence operator on management hub

**Problem:** No bootstrap component for fleet agent and API.

**Outcome / Success:** Operator healthy within 30 min per install guide.

**User story:** As a **platform admin**, I want **to install Fleet Intelligence via OLM on the ACM hub** so that **I register fleet features without replacing ACM**.

**Considerations:** Opt-in `FleetIntelligence` CR; disabled by default; disconnected mirror.

**Acceptance criteria:**
- Given OLM on hub, when operator installed, then CR `Available`.
- Given `spec.enabled: false`, then no agent pods run.

**Open questions:** Co-install with Lightspeed operator?

**Dependencies:** ACM 2.14+; OLM.

**Assumptions / risks:** Single hub per MVP.

---

### MVP-002: Fleet inventory (ACM-managed)

**Title:** MVP fleet inventory view

**Problem:** Need minimal unified list before agents.

**Outcome / Success:** All ACM managed clusters visible <5 min after import.

**User story:** As a **platform SRE**, I want **cluster list with version and health** so that **I know where to pilot agents**.

**Acceptance criteria:**
- `oc fleet list` shows name, version, connectivity, alert count.
- Same in Console Fleet tab and `GET .../clusters`.

**Dependencies:** ACM.

---

### MVP-003: Constitutional baseline

**Title:** Default constitutions for MVP skills

**Problem:** Cannot ship agents without never-rules.

**Outcome / Success:** 0 pen-test bypass of never-rules.

**User story:** As a **security engineer**, I want **default constitutions blocking destructive prod actions** so that **MVP agents cannot delete production namespaces without approval path**.

**Acceptance criteria:**
- Given MVP skill set, when loaded, then constitution version recorded in audit.
- Given never-rule violation, when tool requested, then denied before execution.

**Dependencies:** Policy engine sidecar.

---

### MVP-004: Risk score and token estimate

**Title:** Mandatory risk and cost display on plans

**Problem:** Approvers lack uniform risk/cost signal.

**Outcome / Success:** 100% plans include both fields.

**User story:** As an **approver**, I want **risk score and estimated tokens on every plan** so that **I decide with consistent signals**.

**Acceptance criteria:**
- Given Draft plan, when viewed on UI/CLI/API, then `riskScore` and `estimatedTokenCost` present.
- Given missing estimate, when plan submitted, then blocked.

**Dependencies:** Plan engine heuristics; inference router stub.

---

### MVP-005: Agentic troubleshoot (read-first)

**Title:** Fleet troubleshooting with evidence plans

**Problem:** Multi-cluster incidents require manual context gathering.

**Outcome / Success:** Median session ≥3 evidence citations.

**User story:** As an **SRE**, I want **read-only fleet troubleshoot** so that **I get hypothesis plans without auto-fix**.

**Acceptance criteria:**
- Given 3 unhealthy clusters, when troubleshoot completes, then cited evidence, no mutation.
- Recovery strategy section present when user promotes to remediate Draft.

**Dependencies:** Intelligent Assistant; MCP read tools.

---

### MVP-006: Upgrade advisory plans

**Title:** Fleet upgrade wave planner

**Problem:** Customers need safer wave planning.

**Outcome / Success:** ≥1 EA completes wave via approved plan.

**User story:** As a **platform SRE**, I want **upgrade waves with canaries and rollback steps** so that **I approve via CLI or UI**.

**Acceptance criteria:**
- Given version N fleet, when upgrade plan requested, then waves + canaries + risk score.
- Given wave 1 approved, when executed, then only wave 1 targeted; audit linked.

**Dependencies:** Upgrade channels; ACM.

---

### MVP-007: GitOps drift summary

**Title:** Fleet-wide drift report

**Problem:** Drift discovered per-cluster only.

**Outcome / Success:** Report lists out-of-sync apps per cluster.

**User story:** As a **DevOps engineer**, I want **fleet drift report** so that **I approve one PR plan**.

**Acceptance criteria:**
- Drift scan shows app, cluster, revision skew.
- Approved PR plan records URL in audit.

**Dependencies:** OpenShift GitOps.

---

### MVP-008: Pause, kill, basic live watch

**Title:** Operator interrupt controls

**Problem:** Runaway sessions need stop button.

**Outcome / Success:** Kill <5s; audited on all surfaces.

**User story:** As a **platform SRE**, I want **to kill an agent run from Console or CLI** so that **I stop unsafe loops**.

**Acceptance criteria:**
- `oc fleet runs kill <id>` cancels plan.
- `oc fleet runs watch <id>` streams tool + token events.
- Console equivalent buttons present.

**Dependencies:** WebSocket API.

---

### MVP-009: Audit, transparency, tokens, trace skeleton

**Title:** MVP trust layer

**Problem:** Cannot ship agents without audit.

**Outcome / Success:** Compliance checklist pass.

**User story:** As a **compliance officer**, I want **export with traces and token totals** so that **I attach audit evidence**.

**Acceptance criteria:**
- Transparency notice on first enable per user.
- Export includes plan lifecycle, constitution version, trace skeleton (steps, tools, no raw CoT).
- Secrets redacted.

**Dependencies:** Immutable storage.

---

### MVP-010: UI / CLI / API parity (P0)

**Title:** MVP surface parity

**Problem:** Automation needs API/CLI.

**Outcome / Success:** Contract tests green.

**User story:** As a **platform engineer**, I want **`oc fleet` for list, plan, approve, kill, export** so that **I automate pilots**.

**Acceptance criteria:**
- P0 matrix: list, get plan, approve, kill, export, enable partition — identical outcomes.

**Dependencies:** CLI plugin.

---

### MVP-011: Console extension (opt-in)

**Title:** Fleet Intelligence console plugin

**Problem:** Users need complementary UX in Console.

**Outcome / Success:** Plugin loads when enabled; plan-centric iterative layout.

**User story:** As a **console user**, I want **Fleet tab with plan review and live run panel** so that **I approve inline with evidence**.

**Considerations:** Complements ACM; Cursor-inspired side panel; not replacement.

**Acceptance criteria:**
- Fleet tab when CR enabled; hidden when disabled.
- Plan card shows risk, tokens, approve/deny/kill.

**Dependencies:** Console dynamic plugin SDK.

---

### MVP-012: Disconnected MVP profile

**Title:** Air-gap viable read path

**Problem:** Regulated pilots require disconnected.

**Outcome / Success:** Lab install without internet.

**User story:** As a **regulated admin**, I want **mirrored operator and on-cluster LLM** so that **troubleshoot works offline**.

**Acceptance criteria:**
- Mirrored catalog install succeeds.
- Inference on-cluster only; egress denied still works.

**Dependencies:** Mirrored images; RAG bundle.

---

### MVP-013: Partitions and RBAC

**Title:** Pilot isolation

**Problem:** Blast-radius limits for agent pilots.

**Outcome / Success:** Agent on one partition only.

**User story:** As a **platform admin**, I want **agents only on `pilot-nonprod`** so that **prod stays non-agentic**.

**Acceptance criteria:**
- Agent API 403 on disabled partition.
- Roles: `fleet-admin`, `fleet-approver`, `fleet-viewer`, `fleet-auditor`, `fleet-kill`.

---

### MVP-014: MVP memory (partition episodic)

**Title:** Basic what-worked memory

**Problem:** Repeat incidents solved from scratch.

**Outcome / Success:** ≥1 EA cites prior episodic entry in trace.

**User story:** As an **SRE**, I want **the system to recall successful drift fixes in this partition** so that **MVP proposals improve over time**.

**Acceptance criteria:**
- Given succeeded plan, when similar drift signature, then trace lists `memoryEntryId`.
- No cross-partition retrieval in MVP.

**Dependencies:** Memory store (partition scope).

---

## MVP release criteria

- [ ] Operator + plugin + CLI published
- [ ] Constitution pen test pass
- [ ] Kill/pause tested under load
- [ ] Legal: transparency notice approved
- [ ] Field guide: connected + disconnected
- [ ] Known issues for post-MVP PersonaPacks

## MVP open questions

1. Minimum OpenShift version skew in one hub?
2. MVP executes upgrade waves or advisory-only with manual ACM step?
3. On-cluster LLM size for disconnected—7B vs 70B class?
4. MVP includes Cost Analyzer read-only recommendations?

## MVP dependencies

Advanced Cluster Management · OpenShift GitOps · OpenShift Lightspeed / Intelligent Assistant · OpenShift Console · Cluster logging · Policy engine (OPA-compatible)
