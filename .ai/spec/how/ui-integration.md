# UI Integration

## Console Plugin

- **Extension**: `@openshift-plus/fleet-intelligence`
- **Routes**: `/fleet`, `/fleet/plans/:id`, `/fleet/incidents/:id`, `/fleet/settings`
- **Flags**: `AGENTIC_ENABLED` from `FleetIntent` status.

## RHACM Extension

- Nav item: "Fleet Intelligence" under Fleet home.
- Embeds Plan Card web component via module federation or iframe with shared auth cookie.

## Plan Card Component

Shared React component consumed by Console and ACM:

| Prop | Purpose |
|------|---------|
| `planId` | Fetch plan from API |
| `onApprove` | Callback → POST approve |
| `mode` | Read-only if user lacks approve role |

## Trigger Wiring

| Source | Implementation |
|--------|----------------|
| Alert webhook | `AlertmanagerConfig` → hub `/webhooks/alerts` |
| Console escalate | Query param `?incident=` on fleet route |
| ACM policy violation | Operator watches PolicyReport → creates draft incident |

## Non-Agentic Fallback

If agents disabled, hide chat entry; show fabric dashboards and manual plan templates only.

## Accessibility

Plan Cards WCAG 2.1 AA; keyboard approval flow for approvers.
