# Red Hat OpenShift Multi-Cluster Agentic Workflows — Specifications

These specs define requirements, behaviors, and architecture for **Fleet Agent** (working name): multi-cluster agentic operations for Red Hat OpenShift. They are organized into two layers:

- **[`what/`](what/README.md)** — Behavioral rules: WHAT the system must do and WHY. Technology-neutral, testable assertions.
- **[`how/`](how/README.md)** — Architecture specs: HOW the implementation is structured. Module boundaries, data flow, integration points.

## Scope

These specs cover the **Fleet Agent control plane** (hub-deployed service, APIs, workflow engine, optional UI plugin). They reference but do not duplicate:

- OpenShift Console
- Red Hat Advanced Cluster Management (ACM)
- OpenShift Lightspeed / Red Hat OpenShift Intelligent Assistant
- OpenShift GitOps, OpenShift Pipelines, OLM

## Audience

Platform engineers, AI agents, and architects implementing or reviewing Fleet Agent.

## Quick Start

| I want to… | Read |
|------------|------|
| Understand the product | `what/system-overview.md` |
| Define agent behavior | `what/agent-modes.md` + `what/workflow-engine.md` |
| Fleet inventory rules | `what/fleet-inventory.md` |
| Security & governance | `what/security-governance.md` |
| Operational domains | `what/operational-domains.md` |
| API contracts | `what/api.md` |
| Navigate implementation | `how/project-structure.md` |
| Integration wiring | `how/integrations.md` |
| UI & triggers | `../docs/UI-WORKFLOWS.md` (product doc) |

## Conventions

- `[PLANNED: FA-XXXX]` — planned capability not yet implemented
- **Landing zone** — fleet partition with inherited baselines
- **Plan** — structured, versioned artifact: steps, evidence, risks, rollback
- **Proposal** — plan + intended mutations (diffs) awaiting approval
- Modes: **Advise** | **Propose** | **Execute**

## Related Documents

| Document | Path |
|----------|------|
| PRFAQ | `docs/PRFAQ.md` |
| Requirements | `docs/REQUIREMENTS.md` |
| UI workflows & triggers | `docs/UI-WORKFLOWS.md` |
