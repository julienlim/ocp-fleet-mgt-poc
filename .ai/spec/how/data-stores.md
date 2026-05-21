# Data Stores

## Overview

| Store | Technology | Data |
|-------|------------|------|
| Inventory cache | etcd (CRs) + optional Redis | FleetCluster status |
| Plan store | etcd (Plan, Approval CRs) | Plans, steps, state |
| Session store | Postgres | Agent messages (transient + retention) |
| Audit ledger | Append-only Postgres or S3-compatible | Immutable events |
| Export staging | Object storage PVC | Signed bundles |

## FleetCluster CR

- Spec: cluster reference, partition, labels
- Status: health, summaries, lastSync, conditions

## Plan CR

- Spec: steps, blastRadius, targets, simulationRequired
- Status: state, conditions, currentStep, executionHistory

## Audit events

Schema (illustrative):

```yaml
eventId: uuid
timestamp: RFC3339
partition: string
actor: { type: user|agent|sa, id: string }
action: string
planId: optional
sessionId: optional
payloadHash: sha256
redactedPayload: object
tokenDelta: optional
```

- **No updates**—compensating events for corrections
- Retention job: daily, respects legal hold

## Token metering

- Table `token_usage`: user, team, partition, model, tokens, planId, ts
- Aggregates materialized for `/usage/tokens` API

## Backup / DR

- etcd backup includes CRs
- Postgres volume backup for audit (compliance requirement)
- Export bundles replicated to customer SIEM optional

## Sizing (MVP guidance)

| Scale | Postgres | Audit rate |
|-------|----------|------------|
| 100 clusters | 50 Gi | ~500 events/day |
| 500 clusters | 200 Gi | ~5k events/day |

## Security

- Encryption at rest (AES-256)
- TLS in transit
- Row-level partition filter in SQL queries
