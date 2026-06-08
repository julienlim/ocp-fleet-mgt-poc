# Cluster Nervous System

Always-on agent ensembles that maintain a live world model of fleet health and propose actions from anomalies—not from humans opening tickets.

## Behavioral Rules

### Ensemble personas (watchdogs)

1. Fleet Intelligence MUST support **PersonaPacks**—bundled agent ensembles with distinct mandates:
   - **SRE Watchdog** — availability, SLO burn, operator health, upgrade readiness
   - **Security Guardian** — ACS findings, policy violations, drift with security impact
   - **Cost Analyzer** — idle capacity, right-sizing, token/inference spend, landing-zone cost anomalies

2. PersonaPacks run **continuously** on configured intervals and event triggers (alert, ACS sync, GitOps OutOfSync, metric threshold).

3. Each persona maintains a **world model slice** (cluster graph, workload health, policy posture, cost index) reconciled from inventory, observability backends, GitOps, ACS, and OpenShift Cost Management where deployed.

4. Anomalies MUST spawn **Proposal** CRs (Plans) automatically when `agentMode` allows; default is `Draft` pending human review unless a reflex contract applies (post-MVP).

### Reactive → anticipatory

5. Personas MUST support **predictive signals**: trend-based SLO exhaustion, capacity runway, upgrade skew risk, recurring failure patterns from memory flywheel.

6. Proposals triggered by personas MUST cite **anomaly ID**, detection method, and confidence—not only LLM narrative.

7. **Sub-second read path:** read-only analysis (inventory query, drift summary, hypothesis) SHOULD achieve time-to-first-useful-token under 1s via warm pools (see `how/agent-runtime.md`).

### Recovery strategies

8. When healing is involved, proposals MUST include a **recovery strategy** derived from diagnosis:
   - `contain` — isolate blast radius (quarantine, scale-to-zero, traffic shift)
   - `restore` — rollback GitOps revision, revert config, drain/cordon
   - `remediate` — patch, upgrade, policy fix
   - `optimize` — right-size, reschedule, autoscale adjustment

9. Recovery steps MUST map 1:1 to diagnosis evidence IDs; unsupported healing paths labeled `experimental`.

### Scope

10. Personas respect **partition boundaries**; cross-partition correlation is read-only unless federation enabled.

11. Workload coverage: containers, OpenShift Virtualization VMs, OpenShift Serverless, OLM operators, Hosted Control Planes, Service Mesh dataplane.

## Acceptance Scenarios

- SLO burn on 3 clusters → SRE Watchdog creates Draft plan with `contain` then `remediate` steps within 60s of detection.
- Cost Analyzer detects 40% idle nodes in partition → proposal includes savings estimate and risk score.
- Persona disabled for partition → no automatic proposals; inventory still updates.

## Planned Changes

| Key | Summary |
|-----|---------|
| FI-PLANNED-CNS-001 | Federated persona coordination across regional hubs |
| FI-PLANNED-CNS-002 | Meta-agent for hub self-health and operator upgrades |
