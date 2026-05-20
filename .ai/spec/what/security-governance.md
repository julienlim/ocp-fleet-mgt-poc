# Security and Governance

## Behavioral Rules

### Authentication & Authorization

1. All API requests authenticate via Kubernetes OIDC/token on the hub; same identity model as ACM.

2. RBAC resources: `fleetagents`, `fleetworkflows`, `fleetplans`, `fleetapprovals`. Verbs scoped by landing zone label selectors.

3. Tool calls use **user impersonation** token to member clusters; no stored cluster admin kubeconfig in user workflows unless break-glass role.

### Policy Gates

4. Before **propose** export and **execute**, evaluate ACM policies (ConfigurationPolicy, GovernancePolicy) for affected clusters.

5. Gate failure returns structured violations with policy name, cluster, and remediation doc link.

6. Deny-by-default for execute in `production` landing zone labels unless `fleet.execute.production` granted.

### Data Protection

7. Secrets, tokens, and kubeconfig fragments are redacted from prompts and transcripts via regex and field blocklist.

8. Transcripts stored in hub Postgres with encryption at rest; retention per `transcripts.retention_days`.

9. Optional **no-transcript** mode for regulated landing zones (advise still works; only aggregate metrics logged).

### Audit

10. Immutable audit event per: plan created, proposal submitted, approval granted/denied, step executed, rollback initiated.

11. Audit export format: JSON Lines, compatible with OpenShift logging stack forwarding.

### Supply Chain

12. Fleet Agent container images signed; deployed via OLM on hub with pinned channel.

13. Skills/playbooks loaded from signed bundles; unsigned bundles rejected in production landing zones.

## Constraints

1. Agent cannot disable or weaken ACM policies.

2. LLM prompts never include full Secret objects.

3. Cross-landing-zone data access forbidden without role.

## Planned Changes

| Key | Summary |
|-----|---------|
| FA-0600 | SOX-style separation of duties on approvals |
| FA-0610 | Customer-held encryption keys for transcript store |
