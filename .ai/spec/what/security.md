# Security

## Behavioral Rules

1. TLS 1.2+ for all endpoints; FIPS-validated crypto modules on FIPS clusters.

2. Authentication via Kubernetes OIDC/service account tokens; integration with OpenShift OAuth where deployed.

3. Authorization via RBAC + RHACM managed cluster RBAC; fleet roles are namespace-scoped on hub.

4. MCP tools inherit user token; no elevated cluster access without explicit impersonation header (audited).

5. Query redaction filters (regex) applied before LLM prompts — secrets, tokens, private keys.

6. Tool approval workflow mirrors Lightspeed: `never`, `always`, `tool_annotations` per `FleetIntent`.

7. Tenant isolation: multi-tenant hubs partition data by `tenantId` label on all CRs and audit events.

8. Air-gapped: no outbound telemetry; model weights and RAG from mirrored registries only.

## Constraints

- `OldType` TLS profile rejected.
- Credentials only via file mounts or Secrets; never in Plan CR spec fields.
