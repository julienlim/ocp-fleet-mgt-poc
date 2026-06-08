# Skills and PersonaPacks

Agent capabilities packaged for fleet operations—compatible with [Agent Skills](https://agentskills.io/) format.

## Behavioral Rules

### Skill format

1. Fleet skills MUST be **Agent Skills compatible** (`SKILL.md` manifest, metadata, instructions, tool declarations).

2. Skill metadata includes:
   - `name`, `version`, `description`
   - `labels`: `fleet.skill/<domain>` (upgrade, gitops, pipelines, security, mesh, hcp, cost, migration, backup)
   - `openshiftVersions[]` supported skew
   - `constitutionRef` — bound constitution document
   - `riskClass` default for proposals spawned by skill

3. Skills ship as OLM-bundled ConfigMaps or container sidecars; air-gap mirrors include skill packs per OpenShift version.

### PersonaPacks

4. **PersonaPack** bundles: constitution + skills + default schedules + world-model collectors.

5. Built-in PersonaPacks (minimum):
   - `sre-watchdog`, `security-guardian`, `cost-analyzer`, `delivery-assistant`, `lifecycle-operator`

6. Customers MAY import custom PersonaPacks subject to constitution validation.

### Skill domains (full vision)

| Domain | Examples |
|--------|----------|
| Lifecycle | Install advisory, upgrade waves, HCP day-2, import/decommission |
| GitOps | Drift, ApplicationSet promotion, self-heal PR |
| Pipelines | TaskRun failure, promotion fix, Developer Hub pipeline correlation |
| Security | ACS remediation, policy violation bulk fix, PSA hardening |
| Mesh | Revision skew, mTLS, canary traffic |
| Capacity | Carpenter, cluster autoscaler, HPA/VPA, Serverless concurrency |
| Cost | OpenShift Cost Management insights, right-sizing, orphaned resources |
| Data protection | OADP backup/restore validation, DR readiness |
| Migration | Migration Toolkit for OpenShift wave planning |
| Observability | SLO curation, alert tuning, dashboard promotion |

### Routing

7. Skill selection uses hybrid retrieval: intent → labels → RAG → constitution filter.

8. Warm skill sidecars pre-loaded for sub-second read paths on hot skills (inventory, drift, troubleshoot).

## Acceptance Scenarios

- Custom skill with invalid constitution → rejected at PersonaPack install.
- Upgrade skill on 4.14 cluster pulls version-matched skill variant.
- Skill invocation appears in trace with `skillId` and `version`.

## Constraints

- Mutating skills disabled when `agentMode=advisory`.
- Third-party skills require signed bundle in regulated templates.
