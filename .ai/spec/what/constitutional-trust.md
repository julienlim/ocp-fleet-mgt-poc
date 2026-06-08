# Constitutional Trust

Policy-as-code for every agent action—auditable against declared values, not only RBAC role bindings.

## Behavioral Rules

### Constitution documents

1. Each **PersonaPack** and **Skill** MUST ship with a machine-readable **Constitution** (`FleetConstitution` CR or embedded bundle) declaring:
   - `never` — absolute prohibitions (e.g., delete production namespaces, exfiltrate data, call unapproved endpoints)
   - `requireApproval` — action classes needing human approval (destructive, data-loss, production mutation)
   - `allowedTools` — MCP tool allowlist
   - `allowedClusters` — partition/label selectors
   - `maxBlastRadius` — cluster/namespace caps per proposal

2. Constitutions are **versioned**; persona runs record `constitutionVersion` in audit.

3. Customers MAY overlay **organizational constitutions** that tighten (never loosen) vendor defaults.

### Policy engine

4. An **agent-aware policy engine** (OPA/Rego-compatible) evaluates:
   - At **admission**: proposal submit, tool call request, skill load
   - At **runtime**: executor step before apply

5. Policy violations MUST block with structured denial: rule ID, human-readable reason, remediation hint.

6. **Destructive actions** (delete, drain with workload eviction, decommission, data volume removal) MUST always require human approval regardless of auto-approve rules.

### Risk and cost on every proposal

7. Every Plan/Proposal MUST include:
   - `riskScore` (0–100) with factor breakdown (blast radius, data impact, reversibility, production tier)
   - `estimatedTokenCost` (input + output + tool overhead)
   - `estimatedDuration` and `estimatedDollarCost` when Cost Management data available

8. UI/CLI/API MUST display risk and token estimate before approval; high risk (>70) requires simulation when enabled.

### Audit and tamper evidence

9. Every policy decision (allow/deny) emits **tamper-evident** audit event with constitution rule reference.

10. Audit export MUST support queries: "all runs where agent considered delete but did not execute."

### Red-team ensemble

11. Optional **Adversarial PersonaPack** continuously probes: prompt injection channels, privilege escalation via skills, approval bypass, constitution gaps.

12. Findings MUST auto-generate Draft proposals to patch gaps; never auto-apply.

## Acceptance Scenarios

- Agent proposes namespace delete in prod → blocked at admission with `never` rule citation.
- Low-risk GitOps PR in dev with auto-approve contract → executes with full audit chain.
- Constitution version bump → personas reload; in-flight sessions finish under prior version logged.

## Constraints

- Constitutional rules cannot be disabled in regulated landing-zone templates.
- Break-glass bypass requires enhanced audit tier and optional second approver.
