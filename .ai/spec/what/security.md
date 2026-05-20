# Security

RBAC, credential brokering, RHACS integration, audit, FIPS — extending OLS security for fleet scale.

## Behavioral Rules

### Authentication

1. Users authenticate via OpenShift OAuth on the hub (or corporate IdP federated to hub). API requests carry OAuth access token or Kubernetes token where supported.

2. Service-to-service calls use mTLS or Kubernetes SA tokens with bounded roles.

3. Spoke access MUST use **delegated identity**: user's token exchanged per cluster via `--as` style impersonation or RHACM cluster proxy; hub admin MUST NOT be default for user queries.

### Authorization

4. Fleet RBAC roles (minimum):

   | Role | Capabilities |
   |------|----------------|
   | `fleet_viewer` | ASK, TROUBLESHOOT read, all clusters user can read on spokes |
   | `fleet_operator` | + REMEDIATE with approval |
   | `fleet_admin` | + config, membership, break-glass |
   | `fleet_auditor` | read audit/transcripts only |

5. Kubernetes RBAC on hub and each spoke MUST be enforced on every tool call; forbidden clusters appear in results as errors.

6. Virtual resource `/fleet-access` on hub MUST gate fleet API entry (OLS `/ols-access` pattern).

### Credential Brokering

7. Spoke kubeconfigs/tokens MUST be stored encrypted at rest (Kubernetes secrets + KMS optional).

8. Credentials MUST NEVER appear in: LLM prompts, tool args logged at info level, metrics labels, or client-visible errors.

9. Token lifetime MUST be minimized; refresh on sync, revoke on cluster removal.

10. **[PLANNED: FLEET-180]** — Workload identity federation for ROSA/ARO/Azure/GCP without long-lived secrets.

### RHACS and Security Context

11. When RHACS is integrated, troubleshooting prompts MUST include for in-scope deployments: highest deployment risk, top violations, affected clusters.

12. REMEDIATE on workloads with critical ACS violations MUST require explicit acknowledgment in approval UI.

13. Security agent recommendations MUST NOT disable SCC/PSA protections without policy exception.

### Data Protection

14. Regex redaction filters (OLS-compatible) apply to user prompts and tool outputs before LLM.

15. Transcripts and feedback MUST be opt-in, off by default, scoped per fleet tenant.

16. **Data residency** — `security.data_residency.region` MUST pin LLM inference and storage; cross-region calls denied when set.

### TLS and FIPS

17. TLS 1.2+ everywhere; `Old` cipher profiles rejected.

18. FIPS-enabled clusters MUST use FIPS-validated crypto modules in agent images.

19. MCP and LLM connections honor `extra_ca` and cluster `Proxy` config.

### Tool and Supply Chain Security

20. MCP servers MUST be allowlisted; arbitrary URL registration requires `fleet_admin`.

21. Container images for agents MUST be signed (cosign) and scanned; vulnerable images block deploy [PLANNED].

22. Tool args matching sensitive patterns (tokens, private keys) MUST be blocked pre-execution (OLS-1797 parity).

## Configuration Surface

| Field Path | Type | Default | Purpose |
|------------|------|---------|---------|
| `security.auth.module` | enum | `openshift` | Auth backend |
| `security.delegation.impersonate` | bool | true | User token on spokes |
| `security.redaction.filters[]` | list | [] | Regex redaction |
| `security.audit.retention_days` | int | 365 | Audit retention |
| `security.data_residency.region` | string | "" | Residency enforcement |
| `security.transcripts.enabled` | bool | false | Transcript capture |

## Constraints

1. **Fail closed** — AuthZ failure denies; no anonymous fleet access except health/metrics.

2. **Least privilege hub SA** — Automation SA cannot read all spoke secrets by default.

3. **Audit immutability** — Audit records append-only; no user API to delete audit (only admin retention job).

## Planned Changes

| Key | Summary |
|-----|---------|
| FLEET-180 | Cloud workload identity for spokes |
| FLEET-181 | Cosign policy for agent releases |
| FLEET-182 | Confidential computing for transcript store |
