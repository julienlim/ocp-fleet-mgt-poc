# Observability

Metrics, logging, transcripts, and fleet-wide timelines — Komodor-inspired operational visibility.

## Behavioral Rules

### Metrics (Prometheus)

1. Expose `/metrics` with at minimum:

   | Metric | Type | Labels |
   |--------|------|--------|
   | `fleet_agent_api_requests_total` | counter | `path`, `method`, `status` |
   | `fleet_agent_api_duration_seconds` | histogram | `path` |
   | `fleet_agent_queries_total` | counter | `mode`, `status` |
   | `fleet_agent_query_duration_seconds` | histogram | `mode`, `sync` |
   | `fleet_agent_clusters_touched` | histogram | `mode` |
   | `fleet_agent_spoke_calls_total` | counter | `cluster_id`, `status` |
   | `fleet_agent_tool_calls_total` | counter | `tool`, `server` |
   | `fleet_agent_tool_failures_total` | counter | `tool`, `reason` |
   | `fleet_agent_llm_tokens_total` | counter | `provider`, `model`, `direction` |
   | `fleet_agent_policy_denials_total` | counter | `engine`, `rule` |
   | `fleet_agent_membership_clusters` | gauge | `status` |

2. `cluster_id` on metrics MUST be low-cardinality safe: use hashed ID or limit exemplars to traces only.

3. Grafana dashboards SHOULD ship for ACM observability integration [PLANNED].

### Logging

4. Structured JSON logs with: `request_id`, `correlation_id`, `user`, `fleet_id`, `mode`, `agent_id`.

5. Sensitive headers redacted (Authorization, Cookie, Set-Cookie).

6. Tool args logged at debug only; info logs contain tool name + cluster_ids + status.

### Transcripts and Feedback

7. Transcripts opt-in; contain redacted prompts, tool summaries (not raw secrets), final answer.

8. Feedback: thumbs + optional text; forwarded to Insights when enabled (OLS pattern).

9. Transcripts partitioned by fleet tenant; retention configurable.

### Fleet Timeline

10. For TROUBLESHOOT/REMEDIATE, build a **fleet timeline** artifact merging per-cluster events (Warning+), GitOps sync times, and change records in the query window.

11. Timeline MUST be sortable by time and filterable by cluster.

12. Timeline MAY attach to conversation as structured data for UI rendering.

### Health

13. `/readyz` checks: fleet registry reachable, LLM provider reachable, conversation store ready, MCP gateway至少 one server if tools enabled.

14. `/healthz` liveness only.

### Alerting Hooks

15. **[PLANNED: FLEET-210]** — Emit Alertmanager alerts when fleet query detects >X% clusters unhealthy for given condition.

## Configuration Surface

| Field Path | Type | Default | Purpose |
|------------|------|---------|---------|
| `observability.metrics.enabled` | bool | true | Prometheus scrape |
| `observability.transcripts.enabled` | bool | false | Store transcripts |
| `observability.transcripts.retention_days` | int | 30 | Retention |
| `observability.timeline.max_events` | int | 500 | Cap per query |

## Constraints

1. **No PII in metrics** — User names only in logs, not metric labels.

2. **Cardinality cap** — Tool name label set < 200 via registration allowlist.

## Planned Changes

| Key | Summary |
|-----|---------|
| FLEET-210 | Alerting integration for fleet anomaly detection |
| FLEET-211 | OpenTelemetry trace propagation hub→spoke |
