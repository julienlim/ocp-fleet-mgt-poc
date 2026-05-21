# Console and CLI

## Console dynamic plugin

- **Package:** `@openshift-console/plugin-fleet-intelligence`
- **Registration:** `console.openshift.io/consoleclidownload` + `ConsolePlugin` CR
- **Routes:** `/fleet/overview`, `/fleet/plans/:id`, etc.
- **Flag gating:** Plugin load only if `FleetIntelligence.spec.enabled` and user has `fleet-viewer+`

### UX modules

| Module | Maps to API |
|--------|-------------|
| FleetOverview | GET clusters aggregate |
| PlanInbox | GET plans?label=state |
| PlanDetail | GET plan + watch |
| AgentPanel | WS session + POST messages |
| AuditExport | POST audit/exports |

### Agent panel (Cursor-inspired patterns)

- Side-by-side: evidence left, plan right
- Streaming tool status chips
- Approve bar sticky footer
- Copy `oc fleet plan approve <id>` snippet

### ACM coexistence

- No override of ACM routes; link-out buttons only
- Shared cluster name keys for deep links

## CLI plugin (`oc fleet`)

- Distributed as `kubectl-fleet` binary via Operator CSV
- Uses same kubeconfig as `oc`; talks to aggregated API
- Output formats: table (default), json, yaml
- **Parity tests:** golden files per command vs API fixture

### Command tree (MVP)

```
oc fleet list
oc fleet describe cluster <name>
oc fleet plan create|get|submit|approve|deny|cancel
oc fleet session start|attach
oc fleet drift report
oc fleet upgrade plan
oc fleet audit export
oc fleet usage tokens
```

## Parity layer

- Single `api-spec/openapi.yaml` source
- CLI generated + hand-tuned UX
- UI codegen via `openapi-generator` for types
- Weekly contract test job in CI

## Non-agentic UI

- Same pages render forms without AgentPanel
- "Generate plan" button visible only when `agentMode != disabled`
