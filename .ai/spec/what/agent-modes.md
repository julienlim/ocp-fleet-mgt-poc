# Agent Modes

Fleet Intelligence defines three agent modes — **OBSERVE**, **PLAN**, and **EXECUTE** — controlling tool access, mutation rights, and iteration depth. This file is the single source of truth for mode behavior.

## Behavioral Rules

### Mode Selection

1. Mode is resolved per request: `FleetRequest.mode` overrides session default; session default comes from `agentic.defaultMode`.

2. If `agentic.enabled` is false, all requests run as **non-agentic Observe UI** only; API returns 403 for plan/execute agent endpoints.

3. Valid enum values: `observe`, `plan`, `execute`. Default: `observe`.

### OBSERVE Mode

4. **Read-only** MCP tools and APIs. No GitOps sync, no RHACM policy apply, no pipeline create.

5. Outputs: correlated reports, dashboards, incident timelines — not executable Plans unless user escalates ("Create plan from this").

6. Default max tool iterations: **8**.

7. System persona: fleet analyst — evidence gathering, correlation, no remediation commands.

### PLAN Mode

8. Produces **Plan** objects with simulated step outcomes where simulation is available.

9. **No side effects** on managed clusters except read-only probes and dry-run APIs explicitly marked safe.

10. Default max tool iterations: **15**.

11. System persona: fleet architect — ranked hypotheses, step-by-step proposals, rollback and blast-radius analysis.

12. Every Plan MUST include `policyEvaluation` from the policy engine before surfacing to UI.

### EXECUTE Mode

13. Requires `agentic.defaultMode: execute` OR per-plan approval transitioning plan → execution.

14. Executes only **approved** plan steps, in order, respecting `dependsOn` and maintenance windows.

15. Default max tool iterations: **25** (includes verification passes).

16. On step failure: pause execution, surface rollback Plan, notify approvers.

17. Auto-execute without human approval is permitted ONLY when:
    - Action class is on `policy.autoApprove` allow-list, AND
    - Blast radius ≤ configured limits, AND
    - Policy simulation passes.

### Iteration Limit Resolution

18. Effective limit = max(mode default, `agentic.maxIterations` if set higher). Config cannot lower below mode default.

19. Final iteration forces text-only response (no further tool calls) to guarantee termination.

### Common Behavior

20. All modes share: token budget, RAG injection (version-scoped), conversation history scoped per user, quota enforcement, streaming events.

21. All modes respect RBAC: tools filtered to permitted clusters and namespaces.

22. **Skills** (install, upgrade, troubleshoot, secure, scale, lifecycle, mesh) may attach in any mode but mutation skills are inactive in OBSERVE.

23. TROUBLESHOOTING skill alignment: when incident ID present, use evidence-first protocol (alerts → metrics → logs → GitOps → ACS), matching Lightspeed TROUBLESHOOTING patterns at fleet scope.

### Mode Escalation UX

24. Users may escalate OBSERVE → PLAN with one action ("Generate plan"). PLAN → EXECUTE requires approval role.

## Configuration Surface

| Field | Default | Purpose |
|-------|---------|---------|
| `FleetRequest.mode` | `observe` | Per-request mode |
| `agentic.enabled` | `false` | Master switch |
| `agentic.defaultMode` | `observe` | Session default |
| `agentic.maxIterations` | null | Raise iteration cap |
| `policy.autoApprove` | `[]` | Allow-list for EXECUTE without per-plan approval |

## Constraints

1. **Three modes only** — no fourth mode without spec revision.
2. **EXECUTE cannot be default** on first enablement (installer wizard enforces PLAN default).
3. **Mode does not bypass RBAC** — 403 if tools request forbidden resources.
4. **Regulated profiles** may disable EXECUTE entirely via `policy.profile: regulated`.

## Planned Changes

| Key | Summary |
|-----|---------|
| OFI-210 | Per-ClusterSet mode overrides |
| OFI-220 | Maintenance-window-aware auto-pause in EXECUTE |
