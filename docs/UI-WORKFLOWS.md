# UI Workflows and Trigger Points

**Product:** Fleet Agent  
**UX principle:** Agent-first, opt-in, complementary to OpenShift Console and ACM  
**Primary surface:** ACM dynamic plugin (`/fleet-agent/*`) with Console deep links

---

## Design Tenets

1. **Plans before buttons** — Default UX shows AI-generated plan; actions are secondary and labeled by risk.
2. **Same data, two speeds** — Non-agentic tables and filters always available; agent panel is collapsible.
3. **Never trap the user** — Every agent view links to authoritative Console/ACM screen.
4. **Scope is visible** — Landing zone, cluster list, mode badge (Advise / Propose / Execute) pinned in header.

---

## Entry Points (Where Users Start)

| Entry | Surface | Default mode | User intent |
|-------|---------|--------------|-------------|
| E1 | ACM → **Fleet overview** | Non-agentic | Fleet health at a glance |
| E2 | ACM → **Fleet Agent** nav item | Advise | Operate with optional agent |
| E3 | Console → **Send to Fleet** (context menu) | Advise | Escalate single-cluster issue to fleet |
| E4 | ACM → **Governance** policy violation | Propose | Fix policy drift at scale |
| E5 | ACM → **Applications** GitOps degraded | Propose | Remediate drift |
| E6 | Alert notification (ACM observability) | Advise → Propose | Incident response |
| E7 | Fleet Agent → **Ask fleet** (NL) | Advise | Open-ended question |
| E8 | Admin → **FleetAgent** CR settings | — | Enable/disable agentic features |

---

## Core UI Regions

```
┌─────────────────────────────────────────────────────────────┐
│ [Landing zone ▼] [Mode: Advise ▼] [Agent ● off/on]        │
├──────────────┬──────────────────────────────────────────────┤
│ Inventory    │  Agent workspace                             │
│ (matrix)     │  ┌─ Plan ─────────────────────────────────┐  │
│              │  │ Steps · Evidence · Risks · Rollback   │  │
│ Filters:     │  └───────────────────────────────────────┘  │
│ version,     │  [Approve] [Export] [Open in Console]      │
│ topology,    │  Chat / refinements (Lightspeed-backed)    │
│ HCP, zone    │                                              │
└──────────────┴──────────────────────────────────────────────┘
```

---

## Workflow Catalog

### W1 — Fleet Overview (Non-Agentic)

**Trigger:** E1, daily login  
**Steps:** View health matrix → filter → click cluster → Console/ACM  
**Agent:** Off  
**Outcome:** Orientation; no plan generated

---

### W2 — Ask Fleet (Agent-First Advise)

**Triggers:** E2, E7, E3 (with cluster context prefilled)  
**Flow:**

1. User enters NL or selects quick prompt (*"Which clusters block upgrade to 4.17?"*).
2. System creates `FleetWorkflow` (mode: advise).
3. **Planning** stream fills Plan panel (steps + evidence).
4. User refines in chat (*"Limit to production-east"*) → plan revision.
5. Optional: **Promote to Propose** (requires RBAC + fleet allows propose).

**Approval:** None for advise  
**Exit:** Export plan, copy link, or open evidence in Console

---

### W3 — Upgrade Readiness

**Triggers:** ACM cluster list → **Check upgrade readiness**; E7 template; scheduled report `[PLANNED]`

| Phase | UI | Agent output |
|-------|-----|--------------|
| Scope | Select landing zone + target version | — |
| Plan | Blocker table per cluster | Steps: operators, CV, storage, HCP |
| Propose | **Create wave proposal** button | Ordered waves, maintenance hints |
| Execute | Wave progress bar (Execute mode only) | Per-cluster status chips |

**Trigger points:** cluster row action, zone header action, API schedule

---

### W4 — Incident Triage

**Triggers:** E6 alert click; E3 from Console (resource attached); PagerDuty webhook `[PLANNED]`

| Phase | UI | Agent output |
|-------|-----|--------------|
| Triage | Alert context sidebar | Correlated clusters ranked |
| Investigate | Evidence cards (events, logs, metrics) | Root-cause hypothesis |
| Propose | Remediation diff preview | Mutations list |
| Execute | Step-by-step with pause | Rollback banner visible |

**Console handoff:** Evidence card → opens exact resource YAML/logs tab

---

### W5 — GitOps Drift Remediation

**Triggers:** E5; fleet matrix "GitOps degraded" column

| Phase | UI | Agent output |
|-------|-----|--------------|
| Detect | Application list across fleet | Drift summary |
| Propose | Sync vs rollback choice per app | Git revision diff preview |
| Execute | Approved sync only | Argo CD health poll |

