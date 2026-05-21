# UI Workflows & Trigger Points — Fleet Intelligence

**Approach:** Agent-first, plan-first, **opt-in**, complementary to OpenShift Console and ACM  
**UX inspiration:** Iterative agent panels (side-by-side context + plan), transparent reasoning, explicit approve/deny—without replacing existing navigation patterns.

---

## Design principles (UI)

1. **Plans are the unit of work** — Not chat transcripts. Every session converges on a `Plan` card with diff, evidence, blast radius, and actions.
2. **Console + ACM stay home** — Fleet Intelligence is a **dynamic plugin tab** and contextual **"Ask fleet"** entry points; deep links back to ACM Policies, GitOps Applications, Pipelines, ACS.
3. **Same IDs everywhere** — Plan ID in URL `?plan=fi-abc123` deep-links to CLI/API.
4. **Progressive disclosure** — Non-agentic tables and forms first; "Generate plan" promotes to agentic.
5. **Compliance visible** — Transparency banner, token meter, audit link persistent in agent surfaces.

---

## Information architecture

```
OpenShift Console
├── [Existing] Home, Operators, Workloads, ...
├── [Existing ACM] All Clusters, Policies, GitOps, ...
└── [Opt-in Plugin] Fleet Intelligence
    ├── Overview (fleet health, partitions)
    ├── Clusters (inventory)
    ├── Plans (inbox: draft / pending approval / running / done)
    ├── Drift (GitOps)
    ├── Upgrades (waves)
    ├── Audit & Usage (tokens, exports)
    └── Settings (agent enablement, notices, quotas)

Contextual entry (any console page)
└── "Fleet context" chip → spawns scoped plan (cluster/NS/workload)
```

---

## Core objects (UI model)

| Object | Purpose |
|--------|---------|
| `FleetPartition` | Scope boundary (tenant, env, region) |
| `FleetCluster` | Inventory row + health |
| `Plan` | Agent or human-authored change proposal |
| `Evidence` | Metric/log/event/GitOps/ACS attachment |
| `Approval` | SoD-approved decision |
| `AuditEvent` | Immutable log entry |
| `AgentSession` | Ephemeral thread linked 1:1 to Plan |

---

## Workflow 1: Enable Fleet Intelligence (admin)

| Step | Surface | Trigger |
|------|---------|---------|
| Install operator | OLM / ACM | Admin installs `FleetIntelligence` CR |
| Accept org notice | Console → Settings | First open Fleet tab |
| Create partition | Settings | `Add partition` |
| Enable agents | Partition toggle | `Agentic mode: off → propose-only` |
| Assign RBAC | Settings / ACM | Map IdP groups to fleet roles |

**Non-agentic path:** Use inventory and drift only; agent toggles remain off.

---

## Workflow 2: Fleet overview → investigate

```mermaid
sequenceDiagram
  participant U as User
  participant UI as Fleet Overview
  participant A as Agent
  participant P as Plan

  U->>UI: Opens Fleet tab (trigger: navigation)
  UI->>U: Shows health rollup, burn SLOs
  U->>UI: Clicks "Investigate degradation"
  UI->>A: Start troubleshoot session (scoped partition)
  A->>P: Creates Plan (read-only tools)
  P->>U: Evidence list + hypothesis
  U->>UI: Optional "Promote to remediation plan"
```

**Trigger points:**
- Navigation to Fleet → Overview
- Alert webhook → deep link `?trigger=alert&id=...` (opens Plan draft)
- ACM cluster row action → **Open in Fleet Intelligence**
- CLI `oc fleet investigate --clusters a,b` → UI opens same plan ID

---

## Workflow 3: Agentic troubleshoot (read-first)

| Phase | UI behavior |
|-------|-------------|
| Intake | User selects clusters, time range, symptoms; or pastes incident ID |
| Gather | Side panel streams tool progress ("Checking GitOps sync…") |
| Propose | Plan card: hypothesis, confidence, evidence citations (click to expand) |
| Branch | **Approve remediation** (new plan) · **Export PDF** · **Share link** · **Deny** |

**Triggers:**
- Overview "Investigate"
- Cluster detail "Troubleshoot"
- Pipeline run failure banner → "Correlate in fleet"
- ACS high-severity → "View fleet impact" (read-only plan)

**Failure UX:** Tool timeout → partial evidence + retry; policy deny → inline violation with doc link.

---

## Workflow 4: Upgrade waves (plan → approve → execute)

| Step | Actor | UI |
|------|-------|-----|
| Request plan | SRE | Upgrades → "Plan upgrade to 4.XX" |
| Review waves | SRE + lead | Wave table: canaries, skew warnings, maintenance window |
| Simulate | System | Dry-run results per cluster |
| Approve wave | Approver | Inbox → Approve wave 1 (SoD if configured) |
| Execute | System | Progress bar per cluster; halt button |
| Complete | System | Audit auto-linked; rollback offer if failed |

**Triggers:**
- Upgrades nav
- Scheduled maintenance calendar integration
- API/CLI scheduled job

**Non-agentic:** Manual wave builder form (drag clusters to waves) without LLM.

