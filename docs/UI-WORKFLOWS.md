# UI Workflows: Fleet Intelligence (Agent-First, Opt-In)

**Principle:** AI generates **plans and proposals**; humans approve; RHACM / OpenShift GitOps / OpenShift Pipelines execute. Fleet Intelligence is a **complementary** layer to the OpenShift Console and RHACM—not a replacement.

---

## Entry Points & Surfaces

| Surface | Role | Agentic default |
|---------|------|-----------------|
| **RHACM Fleet perspective** | Primary fleet home: inventory, policy, placement | Off; "Ask Fleet" opt-in |
| **OpenShift Console plugin** | Cluster-local deep link → fleet context | Off; "Escalate to fleet" |
| **Fleet Intelligence hub** | Plans, approvals, audit, settings | User-enabled |
| **Notifications** (webhook, ITSM) | Async plan ready / approval needed | N/A |

---

## Global UX Patterns

### Plan card (atomic UI unit)

Every agentic output renders as a **Plan Card**:

1. **Summary** — intent, blast radius, affected clusters
2. **Evidence** — alerts, metrics, diffs, ACS violations, GitOps sync status
3. **Steps** — ordered actions with simulation status per step
4. **Policy check** — pass/fail against customer policySets
5. **Actions** — Approve, Edit, Reject, Simulate, Export audit pack

### Modes (user-visible)

| Mode | Behavior |
|------|----------|
| **Observe** | Read-only correlation and reports |
| **Plan** | Generates proposals; no mutations |
| **Execute** | Runs approved steps via integrated controllers |

Administrators enable modes per `FleetIntent` CR or RHACM policy.

---

## Workflow Catalog

### 1. Fleet onboarding (non-agentic + optional agent)

**Trigger:** First RHACM hub install; admin opens Fleet Intelligence setup wizard.

| Step | UI | Agentic |
|------|-----|---------|
| Connect managed clusters | RHACM import UI | Off |
| Define ClusterSets / placement | RHACM governance | Off |
| Map landing zones | Label wizard (zone, compliance, connectivity) | Optional: agent suggests label schema from existing policies |
| Enable Fleet Intelligence | Toggle + policy profile selection | Off |
| Enable agents | Separate opt-in with legal/audit acknowledgement | On |

**Exit:** Fleet fabric dashboard populated.

---

### 2. Fleet health at a glance (non-agentic)

**Trigger:** Daily operator login; RHACM "Fleet" nav.

- Heatmap: version, health, compliance, sync status
- Filters: landing zone, cloud, HCP vs traditional, disconnected
- Drill-down → cluster in OpenShift Console or RHACM

**Agent trigger (opt-in):** "Explain degradation in EU production" → Plan Card with correlated incidents.

---

### 3. Installation & bootstrap (guided + agent plan)

**Triggers:**

- Admin clicks **Add clusters** (RHACM)
- Agent trigger: "Plan install for 3 HCP clusters in zone-B"

| Phase | UI flow |
|-------|---------|
| Requirements | Form: topology, version, size, zone, compliance profile |
| Preflight | Policy + quota + DNS + cert checks |
| Plan review | Agent-generated install plan (steps, timelines, dependencies) |
| Approval | Change-advisory integration (optional maintenance ticket ID) |
| Execute | Progress via RHACM / installer hooks |
| Verify | Post-install health checklist |

---

### 4. Fleet upgrade waves (agent-first plan)

**Triggers:**

- Scheduled maintenance window opens
- Alert: `ClusterVersionUpgradeable=False` on multiple clusters
- User: "Prepare upgrade 4.17 → 4.18 for APAC ClusterSet"

| Step | UI |
|------|-----|
| Readiness scan | Table per cluster: CV, operators, PDB, GitOps, ACS |
| Wave designer | Drag clusters into waves; agent proposes optimal grouping |
| Simulation | Dry-run failures surfaced per cluster |
| Approval | Per-wave or single fleet approval (role-gated) |
| Execute | Live progress; auto-pause on policy breach |
| Rollback offer | One-click rollback plan if canary wave fails |

---

### 5. Troubleshooting war room (agent-first)

**Triggers:**

- PagerDuty / alert webhook → Fleet Intelligence incident
- User pastes error / uploads alert YAML
- Console "Escalate to fleet" from cluster Events page
- ACS critical violation on multiple clusters

| Step | UI |
|------|-----|
| Incident shell | Timeline, affected clusters, linked alerts |
| Investigate | Agent gathers logs/events/metrics/mesh state (read-only until approved) |
| Hypothesis rank | Plan Card with ranked root causes |
| Remediation plan | Steps: GitOps revert, scale, patch policy, pipeline rerun |
| Approve & execute | Staged execution with per-step verification |
| Postmortem | Export transcript + evidence pack |

**TROUBLESHOOTING mode** (Lightspeed-aligned): higher tool iteration cap; mandatory evidence attachments.

---

### 6. GitOps fleet coordination (plan → execute)

**Triggers:**

- ApplicationSet sync failure across N clusters
- User: "Promote checkout-service v2.4 canary → prod fleet"

