# Tools (MCP)

Fleet-scoped and per-cluster MCP tool integration — extending OLS `what/tools.md` with multi-cluster routing, blast radius, and gateway patterns from Rancher AI MCP.

## Behavioral Rules

### MCP Architecture

1. Two tool layers:

   | Layer | Scope | Examples |
   |-------|-------|----------|
   | **Fleet tools** | Hub + aggregated spokes | `fleet_list_clusters`, `fleet_compare_resources`, `fleet_policy_status` |
   | **Cluster tools** | Single spoke via gateway | `k8s_get_pod`, `oc_logs`, `prometheus_query` |

2. All cluster tools MUST accept `cluster_id` parameter (required). Fleet tools MUST NOT accept ambiguous cluster inference from LLM.

3. MCP gateway is the single egress point for agents. Agents MUST NOT connect directly to spoke MCP servers except via gateway routing table.

### MCP Server Configuration

4. MCP servers are registered in `mcp_gateway.servers[]` with: `name`, `url`, `scope` (`fleet`|`cluster`|`both`), `toolsets[]`, `timeout`, `headers`.

5. Header resolution modes (same as OLS):
   - `"kubernetes"` — user's bearer token for target cluster (brokered)
   - `"hub"` — hub service account with bounded RBAC
   - `"client"` — client-provided header per request
   - file path — literal at load time

6. Failed header resolution for a server MUST skip that server, not fail the query.

7. Duplicate tool names across servers: fleet-prefixed names win; otherwise first-seen wins with warning log.

### Tool Gathering and Filtering

8. Tool gathering MUST be fault-isolated per MCP server.

9. Hybrid RAG tool filtering (optional) applies to fleet + cluster tool descriptions with per-request query embedding.

10. Tools MUST be filtered by: active mode, cluster capabilities, operator presence, and `min_ocp_version`.

11. When filtering fails, fall back to full tool list for allowed mode (never empty set due to filter error).

### Multi-Cluster Execution

12. Fleet tools that fan out internally MUST respect `agent_config.max_sync_clusters` and per-cluster timeouts.

13. Cluster tools invoked N times for N clusters MUST run concurrently with per-call credential exchange.

14. Tool results MUST include metadata: `cluster_id`, `cluster_name`, `duration_ms`, `status`.

### Token Budget

15. Fleet queries use extended tool budget: default 35% of context window for tool traffic (configurable `tool_budget_ratio`, range 0.15–0.65).

16. Per-round cap and 3-tier truncation follow OLS rules (`what/query-processing` in lightspeed-service).

17. Cross-cluster raw YAML aggregate MUST be summarized before injection if over per-cluster cap.

### Tool Approval

18. Approval strategies extend OLS:

   | Strategy | Behavior |
   |----------|----------|
   | `never` | Execute immediately |
   | `always` | All mutating tools |
   | `tool_annotations` | Respect MCP `readOnlyHint` |
   | `blast_radius` | L2+ requires approval (default for REMEDIATE) |

19. Fleet mutating tools MUST include human-readable **impact summary**: clusters, resource kinds, counts.

20. Approval is streaming-only; timeout default 600s; state ephemeral per process.

21. Rejected approval returns non-retryable tool error to LLM.

### Built-In Fleet Toolsets (Normative Minimum)

22. **Core fleet toolset** (no extra operators):

    - `fleet_list_clusters`
    - `fleet_get_cluster`
    - `fleet_query_resources` — list/get with label selector across scope
    - `fleet_events` — warning+ events in window
    - `fleet_compare` — field-by-field diff for named GVK

23. **ACM toolset** (requires RHACM):

    - `fleet_placement_decisions`
    - `fleet_policy_compliance`
    - `fleet_manifestwork_status`

24. **ACS toolset** (requires RHACS):

    - `fleet_security_violations`
    - `fleet_deployment_risk`

25. **GitOps toolset**:

    - `fleet_application_health`
    - `fleet_gitops_drift`

26. **[PLANNED: FLEET-160]** — Cloud toolsets (AWS/Azure/GCP) behind optional MCP servers.

### Skills

27. Fleet skills live in `agent_config.skills.dir` with front matter: `modes`, `toolsets`, `scope_labels`, `operators_required`.

28. Skill match uses hybrid RAG; matched skill replaces generic supervisor prompt for that turn.

## Configuration Surface

| Field Path | Type | Default | Purpose |
|------------|------|---------|---------|
| `mcp_gateway.servers[]` | list | [] | MCP registrations |
| `mcp_gateway.tool_budget_ratio` | float | 0.35 | Context fraction for tools |
| `mcp_gateway.filtering.enabled` | bool | true | Hybrid RAG filtering |
| `mcp_gateway.filtering.threshold` | float | 0.01 | Min similarity |
| `tools_approval.strategy` | enum | `blast_radius` | Approval mode |
| `tools_approval.approval_timeout` | int | 600 | Seconds |

## Constraints

1. **Hub token is not god mode** — `"hub"` headers MUST use dedicated SA with least privilege; user mutations use user-delegated tokens.

2. **No write in TROUBLESHOOT** — Mutating tool annotations MUST be stripped or blocked in TROUBLESHOOT/ASK modes.

3. **Retry policy** — Same as OLS: 2 retries, exponential backoff, 220-char error truncation in tool results.

4. **TLS** — All MCP connections verify TLS with configurable CA bundle; mTLS supported for gateway.

## Planned Changes

| Key | Summary |
|-----|---------|
| FLEET-160 | Optional cloud provider MCP modules |
| FLEET-161 | MCP catalog operator integration for tool lifecycle |
| FLEET-162 | Block sensitive tool args (OLS-1797 parity) |
