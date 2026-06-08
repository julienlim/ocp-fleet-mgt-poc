# UI Workflows & Trigger Points — Fleet Intelligence

**Approach:** Agent-first, plan-first, **opt-in**, complementary to OpenShift Console and ACM  
**UX inspiration:** Iterative agent panels (context + plan side-by-side), live cognition stream, keyboard-first controls—aligned with modern agent IDE patterns without replacing Console or ACM navigation.

---

## Design principles

1. **Plans are the unit of work** — Every session converges on a Plan card: diff, evidence, **risk score**, **estimated token cost**, recovery strategy.
2. **Console + ACM stay home** — Fleet Intelligence is an **opt-in dynamic plugin** plus contextual **"Fleet action"** entry points; deep links to ACM Policies, GitOps, Pipelines, ACS, Cost Management.
3. **Same IDs everywhere** — `?plan=fi-abc123` deep-links CLI/API/Console.
4. **Progressive disclosure** — Non-agentic tables first; **Generate plan** promotes to agentic.
5. **Compliance visible** — Transparency banner, token meter, constitution version, audit link on agent surfaces.
6. **See agents think** — Live run panel streams tools, tokens/sec, latency; **Pause · Kill** always visible during runs.

---

## Information architecture

```
OpenShift Console
├── [Existing] Home, Operators, Workloads, Virtualization, Serverless, ...
├── [Existing ACM] All Clusters, Policies, GitOps, Applications, ...
└── [Opt-in Plugin] Fleet Intelligence
    ├── Overview (world model summary, persona status post-MVP)
    ├── Clusters (inventory + landing zone)
    ├── Plans (inbox: draft / pending / running / done)
    ├── Runs (live cognition dashboard — active sessions)
    ├── Drift (GitOps)
    ├── Upgrades (waves)
    ├── Cost & Optimization (Cost Management rollup post-MVP)
    ├── Audit & Usage (tokens, exports, traces)
    └── Settings (personas, constitutions, quotas, notices)

Contextual entry (any console page)
└── "Fleet action" → scoped plan (cluster/NS/workload/VM/KSVC)
```

---

## Core objects (UI model)

| Object | Purpose |
|--------|---------|
| `FleetPartition` | Scope boundary (tenant, env, landing zone) |
| `FleetCluster` | Inventory row + health + topology |
| `PersonaPack` | Always-on ensemble config (post-MVP GA) |
| `Plan` | Change proposal with risk, tokens, recovery strategy |
| `AgentRun` | Live session linked to Plan |
| `ReasoningTrace` | Structured steps, rejected alternatives |
| `Evidence` | Metric/log/event/GitOps/ACS attachment |
| `Approval` | SoD decision |
| `AuditEvent` | Immutable log entry |
| `MemoryEntry` | What-worked pattern citation |

---

## Workflow 1: Enable Fleet Intelligence (admin)

| Step | Surface | Trigger |
|------|---------|---------|
| Install operator | OLM / ACM | Admin installs `FleetIntelligence` CR |
| Accept org notice | Settings | First open Fleet tab |
| Review default constitution | Settings | Constitution viewer (read-only MVP) |
| Create partition | Settings | `Add partition` + landing zone label |
| Enable agents | Partition toggle | `Agentic: off → propose-only` |
| Assign RBAC | Settings / ACM | IdP groups → fleet roles including `fleet-kill` |

**Non-agentic path:** Inventory, drift, audit export without agent toggles.

---

## Workflow 2: Fleet overview → investigate

```mermaid
sequenceDiagram
  participant U as User
  participant UI as Fleet Overview
  participant A as Agent
  participant P as Plan
  participant R as Runs Panel

  U->>UI: Opens Fleet tab
  UI->>U: Health rollup, cost anomalies (post-MVP)
  U->>UI: Investigate degradation
  UI->>A: Start troubleshoot (partition scope)
  A->>R: Live stream tools/tokens
  A->>P: Plan Draft + risk + token estimate
  P->>U: Evidence + recovery strategy options
  U->>R: Optional Pause / Kill
```

**Triggers:** Fleet Overview nav · alert webhook `?trigger=alert` · ACM row **Open in Fleet** · `oc fleet investigate`

---

## Workflow 3: Live agent run (cognition dashboard)

| Element | Behavior |
|---------|----------|
| Run header | Plan ID, persona/skill, partition, constitution version |
| Tool graph | Nodes = tools; edges = sequence; color = latency |
| Token ticker | Input/output/sec; budget bar |
| Reasoning steps | Structured steps; expand for rejected alternatives |
| Controls | **Pause** · **Inspect snapshot** · **Resume** · **Kill** (confirm dialog) |

**Triggers:** Auto-open when session starts · Runs nav · `oc fleet runs watch`

**Kill UX:** Confirm shows blast radius + steps already executed; audit reason required.

---

## Workflow 4: Agentic troubleshoot → remediate

| Phase | UI |
|-------|-----|
| Intake | Select clusters, time range, symptoms; attach alert |
| Gather | Live panel streams read tools |
| Propose | Hypothesis plan; risk + tokens |
| Promote | **Create remediation plan** → recovery strategy wizard (`contain` / `restore` / `remediate`) |
| Approve | Inbox SoD flow |

**Triggers:** Overview Investigate · Cluster Troubleshoot · Pipeline failure **Correlate in fleet** · ACS **Fleet impact**

