# Security

## Behavioral Rules

1. **Authentication:** Hub OpenShift OAuth; service accounts for automation with scoped roles.

2. **RBAC roles:**
   - `fleet-admin`: configure CR, partitions, integrations
   - `fleet-approver`: approve/deny plans
   - `fleet-operator`: create plans, sessions; cannot approve (default)
   - `fleet-viewer`: read inventory and plans
   - `fleet-auditor`: read audit, export; no plan create

3. **Agent service account** distinct from human users; tool calls attributed to `agent:fleet-intelligence` with initiating user reference.

4. **MCP tool gateway** allowlists tools per partition profile (`troubleshoot`, `gitops`, `upgrade`).

5. **mTLS** between hub services and optional LLM sidecar.

6. **Policy-driven remediation** requires policy pre-check pass **and** human approval unless `PolicyContract` CR documents auto-approve for specific action/class (post-MVP).

7. **Configuration drift** detection read-only; remediation through GitOps or approved sync.

8. **SPIFFE/SPIRE:** when present, plans reference identity failures; no SPIRE server management in MVP.

9. **Air-gap:** no outbound calls from agent executor except configured cluster endpoints and internal LLM.

10. **Secrets:** pulled from Kubernetes secrets; never embedded in prompts; redaction filter applied pre-LLM.

11. **Break-glass** approvals notify configured webhook within 60 seconds.

12. **Pen test scope:** approval bypass, tool injection, cross-partition access annually.

## FIPS

13. When hub FIPS enabled, TLS 1.2+, FIPS-approved crypto modules for audit signing.

## Acceptance

- User with viewer role receives 403 on approve
- Tool not in allowlist returns `ToolDenied`
- Cross-partition plan reference rejected at admission
