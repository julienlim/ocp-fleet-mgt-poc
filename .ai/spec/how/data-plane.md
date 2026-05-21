# Data Plane

## Fabric Cache

- In-memory + optional Redis for multi-replica hub-service.
- Key: `clusterUID`; value: `ClusterFabricRecord` protobuf/JSON.
- Watch: ManagedCluster, ManagedClusterStatus, optional GitOps/ACS informers.

## Event Ingestion

- Alert webhook → normalize to `IncidentEvent` → correlation engine bucket by fingerprint + time window (default 15m).
- ACS violation stream via poll or watch API.

## Audit Store

- Append-only table: `audit_events(id, ts, actor, plan_id, step_id, action, targets, outcome, hash_chain)`.
- Regulated: optional hash chain for tamper evidence.

## Retention

- Fabric: real-time only (no long-term metric storage in v1).
- Audit: configurable retention job.
- Transcripts: separate table, opt-in purge.