| Step | UI |
|------|-----|
| Fleet app map | ApplicationSets × clusters matrix |
| Diff preview | Manifest diff per cluster |
| Canary plan | Agent proposes wave order + sync windows |
| Approval | GitOps maintainers approve |
| Execute | Trigger sync / rollback via OpenShift GitOps API |
| Verify | Health checks + mesh traffic validation |

---

### 7. Pipeline operations (plan → execute)

**Triggers:**

- PipelineRun failure correlated on multiple clusters
- User: "Retry failed security scans fleet-wide"

- Fleet PipelineRun table
- Agent correlates failure (quota, SCC, storage class drift)
- Plan: fix underlying policy + rerun pipelines
- Approval → OpenShift Pipelines execution

---

### 8. Security & compliance remediation (governed agent)

**Triggers:**

- ACS violation dashboard threshold
- Compliance scan job failure (PCI/HIPAA profile)
- Audit finding linked to cluster label

| Step | UI |
|------|-----|
| Violation context | ACS + RHACM policy side-by-side |
| Remediation plan | Namespace-scoped fixes; no cluster-wide deny-by-default |
| Policy simulation | Kyverno/Gatekeeper/RHACM policy dry-run |
| Approval | Security officer role required |
| Evidence pack | PDF/JSON export for auditors |

---

### 9. Autoscaling & capacity (plan)

**Triggers:**

- Capacity alert: pending pods fleet-wide
- Scheduled review (monthly)
- User: "Right-size node pools for HCP fleet"

- Heatmap utilization per ClusterSet
- Agent plan: MachineSet / node pool / HPA adjustments
- Zero-downtime constraints highlighted
- Approval → RHACM placement or MachineSet patch

---

### 10. Service Mesh fleet operations (plan)

**Triggers:**

- mTLS strict drift detected
- Latency SLO breach multi-region
- User: "Diagnose east-west traffic failures"

- Mesh topology view (federation links)
- Agent correlates certs, gateways, telemetry
- Plan: staged VirtualService / PeerAuthentication fixes

---

### 11. Cluster lifecycle (hibernate, move, decommission)

**Triggers:**

- Cost optimization schedule
- Cluster end-of-life label applied

- Non-agentic checklist wizard
- Optional agent plan for workload evacuation order
- Approval gates for decommission (regulatory hold support)

---

### 12. Disconnected / air-gapped operations (non-agentic core)

**Triggers:**

- Mirror sync completed (admin notification)
- RAG bundle version bump available

- Offline fleet dashboard (no external deps)
- Local model indicator + corpus version
- Agent plans use only on-cluster tools and mirrored docs

---

### 13. Settings, policy, and audit (admin)

**Triggers:**

- Security team quarterly review
- Enable/disable agentic features

- Policy profile editor (auto-approve allow-list, blast radius caps)
- Role bindings for Plan Approve vs Execute
- Audit log viewer + SIEM export
- Quota (agent hours, tokens)

---

## Trigger Point Matrix

| Source | Event | Default mode | Result |
|--------|-------|--------------|--------|
| Alert webhook | Critical alert ≥3 clusters | Observe → Plan | Incident + Plan Card |
| RHACM policy | Violation | Observe | Compliance row + optional plan |
| Scheduled job | Upgrade window | Plan | Upgrade wave draft |
| User chat | Natural language request | Plan (if agent on) | Plan Card |
| Console escalation | Cluster issue | Plan | Fleet-correlated incident |
| GitOps controller | SyncFailed | Observe | Fleet app matrix highlight |
| ACS | High severity | Observe → Plan | Security remediation draft |
| Pipeline | Run failed | Observe | Pipeline correlation view |
| Compliance scan | Fail | Plan | Remediation plan |
| Admin | Enable agent | N/A | Audit acknowledgement |

---

## Roles & Permissions (UX gating)

| Role | Observe | Plan | Approve | Execute |
|------|---------|------|---------|---------|
| Fleet viewer | ✓ | | | |
| Fleet operator | ✓ | ✓ | | |
| Fleet approver | ✓ | ✓ | ✓ | |
| Fleet admin | ✓ | ✓ | ✓ | ✓ |
| Security officer | ✓ | ✓ | ✓ (security plans) | |
| Auditor | ✓ (audit only) | | | |

---

## Complementary Navigation (no silos)

```
OpenShift Console (cluster) ←→ Fleet Intelligence ←→ RHACM (governance)
         ↑                           ↑                      ↑
    Local resources            Plan Cards            Policy / placement
```

Every Plan Card links to **RHACM policy**, **OpenShift GitOps application**, and **Console resource** where applicable.

---

## Empty & disabled states

| State | UX |
|-------|-----|
| Agents disabled | Full fleet dashboards; "Enable agents" CTA for admins only |
| Insufficient RBAC | Explain missing ClusterRole; link to admin |
| Air-gapped | Banner: local inference + corpus version |
| Policy blocked | Plan Card shows deny reason; suggest manual runbook link |

---

*End of UI Workflows*
