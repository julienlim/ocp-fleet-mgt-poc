# Multi-Cluster Query Processing

Defines how natural-language questions are scoped, fanned out, aggregated, and synthesized across fleet members — inspired by Komodor timelines, GKE multi-cluster services, and Rancher supervisor routing.

## Behavioral Rules

### Scope Resolution

1. Every query MUST resolve to a **scope object** before tool gathering:

   ```yaml
   fleet_id: <uuid>
   clusters: [<cluster_id>, ...]   # empty = all reachable in session
   namespaces: [<name>, ...]       # empty = all allowed by RBAC
   labels: {key: value, ...}       # optional selector
   cluster_set: <name>             # optional, expands to clusters
   ```

2. Scope resolution order: explicit API parameters → UI selection → natural-language extraction → session defaults. Ambiguity MUST yield a clarifying question, not guess production clusters.

3. Natural-language scope ("prod in EU") MUST map via fleet labels and cluster sets; unresolved labels MUST list available label keys/values.

4. Maximum clusters per synchronous query is configurable (`agent_config.max_sync_clusters`, default 50). Above limit, the system MUST switch to **async job mode** with progress streaming.

### Query Pipeline Stages

5. Fleet query processing stages (logical, order fixed):

   | Stage | Purpose |
   |-------|---------|
   | 1. AuthN/AuthZ | Validate user, fleet access, scope |
   | 2. Redaction | Strip secrets/PII from prompt (see `what/security.md`) |
   | 3. Scope resolution | Build cluster list |
   | 4. Skill selection | Hybrid RAG over fleet skills |
   | 5. Agent routing | Supervisor picks specialized agent(s) |
   | 6. Tool planning | Filter tools per cluster capabilities |
   | 7. Fan-out execution | Parallel per-cluster calls with budgets |
   | 8. Aggregation | Merge, dedupe, rank anomalies |
   | 9. LLM synthesis | Narrative + structured attachments |
   | 10. Storage | Conversation + audit transcript |

6. Stages 7–8 MUST be fault-isolated per cluster: one spoke failure MUST NOT abort the entire query unless `fail_fast=true` in request.

### Fan-Out and Aggregation

7. **Read queries** — Execute independent per-cluster tool/API calls concurrently with per-cluster timeout (default 30s, max 120s).

8. **Aggregation strategies** MUST be selected based on intent:

   | Strategy | Use when |
   |----------|----------|
   | `list` | Enumerate per-cluster results |
   | `count` | Sum/count matching resources |
   | `diff` | Compare configuration across clusters |
   | `anomaly` | Highlight outliers vs fleet median |
   | `timeline` | Order events by timestamp across clusters |
   | `top-k` | Worst N clusters by metric |

9. Aggregated responses MUST include a **fleet summary** section and a **per-cluster breakdown** (collapsible in UI). Summary MUST state: clusters queried, succeeded, failed, skipped (unreachable).

10. Large result sets MUST be truncated with continuation tokens; raw dumps MUST NOT be placed in LLM context without summarization.

### Context and Token Budget

11. Fleet queries use a **hierarchical token budget**:

    - Global: model context window
    - Fleet layer: scope metadata, policy snippets, RHACS summary
    - Per-cluster cap: `agent_config.per_cluster_context_cap` (default 8% of window each, max 10 clusters worth before forced summarization)

12. Per-cluster results exceeding cap MUST be summarized by a secondary LLM call or deterministic summarizer before merge.

13. Attachments (logs, YAML, events) follow OLS rules: typed attachments with size limits per cluster.

### Delegation to Cluster-Local Lightspeed

14. When scope is exactly one cluster AND OLS is available, the supervisor MAY delegate the full query to OLS `/v1/query` with forwarded user token and attachments.

15. Delegation MUST pass fleet correlation ID for audit. OLS response MUST be wrapped with fleet metadata (cluster name, version).

16. Multi-cluster queries MUST NOT delegate entirely to OLS; fan-out is fleet agent responsibility.

### Async Jobs

17. When cluster count exceeds sync limit or estimated tool time exceeds threshold, the API returns `202 Accepted` with `job_id` and streams progress via SSE/WebSocket.

18. Job states: `Queued`, `Running`, `PartialSuccess`, `Succeeded`, `Failed`, `Cancelled`. Partial results MUST be retrievable.

19. Jobs MUST respect user cancellation; in-flight cluster calls SHOULD be aborted when possible.

### Response Format

20. Streaming events MUST include: `scope_resolved`, `agent_selected`, `cluster_started`, `cluster_completed`, `aggregation`, `token`, `approval_required`, `done`, `error`.

21. Structured attachments MAY include: `FleetHealthSummary`, `ClusterComparisonTable`, `PolicyViolationRollup`, `GitOpsDriftReport`.

## Configuration Surface

| Field Path | Type | Default | Purpose |
|------------|------|---------|---------|
| `agent_config.max_sync_clusters` | int | 50 | Sync fan-out limit |
| `agent_config.per_cluster_timeout_seconds` | int | 30 | Per-spoke timeout |
| `agent_config.per_cluster_context_cap` | float | 0.08 | Fraction of context per cluster |
| `agent_config.fail_fast` | bool | false | Abort on first spoke error |
| `agent_config.delegation.ols_enabled` | bool | true | Allow OLS passthrough |
| `agent_config.async.threshold_clusters` | int | 50 | Async job threshold |

## Constraints

1. **RBAC per cluster** — Fan-out uses the user's delegated credentials per spoke; clusters where user lacks access MUST be listed as `Forbidden`, not queried with hub admin.

2. **No unbounded fan-out** — Hard max clusters per job (`fleet_config.limits.max_clusters_per_job`, default 500).

3. **Deterministic aggregation** — Count/diff strategies MUST be reproducible; LLM only narrates, does not invent counts.

4. **Clock skew** — Timeline aggregation MUST use server timestamps from API objects, not agent host time.

## Planned Changes

| Key | Summary |
|-----|---------|
| FLEET-140 | ML-based anomaly detection across fleet metrics |
| FLEET-141 | Saved fleet queries / dashboards |
| FLEET-142 | Cross-cluster trace correlation (OTel) |
