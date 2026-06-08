# Agent Orchestrator

## Responsibilities

- Manage `AgentSession` lifecycle
- Compose prompts: fleet context + partition policy + skill + evidence attachments
- Invoke LLM via Intelligent Assistant HTTP API or sidecar vLLM
- Route tool calls through **mcp-gateway**
- Update linked `Plan` steps from model output (draft only until submit)

## Query pipeline (fleet-extended)

| Stage | Description |
|-------|-------------|
| 1. Scope | Resolve partition, cluster list, RBAC |
| 2. Redact | Apply audit redaction profile to user input |
| 3. Context | Inject inventory summary, health, optional attachments |
| 4. RAG | Load version-matched docs + runbook skills |
| 5. Tools | Filter tools by profile; budget cap |
| 6. LLM | Stream response; parse plan JSON schema |
| 7. Persist | Write session messages; debit tokens; audit each tool |

## Tool loop

```
while round < maxRounds and not done:
  if mode == read: allow only read tools
  if plan.state < Approved: block execute tools
  call tool → audit → append result
  if tokenBudget exceeded: break
```

## MCP gateway

- Maintains connection pool per managed cluster (via ACM proxy endpoint)
- Injects **scoped** service account token per cluster per session
- Allowlist from `FleetToolProfile` ConfigMap
- Timeout default 30s; retry 2 with backoff

## Plan JSON schema

Agent output validated against schema before merging into Plan:
- `steps[]`, `blastRadius`, `evidence[]`, `hypothesis` (troubleshoot)

Invalid JSON → retry once → fallback to human-only draft.

## Modes mapping

| agentMode | LLM tools | Execute |
|-----------|-----------|---------|
| disabled | — | — |
| advisory | read | no |
| propose | read, propose | no |
| execute-with-approval | read, propose, execute* | *after approve |

## Interrupt handling

- **Pause** → stop dequeuing tools; complete in-flight tool; state `Paused`
- **Kill** → cancel context; abort tools; plan `Cancelled`; audit `killedBy`
- Kill available via UI WebSocket, CLI, API `POST .../runs/{id}/kill`

## Constitution and risk

- Before each tool call: evaluate PersonaPack constitution via policy sidecar
- On plan merge: compute `riskScore` and `estimatedTokenCost`; block submit if missing

## Failure handling

- LLM unreachable → session `Degraded`, user message with retry
- Tool denied → audit `ToolDenied` with rule ID, continue if optional
- Cluster unreachable → step marked `Skipped` with reason

## Performance

- Read-only path P95 first token < 1s (warm pool + cached scope)
- Propose path P95 first token < 3s (connected)
- Max concurrent sessions per partition: configurable (default 20)

See also: [inference-routing.md](inference-routing.md), [memory-store.md](memory-store.md)
