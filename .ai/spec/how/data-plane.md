# Data Plane

## Proposal Store

- Primary: `FleetProposal` CRD (etcd).
- Large evidence blobs: object storage (S3-compatible) with reference in CR `spec.evidenceRefs`.

## Inventory Cache

- In-memory + Redis optional for large fleets.
- Source of truth: ACM informers; TTL 60s for volatile health.

## Audit Ledger

Append-only log structure:

```json
{
  "entryId": "uuid",
  "timestamp": "RFC3339",
  "tenantId": "string",
  "actor": { "type": "user|agent|controller", "id": "string" },
  "action": "approve|tool_call|wave_promote|...",
  "proposalId": "optional",
  "checksum": "sha256(prev+entry)"
}
```

Storage options:
- PVC (small/medium hubs)
- Customer object store (regulated, air-gap compatible)

Retention job respects `FleetAgentConfig.spec.auditRetentionDays`; erasure marks PII fields `REDACTED` without removing entry.

## Token Usage Store

- Aggregated from IA metrics scrape + fleet session headers.
- Daily rollups per tenant for billing reports.

## Drift Baseline Store

- Git-backed or ConfigMap `LandingZone` spec hashes.
- Drift snapshots versioned per reconcile.
