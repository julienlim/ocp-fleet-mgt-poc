# Agent Observability (Real-Time Cognition)

First-class observability for in-flight agent runs—watch agents think, spend, and act in real time.

## Behavioral Rules

### Live run dashboard

1. Fleet Intelligence MUST expose a **live agent dashboard** (Console plugin view + CLI `oc fleet runs watch` + API WebSocket) showing per in-flight run:
   - Current reasoning step (structured, not raw chain-of-thought in regulated mode)
   - Tools queued and in progress (graph view)
   - Tokens burned (input/output) and **cost accruing per second**
   - Latency heatmap per skill sidecar and MCP tool
   - Risk score trajectory if plan being refined

2. Dashboard modeled for operator ergonomics: dense status, keyboard-first controls (pause, inspect, resume, kill).

### Control plane actions

3. **Pause** — freezes tool dispatch; LLM may complete current turn; state `Paused` audited.

4. **Inspect** — snapshot current context, tool queue, partial plan without mutation.

5. **Resume** — continues from pause with same session ID.

6. **Kill** — terminates session immediately; plan → `Cancelled`; in-flight tool calls best-effort aborted; audit `killedBy` with reason.

7. **Rollback** (post-execution) — separate controlled flow; kill does not auto-rollback unless `autoRollback` approved in plan.

### Attribution

8. Cost attribution MUST break down by: persona, skill, model route, cluster target, team, partition.

9. Token streams MUST respect redaction profile in live view (secrets never rendered).

### Alerts

10. Configurable alerts: token burn rate, iteration count, repeated tool failures, constitution denials spike.

## Acceptance Scenarios

- Operator pauses run mid-troubleshoot → no new tools dispatch; resume continues.
- Operator kills run → session ends within 5s; plan not executable.
- CLI watch shows same metrics as Console for run ID.

## Constraints

- Raw model chain-of-thought storage optional; structured reasoning trace mandatory (see `interpretability.md`).
- Max concurrent watched runs per user: 50 (UI pagination beyond).
