# UI Architecture

## Standalone App (`fleet-intelligence-ui`)

- **Stack:** React, PatternFly, OpenShift Console shared components where possible.
- **Auth:** OAuth proxy sidecar (same pattern as Console).
- **State:** React Query for API; WebSocket for execution status.
- **Routes:**
  - `/` Fleet home
  - `/proposals/:id` Plan canvas
  - `/executions/:id` Wave timeline
  - `/security` ACS/ACM inbox
  - `/optimize` Cost/rightsizing
  - `/audit` Ledger + tokens
  - `/settings` Agent policy (admin)

## Console Plugin

- Dynamic plugin manifest `consolePlugin.json`.
- Lazy-loaded panel `FleetPanel` on cluster overview.
- PostMessage bridge for context handoff.

## ACM Deep Links

URL schema: `https://{fleet-ui}/proposals/new?context=acm&violation={uid}`

## Agent-First UX Components

| Component | Purpose |
|-----------|---------|
| `ProposalCard` | Diff, blast radius, approve/reject |
| `EvidenceTree` | Selectors for MCP context |
| `WaveTimeline` | Gate status visualization |
| `Composer` | NL input + purpose picker |
| `TokenMeter` | Session and tenant budget |
| `TransparencyModal` | Notice ack |

## Command Palette

- Actions: propose upgrade, drift reconcile, troubleshoot, open audit.
- Keyboard: `Ctrl+Shift+P` / `⌘+Shift+P`.

## Non-Agentic Views

- Form-based wave builder (same backend as proposals without IA session).
- Manual proposal from template library.

## Accessibility

- PatternFly components; axe-ci in build pipeline.