**Constraint:** Execute disabled if Git source unreachable

---

### W6 — Pipeline Failure Analysis

**Triggers:** Pipeline health widget; NL *"Failed pipelines last 24h"*

**Flow:** Aggregate failures → cluster grouping → proposed fix category → link to PipelineRun in Console

---

### W7 — Security / Policy Posture

**Triggers:** E4; governance dashboard **Fleet fix proposal**

| Phase | UI | Agent output |
|-------|-----|--------------|
| Assess | Policy violation heatmap | Compliance plan |
| Propose | Exception vs fix paths | ACM policy patch preview |
| Execute | Dual approval in production zones | Policy apply status |

---

### W8 — HCP Lifecycle

**Triggers:** Inventory filter topology=HCP; management cluster context

**Flow:** Hosted cluster list → control plane / node pool checks → upgrade or repair proposal with HCP-specific rollback narrative

**Guard:** UI hides generic node drain suggestions for control-plane namespaces

---

### W9 — Install / Import Validation

**Triggers:** **Add cluster** wizard final step; pre-import API check

**Flow:** Readiness checklist → fix items as links → import confirmation (non-agentic confirm button)

---

### W10 — Decommission

**Triggers:** Cluster detach menu (admin)

**Flow:** Advise-only checklist default → execute behind strict RBAC and dual approval

---

## Mode Transitions in UI

```
┌─────────┐   Promote (RBAC)   ┌─────────┐   Approve + Execute   ┌──────────┐
│ Advise  │ ─────────────────► │ Propose │ ─────────────────────► │ Execute  │
│  Plan   │                    │ + diffs │                        │  Steps   │
└─────────┘                    └─────────┘                        └──────────┘
     ▲                              │ deny                               │
     └──────── revise NL ───────────┘                                  │
     └──────────────────── rollback wizard ◄───────────────────────────┘
```

- **Promote** button visible only if `fleet.default_mode >= propose`.
- **Execute** button visible only on approved proposals and `execute` RBAC.
- Mode badge always visible; clicking shows what each mode allows.

---

## Trigger Point Matrix

| ID | Location | Control | Event | Workflow |
|----|----------|---------|-------|----------|
| T-01 | ACM Fleet overview | Button | "Ask fleet" | W2 |
| T-02 | ACM cluster row | Kebab | "Fleet actions…" | W3, W4, W9 |
| T-03 | ACM zone header | Button | "Zone upgrade plan" | W3 |
| T-04 | Console resource | Context | "Analyze in Fleet Agent" | W2, W4 |
| T-05 | ACM Alert | Click | "Triage in Fleet" | W4 |
| T-06 | ACM Application | Badge click | "Drift proposal" | W5 |
| T-07 | ACM Governance | Violation row | "Fleet remediation" | W7 |
| T-08 | Fleet Agent CR | Toggle | `agentic_enabled` | Global |
| T-09 | API / Webhook | POST | Alert payload | W4 |
| T-10 | Cron | Schedule | `[PLANNED]` digest | W3 advise |

---

## Opt-In and Fallback UX

| Setting | UI behavior |
|---------|-------------|
| `agentic_enabled=false` | Hide agent panel; inventory + manual links only (W1) |
| User lacks `execute` RBAC | Execute buttons hidden; export proposal only |
| Lightspeed unavailable | NL bar disabled; form-based workflow launcher shown |
| Member cluster down | Banner on affected rows; plan steps marked skipped |

**First-time enable:** Admin wizard — choose default mode (Advise), select pilot landing zone, acknowledge audit retention.

---

## Complementary Navigation Map

| Fleet Agent view | Opens in |
|------------------|----------|
| Cluster detail | ACM cluster details |
| Namespace workload | OpenShift Console workloads |
| Application drift | OpenShift GitOps UI |
| Pipeline failure | Console PipelineRun |
| Policy violation | ACM Governance |
| Single-cluster chat | OpenShift Lightspeed panel |

---

## Notification Patterns

| Event | Channel |
|-------|---------|
| Plan ready | In-app toast + optional email |
| Approval required | In-app + ACM notification `[PLANNED]` |
| Wave complete | Fleet overview badge |
| Policy deny | Inline with violation list |

---

## Accessibility and Operator Trust

- Plans exportable as Markdown/PDF for change advisory boards.
- Every execute step shows **who approved** and **policy snapshot version**.
- "Why this step?" expands to evidence and skill version.

---

*Complements `docs/PRFAQ.md`, `docs/REQUIREMENTS.md`, and `.ai/spec/`.*
