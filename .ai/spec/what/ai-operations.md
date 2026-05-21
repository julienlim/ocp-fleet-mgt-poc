# AI Operations (Audit, Tokens, Transparency)

## Behavioral Rules

### Transparency Notices

1. Enablement MUST display jurisdiction-specific notice (`EU`, `US`, `APAC`, `CUSTOM` templates).

2. Notice acceptance stored as `FleetAuditEntry` type `TransparencyAck` with user, version, locale.

3. Re-notice required when template version increments.

### Purpose and Data Minimization

4. Each agent session MUST declare `purpose`: `troubleshooting` | `lifecycle` | `optimization` | `security` | `delivery` | `general`.

5. Data not required for purpose MUST NOT be sent to LLM (enforced by attachment allowlist per purpose).

6. PII/secret redaction uses Intelligent Assistant query filters; fleet layer adds fleet-wide regex pack.

### Audit Ledger

7. Every model call logs: `sessionId`, `proposalId`, provider, model, tokens in/out, tool calls (name, args hash, result hash), latency.

8. Every human action logs: approve, reject, execute, halt, rollback, override.

9. Ledger is **append-only**; tamper-evident checksum per entry (implementation detail in how/).

10. Export API supports time range, tenant, cluster, user filters for eDiscovery.

### Token Usage Reporting

11. Reports available: per user, per team (RBAC group), per cluster, per tenant, per purpose tag.

12. Quota exceeded returns HTTP 429 with retry-after; UI shows remaining budget.

13. Hub-level and cluster-level quotas supported (inherits Intelligent Assistant quota model).

### Transcripts

14. Transcripts opt-in per tenant; default off in regulated templates.

15. Transcripts linked to proposals; retention follows `FleetAgentConfig.spec.auditRetention`.

### Regulatory Alignment

16. System MUST support customer-configured **lawful basis** and **DPIA reference** fields on tenant config (metadata only, not legal advice).

17. Right-to-erasure requests mark user PII in ledger as redacted while preserving action integrity hashes.

## Constraints

- No model training on customer data (contractual + technical egress controls).
- Air-gap: audit and tokens stored on-cluster PVC or customer S3-compatible store.
