# Agent Modes

Defines supervisor and specialized agent behavior, iteration limits, and safety envelopes — aligned with OLS ASK/TROUBLESHOOTING and Rancher ReAct agents.

## Behavioral Rules

### Mode Catalog

1. Four primary modes (request-level, overridable by policy):

   | Mode | Purpose | Tool iterations (default) | Mutations |
   |------|---------|---------------------------|-----------|
   | `ASK` | Product/docs, explain concepts | 3 | None |
   | `TROUBLESHOOT` | Diagnose incidents fleet-wide | 8 | Read-only tools only |
   | `REMEDIATE` | Apply fixes with approval | 12 | Allowed with policy + approval |
   | `PROVISION` | Bootstrap clusters, GitOps | 15 | Highly restricted templates |

2. Mode MUST be explicit in API request (`mode` field). Default is `ASK` unless UI context is incident channel (default `TROUBLESHOOT`).

3. Mode escalation (ASK → REMEDIATE) MUST require user confirmation in UI or explicit `mode_upgrade_token` from prior approval.

### Supervisor Routing

4. The supervisor MUST classify intent into domains: `kubernetes`, `openshift-platform`, `networking`, `storage`, `gitops`, `security`, `upgrade`, `machine`, `observability`, `cloud`.

5. Multiple specialized agents MAY run in parallel for compound questions; supervisor merges with conflict resolution (prefer security agent on policy conflicts).

6. Routing hints MUST use: user mode, scope size, detected operators, and keywords — not LLM-only routing for safety-critical classification.

7. **[PLANNED: FLEET-150]** — Learned routing from feedback without bypassing policy engine.

### Specialized Agents

8. Each specialized agent MUST declare: `agent_id`, `supported_modes`, `toolsets`, `min_ocp_version`, `required_operators`.

9. Agents MUST use the same MCP gateway and credential broker; no direct kubeconfig in agent memory.

10. Agent system prompts MUST include: fleet scope, deployment model warnings, version band, and active governance policies summary.

### Iteration and Loop Control

11. Each tool-calling round counts as one iteration. Mode defaults apply unless `max_iterations` override is set per request (cannot exceed policy max).

12. Infinite loops MUST be prevented: duplicate tool call with identical args within 2 rounds MUST abort with `LoopDetected` error to user.

13. When iteration budget is exhausted, agent MUST return best-effort answer with `incomplete: true` and list pending investigations.

### REMEDIATE and PROVISION Guardrails

14. `REMEDIATE` mutations MUST pass:
    - Policy pre-check (Kyverno/ACM)
    - Blast-radius classification
    - Approval workflow when required (`what/tools.md`)

15. **Blast-radius classes**:

    | Class | Examples | Approval |
    |-------|----------|----------|
    | `L0` | get/list/describe | Never |
    | `L1` | rollout restart, scale, annotate | Policy-dependent |
    | `L2` | delete pod, patch deployment | Usually required |
    | `L3` | delete namespace, node drain | Always required |
    | `L4` | cluster upgrade, RBAC change | Always + second approver [PLANNED] |

16. `PROVISION` MUST only invoke **approved templates** (ClusterDeployment, Application, Policy) — no free-form create of cluster-scoped resources.

17. GitOps-first: REMEDIATE on GitOps-managed objects MUST offer sync/PR path before direct patch when `governance.gitops_first=true`.

### Conversation and Memory

18. Fleet conversations are keyed by `(user_id, fleet_id, conversation_id)`. Cluster scope MAY change between turns but MUST be recorded per turn.

19. Prior turn tool results MAY be compressed into summaries (same as OLS history compression) with per-cluster partitions preserved.

20. Users MUST NOT access other users' conversations across the fleet hub.

## Configuration Surface

| Field Path | Type | Default | Purpose |
|------------|------|---------|---------|
| `agent_config.modes.ASK.max_iterations` | int | 3 | ASK iteration cap |
| `agent_config.modes.TROUBLESHOOT.max_iterations` | int | 8 | Troubleshoot cap |
| `agent_config.modes.REMEDIATE.max_iterations` | int | 12 | Remediation cap |
| `agent_config.modes.PROVISION.max_iterations` | int | 15 | Provision cap |
| `agent_config.supervisor.agents[]` | list | built-in | Agent registry |
| `agent_config.supervisor.parallel_agents` | int | 3 | Max concurrent agents |

## Constraints

1. **Mode ceiling** — RBAC MAY cap user to `ASK` only regardless of request.

2. **No cross-mode tool bleed** — ASK mode MUST NOT expose mutating tools even if LLM requests them.

3. **Audit** — Every iteration logs: agent_id, tools called, clusters touched, mode, approval_id.

## Planned Changes

| Key | Summary |
|-----|---------|
| FLEET-150 | Feedback-driven supervisor routing |
| FLEET-151 | Dual-control approval for L4 |
| FLEET-152 | Runbook-as-skill with mode=REMEDIATE |
