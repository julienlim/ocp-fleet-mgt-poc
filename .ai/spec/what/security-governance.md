# Security & Governance

## Behavioral Rules

### Red Hat Advanced Cluster Security

1. Critical and important ACS findings MUST appear in fleet security inbox within 5 minutes of hub sync (SLO).

2. Remediation proposals MUST map finding → Kubernetes object → recommended fix with CVE/advisory reference when applicable.

### ACM Policy

3. Policy violations aggregated by policy name, severity, and cluster count.

4. Bulk remediation proposals MUST be shardable by cluster sets to respect rate limits.

### Configuration Drift

5. Drift compares: ACM policies, optional Git declared state, optional OPA/Kyverno reports (when present on platform), and landing zone baselines.

6. Drift severity: `info`, `warn`, `critical` based on security or compliance impact classifiers.

7. Reconcile proposals MUST show side-by-side diff and affected cluster list.

### Compliance and Identity

8. SPIFFE/SPIRE deployment status reported when SPIRE operator detected; no mandate to install.

9. Audit logs for security proposals MUST include finding ID and policy template version.

## Constraints

- Security execute proposals require `security-approver` role or four-eyes in regulated templates.
- No auto-execute for `critical` ACS findings without explicit `FleetAgentConfig` rule (default deny).
