# Lifecycle Operations

## Behavioral Rules

### Install and Import

1. Install guidance agents produce **checklists** and prerequisite proposals; they do not bypass ACM import flows.

2. Pre-flight MUST validate: network, DNS, pull secrets (air-gap), worker capacity, FIPS mode, and entitlement.

### Upgrade

3. Upgrade proposals MUST specify: target version, ordered waves, canary cluster IDs, pre/post health checks, and rollback version.

4. Concurrent upgrades on shared infrastructure (same vCenter, same cloud account) MUST be flagged as blast-radius warnings.

5. Zero-downtime upgrades MUST include: PDB respect checks, maxUnavailable analysis, and optional SLO gate definitions.

6. Version-aware documentation MUST be pulled from Intelligent Assistant RAG matching target cluster version.

### Scale and Decommission

7. Scale proposals MUST list dependent workloads and HCP node pools separately.

8. Decommission requires explicit `confirmDestroy` approval field and 24h minimum cooldown for prod environments (configurable).

### Hosted Control Planes

9. HCP upgrade proposals MUST sequence control plane before node pools unless hotfix path documented in skill.

10. Management cluster health MUST pass before hosted cluster wave starts.

## Health Gates (wave promotion)

| Gate | Default |
|------|---------|
| API availability | Required |
| ClusterOperator healthy | Required |
| Critical alerts firing | Block |
| GitOps sync (if app selected) | Warn/Block configurable |
| ACS critical findings | Block in regulated |

## Constraints

- Rollback proposal auto-generation on gate failure (see system-overview rule 15).
- Maintenance windows: proposals outside window cannot execute without override role.
