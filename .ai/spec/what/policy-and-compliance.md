# Policy and Compliance

## Behavioral Rules

1. Every Plan passes **policy evaluation** before `pending_approval`: Kyverno, Gatekeeper, and RHACM policies as configured.

2. **Blast radius limits** (default): max 10 clusters, max 50 namespaces per plan; configurable down only by admin.

3. **Regulatory profiles**:
   - `standard` — default enterprise
   - `regulated` — disables auto-approve, requires ticket ID, 2-person approval for EXECUTE
   - `airgap` — blocks external LLM endpoints

4. **Auto-approve allow-list** entries are action-class strings (e.g., `gitops.sync.singleApp`, `report.generate`) — never wildcards across all mutations.

5. **Maintenance windows** encoded as RHACM policies or FleetIntent schedules; EXECUTE steps outside window pause automatically.

6. **Data residency**: steps targeting clusters with mismatched `dataResidency` label are rejected.

7. Audit events are **append-only**, retained per `audit.retentionDays` (minimum 365 for regulated).

8. SIEM export: syslog, HTTPS webhook, or object storage with signed payloads.

9. **Segregation of duties** enforced via ClusterRoleBindings templates shipped with operator.

## Constraints

- Policy engine failure → fail closed (plan blocked).
- Emergency override requires `fleet-intelligence/emergency` role and post-incident review flag.