---

## Workflow 5: Upgrade waves

| Step | UI |
|------|-----|
| Request | Target version; agent or manual wave builder |
| Review | Waves, canaries, skew warnings, **risk score**, rollback steps |
| Simulate | Dry-run gate for high risk |
| Approve wave | Inbox |
| Execute | Per-cluster progress; **Halt wave** button |
| Complete | Trace + audit; offer rollback plan on failure |

**Non-agentic:** Drag-drop wave builder without LLM.

---

## Workflow 6: GitOps drift → self-heal

| Step | UI |
|------|-----|
| Drift table | cluster × app × revision |
| Generate plan | Agent or template PR plan |
| Review | Diff per cluster; memory citation if repeat |
| Approve | PR or sync per constitution |
| Track | PR URL in plan status |

---

## Workflow 7: Cost optimization (strength, post-MVP GA)

| Step | UI |
|------|-----|
| Cost rollup | OpenShift Cost Management signals by landing zone |
| Recommendations | Idle nodes, PVCs, Serverless concurrency |
| Plan | Savings estimate, risk, Carpenter steps |
| Approve | FinOps + platform SoD (configurable) |

**MVP:** Read-only cost hints on Overview; full workflow post-MVP.

---

## Workflow 8: Security remediation

| Step | UI |
|------|-----|
| ACS summary | Embedded finding context |
| Plan | Ranked mitigations + risk |
| SoD | Security approves; platform executes |
| Trace | Proof artifacts post-apply |

---

## Workflow 9: Approval inbox

**Plans → Pending** — Columns: ID, title, partition, **risk**, **est. tokens**, blast radius, requester, recovery class.

Actions: Approve · Deny · Request changes · **Open live run** (if still drafting)

---

## Workflow 10: Audit, traces, tokens (compliance)

| Step | UI |
|------|-----|
| Usage | Tokens by team/partition/model |
| Trace search | Filter: considered-delete, memory-influenced, high-risk |
| Export | Signed bundle |
| Transparency | Notice version per user |

---

## Workflow 11: Developer delivery (containers / VM / Serverless)

| Context | Trigger | Plan output |
|---------|---------|-------------|
| Deployment | Workloads → Fleet action | Quota/capacity |
| VM | Virtualization → Fleet action | Node scheduling |
| KSVC | Serverless → Fleet action | Concurrency tuning |
| Pipeline | Developer Hub / Pipelines link | Promotion fix |

---

## Workflow 12: Memory & playbooks (post-MVP GA)

| Step | UI |
|------|-----|
| Memory browser | Episodic entries with outcome labels |
| Promote playbook | Certify successful plan as template |
| Persona config | Enable proactive threshold |

---

## Trigger point catalog

| Category | Trigger | Default mode |
|----------|---------|--------------|
| Navigation | Open Fleet tab | Non-agentic overview |
| Persona (GA) | Anomaly detected | Draft proposal |
| Health | SLO burn | Suggest investigate |
| Alert | Platform alert | Deep link plan |
| GitOps | OutOfSync | Drift highlight |
| Pipeline | Run failed | Correlate |
| ACS | Critical CVE | Fleet impact |
| Cost | Budget anomaly | Cost card (GA) |
| Upgrade | Channel available | Advisory badge |
| Schedule | Maintenance window | Execute enabled |
| CLI/API | Automation | Inbox sync |
| Policy | Constitution deny | Block + rule link |
| Quota | Token exceeded | Block session |
| Operator | User kill | Cancel run |

---

## Agent-first layout (Console component)

```
┌──────────────────────────────────────────────────────────────────┐
│ Fleet Intelligence    [Partition ▼]  [Constitution v3] [Tok 12%] │
├─────────────────────────┬────────────────────────────────────────┤
│ Live run (AgentRun)     │ Plan: fi-abc123  Risk: 42  ~8.2k tok   │
│ ● query metrics         │ Recovery: contain → remediate          │
│ ● gitops status         │ ┌──────────────────────────────────┐   │
│ ○ pipelines logs        │ │ Step 1: NetworkPolicy quarantine │   │
│ Tokens: 1.2k  $0.04     │ │ Step 2: Bump image via PR        │   │
│ [Pause] [Kill]          │ └──────────────────────────────────┘   │
├─────────────────────────┤ Memory: mem-017 (prior CVE fix)        │
│ Evidence & thread       │ [Deny] [Request changes] [Approve]     │
└─────────────────────────┴────────────────────────────────────────┘
```

Chat refines the **plan**; execution requires approval. Constitution violations show inline with rule ID.

---

## ACM & Console integration

| Surface | Relationship |
|---------|--------------|
| ACM All Clusters | Row → Fleet detail |
| ACM Policies | Pre-check violations link |
| ACM GitOps | Drift source |
| Cost Management | Cost rollup (GA) |
| Pipelines / Developer Hub | Failure correlation |
| ACS | Finding import |

---

## CLI / API parity

Every UI action maps to `oc fleet` and `fleet.openshift.io/v1alpha1`. Plan cards show copy-paste CLI snippet.

---

## Accessibility & zero-downtime

- WebSocket progress for long plans
- Approve disabled until dry-run completes (high risk)
- Rollback steps visible pre-approve
- Keyboard: `k` kill, `p` pause when Runs panel focused

---

*End of UI workflows document*
