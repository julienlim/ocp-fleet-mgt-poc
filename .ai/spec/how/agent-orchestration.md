# Agent Orchestration

Supervisor routing, specialized agents, and the ReAct loop — modeled after Rancher AI supervisor + crew and OLS query pipeline.

## Architecture

```
POST /queries
     ▼
┌─────────────┐
│ QueryHandler│──► scope.Resolver
└──────┬──────┘
       ▼
┌─────────────┐     ┌──────────────────┐
│ Supervisor  │────►│ Agent: kubernetes │
└──────┬──────┘     │ Agent: security   │
       │            │ Agent: gitops     │
       ▼            └────────┬─────────┘
┌─────────────┐              │
│ ReAct loop  │◄─────────────┘
│ (per agent) │
└──────┬──────┘
       ▼
   mcp.Executor ──► governance.PreFlight (if mutate)
```

## Supervisor

**Inputs:** resolved scope, mode, user message, conversation history, capability profiles.

**Routing algorithm (deterministic first):**

1. Apply RBAC mode ceiling.
2. Keyword + intent classifier → candidate agents.
3. Filter agents by `supported_modes`, `required_operators`, version band.
4. If multiple agents, run parallel up to `parallel_agents` limit.
5. Merge: concatenate structured results; LLM synthesis pass for narrative.

## Agent Interface

```go
type Agent interface {
    ID() string
    SupportedModes() []Mode
    RequiredOperators() []string
    Plan(ctx, Input) (Plan, error)
    ExecuteRound(ctx, Plan, Tools) (RoundResult, error)
}
```

## ReAct Loop

Per agent, per query:

1. Build system prompt (fleet context + policies + ACS summary).
2. LLM completion with tool schemas from `mcp.GatherTools(scope)`.
3. If tool calls:
   - Check mode allows tools
   - Run governance pre-flight for mutations
   - Approval gate if needed
   - `mcp.ExecuteParallel` per cluster
   - Append results; increment iteration
4. Stop: final answer, max iterations, or loop detection.

## OLS Delegation Path

If `scope.cluster_count == 1` and `capabilities` contains `ols.v1`:

- `DelegatingAgent` proxies to OLS HTTP client
- Skip local ReAct unless OLS unavailable → fallback to kubernetes agent

## Conversation Store

- PostgreSQL: partition key `(fleet_id, user_id)`
- Messages store scope snapshot per turn for reproducibility

## Async Job Runner

- Worker pool size `agent_config.async.workers` (default 10)
- Job queue persisted for hub restart recovery [PLANNED]

## Related Specs

- `what/agent-modes.md`
- `what/multi-cluster-query.md`
- `how/mcp-gateway.md`
