# UI Workflows & Trigger Points: Fleet Intelligence

**Design stance:** Agent-first, proposal-centric, opt-in. Complements OpenShift Console and ACM.  
**UX inspiration:** Focused workspace (editor + plan + evidence), command palette, inline diffs, explicit approval affordances.

---

## 1. Surface Map

| Surface | Entry | Agent default | Non-agentic path |
|---------|-------|---------------|------------------|
| **Fleet Intelligence UI** (standalone) | Hub URL / ACM launcher | On if tenant policy allows | Wizard and form views |
| **Console embed** (plugin panel) | Cluster → "Fleet context" | Inherits tenant policy | Link out to ACM/Console pages |
| **ACM** | Policy / cluster / app views | "Propose fix" deep link | Existing ACM actions |
| **CLI / API** | `oc fleet` (TBD) | `--propose-only` flag | Direct CR apply |

---

## 2. Core Layout (Agent-First)

```
┌─────────────────────────────────────────────────────────────────┐
│ Fleet scope bar: [Hub ▼] [Landing zones] [Versions] [Search]  │
├──────────────┬──────────────────────────────┬───────────────────┤
│ Evidence &   │  Plan / Proposal canvas      │  Session & audit  │
│ inventory    │  (diffs, waves, gates)       │  (tokens, log)    │
│ tree         │                              │                   │
├──────────────┴──────────────────────────────┴───────────────────┤
│ Composer: intent → agent mode → attachments → [Propose] [Run]   │
└─────────────────────────────────────────────────────────────────┘
```

- **Left:** Clusters, violations, apps, mesh, pipelines (context picks)
- **Center:** Immutable proposal cards with approve/reject/modify
- **Right:** Transcript, token meter, transparency notice link
- **Bottom:** Natural-language composer; primary CTA is **Propose**, not **Execute**

---

## 3. Trigger Points

### 3.1 Proactive (system-initiated)

| Trigger | Source signal | UI behavior | Agent? |
|---------|---------------|---------------|--------|
| Critical policy violation | ACM / ACS | Toast → "Review proposal" | Propose remediation |
| Upgrade advisory | Insights / release | Banner on fleet home | Propose wave plan |
| Drift threshold exceeded | Config baseline engine | Drift inbox item | Propose reconcile |
| SLO burn / error budget | Observability | Incident card | Troubleshoot mode |
| Cost anomaly | Utilization/cost index | FinOps digest | Optimization proposal |
| Certificate / CVE window | Security feed | Scheduled notice | Pre-patch proposal |
| GitOps sync degraded | OpenShift GitOps | App row badge | Fix proposal |
| Pipeline failure spike | OpenShift Pipelines | Delivery alert | RCA proposal |
| HCP node pool unhealthy | HCP metrics | Topology alert | Scale/remediation |
| Mesh control plane drift | Service Mesh | Mesh health tile | Config proposal |
| Token quota threshold | Fleet quota API | Admin banner | No agent (info) |

### 3.2 User-initiated (reactive)

| Trigger | Entry point | Default mode |
|---------|-------------|--------------|
| Natural language intent | Composer | ASK or TROUBLESHOOTING |
| Command palette (`⌘K`) | Any view | Last mode |
| "Fix this" on violation | ACM/ACS deep link | TROUBLESHOOTING |
| "Plan upgrade" | Cluster version view | Lifecycle skill |
| "Optimize cluster" | Utilization chart | Cost/rightsizing skill |
| "Compare to baseline" | Landing zone template | Drift skill |
| Attach log/event/alert | Drag-drop composer | TROUBLESHOOTING |
| MCP tool from IDE | Policy-bound endpoint | Tool approval flow |

### 3.3 Scheduled (workflow automation)

| Trigger | Schedule | Approval |
|---------|----------|----------|
| Weekly drift report | Cron | None (read-only) |
| Monthly rightsizing digest | Cron | Proposals only |
| Maintenance window prep | T-7d / T-1d | Wave plan review |
| Compliance export | Cron | Audit export (no AI) |

---

## 4. Primary Workflows

### WF-01: Fleet onboarding (non-agentic + optional agent)

1. Admin enables Fleet Intelligence on hub → transparency notice modal (jurisdiction template).
2. Import clusters (ACM) → assign landing zone labels.
3. **Optional:** Agent baselines fleet (read-only MCP) → produces **Fleet Health Report** proposal (informational).
4. Admin sets agent policy per team.

**Triggers:** First hub enablement; ACM cluster import event.

---

### WF-02: Upgrade wave planning (agent-first)

1. User selects scope (e.g., `region=eu, version=4.18`).
2. Composer: "Plan zero-downtime upgrade to 4.19" → agent gathers pre-flights.
3. **Proposal card:** waves, canaries, gates, rollback, estimated duration.
4. User edits wave order / approves.
5. Execution controller runs wave 0 → health gate → prompt promote or halt.
6. Audit ledger records each promotion.