---

## Workflow 5: GitOps drift → remediation plan

| Step | UI |
|------|-----|
| Drift scan results | Table: cluster × app × revision |
| Select rows | Checkbox multi-select |
| Generate plan | Agent proposes PR bundle or sync (policy-limited) |
| Diff review | Side-by-side manifest diff (per cluster) |
| Approve | Opens PR or triggers sync job |
| Track | Plan status links to PR URL |

**Triggers:**
- Drift nav scheduled scan
- GitOps OutOfSync metric
- `oc fleet drift report`

---

## Workflow 6: Security remediation proposal

| Step | UI |
|------|-----|
| ACS context panel | Embedded summary (not replacing ACS UI) |
| Agent plan | Ranked mitigations with risk score |
| SoD approval | Security role approves; platform role executes |
| Execute | Writes only through approved plan steps |

**Triggers:**
- ACS deep link with `fleetPlanTemplate=acs-cve`
- Critical CVE webhook

---

## Workflow 7: Approval inbox (approver persona)

**Fleet → Plans → Pending**

- Columns: ID, title, partition, blast radius, requester, age, token cost est.
- Actions: Approve · Deny · Request changes · Delegate
- Bulk deny for stale plans

**Triggers:**
- Notification (email/webhook) on plan submit
- Approver CLI: `oc fleet approve fi-abc123`

---

## Workflow 8: Audit & token usage (compliance)

| Step | UI |
|------|-----|
| Usage dashboard | Tokens by team/partition/model; budget bars |
| Audit search | Filter: user, plan, cluster, action type, AI vs human |
| Export | Date range → signed bundle download |
| Transparency | Notice version history per user |

**Triggers:**
- Audit nav
- Quarterly calendar reminder (configurable)
- API compliance job

---

## Workflow 9: Developer delivery (containers / VM / Serverless)

| Context | Entry trigger | Plan output |
|---------|-----------------|-------------|
| Deployment failing | Workloads → Deployment → Fleet action | Capacity / quota fix |
| VM not scheduling | Virtualization → VM → Fleet action | Node capacity plan |
| KSVC not scaling | Serverless → Service → Fleet action | Concurrency/autoscaler plan |

**UX:** Same Plan component; workload type badge on card.

---

## Workflow 10: Settings & opt-out

- Partition-level agent toggle
- Model endpoint config (connected / disconnected)
- Quota caps per team
- Re-show transparency notice
- **Disable plugin** (removes tab; CR remains)

---

## Trigger point catalog

| Category | Trigger | Default mode |
|----------|---------|--------------|
| Navigation | Open Fleet tab | Non-agentic overview |
| Health | SLO burn / operator degraded | Suggest investigate |
| Alert | Platform alert fired | Deep link plan draft |
| GitOps | Application OutOfSync | Drift row highlight |
| Pipeline | Run failed | Correlate action |
| ACS | Critical CVE | Fleet impact view |
| Upgrade | New channel available | Upgrade advisory badge |
| Schedule | Maintenance window open | Wave execute enabled |
| CLI/API | Automation creates plan | UI inbox sync |
| Policy | Violation on plan submit | Block approve |
| Quota | Token budget exceeded | Block new agent sessions |

---

## Agent-first interaction pattern (UI component)

```
┌─────────────────────────────────────────────────────────────┐
│ Fleet Intelligence          [Partition ▼]  [Tokens: 12%]   │
├──────────────────────────┬──────────────────────────────────┤
│ Context & evidence       │ Plan: fi-abc123  [Pending]        │
│ • Cluster-a logs         │ Title: Remediate drift (12 apps)  │
│ • GitOps diff            │ Blast: Low | Partition: nonprod   │
│ • ACS: 3 images          │ ┌─────────────────────────────┐  │
│ [Add attachment]         │ │ Step 1: Open PR ...         │  │
│                          │ │ Step 2: ...                 │  │
│ Agent thread (optional)  │ └─────────────────────────────┘  │
│ User: "exclude cluster-x"│ [Deny] [Request changes] [Approve]│
└──────────────────────────┴──────────────────────────────────┘
```

Chat refines the **plan**, not the executor. Executing always goes through approval (unless pre-authorized policy contract displayed in Settings).

---

## ACM & Console integration map

| Existing surface | Fleet Intelligence relationship |
|------------------|-----------------------------------|
| ACM All Clusters | Row action → Fleet cluster detail |
| ACM Policies | Plan pre-check violations link here |
| ACM GitOps | Drift source; return link after plan |
| OpenShift Console Workloads | Contextual Fleet action |
| OpenShift Pipelines | Run correlation trigger |
| ACS | Vulnerability context import |

---

## CLI / API parity notes for UI

Every button maps to:
- `oc fleet <verb>` equivalent
- `POST/GET /apis/fleet.openshift.io/v1alpha1/...`

UI displays CLI snippet on plan card for copy-paste automation.

---

## Accessibility & zero-downtime messaging

- Long-running plans show live progress WebSocket
- Approve button disabled until dry-run complete (when configured)
- Rollback steps visible before approve for upgrade/mutation plans

---

*End of UI workflows document*