**Triggers:** Release advisory; manual intent; maintenance calendar.

**Approval:** Change board integration (external ticket ID field).

---

### WF-03: Configuration drift remediation

1. Drift inbox lists resources vs landing zone baseline.
2. User selects items → "Propose reconcile."
3. Agent generates per-cluster patches (GitOps PR or ACM policy patch — customer choice).
4. Review diff → approve subset → execute.

**Triggers:** Drift threshold; manual selection.

---

### WF-04: Troubleshooting with evidence

1. User attaches alert/log/event or clicks SLO incident.
2. Mode: TROUBLESHOOTING; agent iterates MCP tools (read-only until approval).
3. Proposal: root cause narrative + recommended actions (ranked).
4. User approves discrete actions (e.g., rollout restart, HPA patch).

**Triggers:** Alert webhook; Console embed; pipeline failure link.

---

### WF-05: Security remediation

1. ACS finding appears in fleet security view.
2. "Propose fix" → agent maps to ACM policy / namespace remediation.
3. Blast-radius summary for regulated tenants.
4. Dual approval option (four-eyes).

**Triggers:** ACS critical severity; compliance scan.

---

### WF-06: GitOps & pipeline health

1. Application fleet view lists OpenShift GitOps sync status.
2. Degraded app → agent inspects ApplicationSet / Helm / Kustomize diff.
3. Proposal: sync fix, ignore exclusion, or promotion hold.
4. Tekton failures: linked RCA with proposed TaskRun fixes.

**Triggers:** Sync status change; pipeline fail event.

---

### WF-07: Autoscaling & capacity (Carpenter-class)

1. Utilization heatmap highlights under/over provisioned pools.
2. Agent proposes node pool / MachineSet / autoscaler adjustments.
3. HCP: separate control plane vs worker recommendations.
4. Approved changes respect PDBs and zero-downtime gates.

**Triggers:** Capacity forecast; manual optimize intent.

---

### WF-08: Cost & right-sizing

1. FinOps view rolls up waste score by landing zone.
2. Agent proposes rightsizing patches (requests/limits) and idle workload cleanup.
3. **Propose-only** default in regulated tenants; FinOps lead approves.

**Triggers:** Monthly digest; cost anomaly.

---

### WF-09: Service Mesh operations

1. Mesh fleet tile shows control plane and dataplane health.
2. Agent proposes canary config or revision tag changes.
3. Execute via mesh canary gates.

**Triggers:** Mesh alert; version skew detection.

---

### WF-10: AI transparency & audit review

1. Compliance officer opens Audit & Tokens view.
2. Filter by user, cluster, purpose tag, proposal ID.
3. Export ledger slice for eDiscovery.
4. No agent execution — read-only.

**Triggers:** Scheduled export; audit request ticket.

---

## 5. Agent vs Non-Agentic Parity Matrix

| Task | Non-agentic UI | Agent-first UI |
|------|----------------|----------------|
| Upgrade | Wave builder forms | NL + proposal card |
| Drift fix | Manual diff apply | Reconcile proposal |
| Troubleshoot | Console/ACM logs | Evidence + ranked actions |
| Rightsizing | Table + manual patch | Optimization proposal |
| Policy fix | ACM policy editor | Violation → proposal |

---

## 6. Enablement & Policy UX

| Control | Location | Effect |
|---------|----------|--------|
| Tenant master switch | Hub admin | Off = ACM/Console only |
| Team agent policy | RBAC group | propose-only / approve-to-execute |
| Workflow class toggles | Policy CR | e.g., disable execute for cost |
| MCP tool allowlist | Policy CR | read vs mutate tools |
| Token quota | Quota CR | hard stop + banner |
| Transparency template | Compliance | jurisdiction strings |

**First-run:** Blocking modal with notice acknowledgement; logged to audit ledger.

---

## 7. Console & ACM Handoff Patterns

- **Console → Fleet:** "View in fleet context" preserves cluster, namespace, resource UID.
- **ACM → Fleet:** Policy violation ID, placement rule, application topology.
- **Fleet → Console:** Single-cluster drill-down on proposal step.
- **Fleet → ACM:** Open policy editor with proposed YAML staged (not auto-applied).

---

## 8. Error & Halt States

| State | UX |
|-------|-----|
| Gate failed mid-wave | Full-screen halt with rollback proposal |
| Model unavailable (air-gap) | Switch to non-agentic runbook link |
| Quota exceeded | Composer disabled; admin CTA |
| Approval timeout | Proposal expired; re-run propose |
| Tool denied | Inline reason; suggest read-only path |

---

## 9. Accessibility & Operations

- Keyboard-first command palette for all propose/approve actions
- Screen-reader labels on proposal diffs (tabular summary + patch text)
- High-contrast audit timeline for NOC displays
- Offline banner for disconnected hubs (local RAG/model status)

---

*See behavioral specs in [.ai/spec/what/](../.ai/spec/what/README.md) for contract details.*
