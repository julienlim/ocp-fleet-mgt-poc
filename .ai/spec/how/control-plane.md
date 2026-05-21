# Control Plane

## Architecture

```mermaid
flowchart LR
  subgraph Hub
    API[fleet-api]
    PE[plan-engine]
    AO[agent-orchestrator]
    EX[executor]
    INV[inventory-sync]
    AUD[audit-ledger]
    MCP[mcp-gateway]
  end
  subgraph External
    ACM[ACM APIs]
    OLS[Intelligent Assistant]
    CL[Managed Clusters]
  end
  API --> PE
  API --> AO
  API --> INV
  PE --> AUD
  AO --> MCP
  AO --> OLS
  AO --> PE
  PE --> EX
  EX --> ACM
  MCP --> CL
  INV --> ACM
```

## fleet-api

- Kubernetes **aggregation API server** or dedicated deployment with `SubjectAccessReview`
- Translates REST to Plan/Session CRs and watches
- Emits same OpenAPI for CLI codegen

## plan-engine

- Stateful transitions enforced in reconciler—no bypass via raw CR patch (except `fleet-admin` break-glass)
- **Policy adapter:** calls ACM Governance PolicyReport + Gatekeeper violations
- **Simulation adapter:** dry-run via `kubectl apply --server-dry-run` delegated per cluster

## inventory-sync

- Informer on `ManagedCluster`, `ManagedClusterInfo`, optional `ManifestWork` summary
- Health poller: Prometheus federate or Thanos query per cluster URL from ACM

## executor

- Creates/updates `ManifestWork` per step per cluster
- Waits for `Applied` condition with timeout
- Implements halt/rollback from Plan spec

## Data flow: approve plan

1. `POST /plans/{id}/approve` → plan-engine validates SoD, policy, simulation
2. Writes `Approval` CR, state `Approved`, audit event
3. `execute` called (auto or manual) → executor processes steps sequentially
4. Watch events stream to UI WebSocket

## Multi-tenancy

- Namespace per partition OR row-level partition label in shared DB
- API filter injects partition from user context (group→partition mapping ConfigMap)

## Disconnected

- `inventory-sync` uses cached ACM only—no live probe if unreachable; marks stale
- `agent-orchestrator` uses `spec.inference.internalURL` exclusively
- RAG from mounted `content/` volume versioned with operator bundle

## HA

- All services `replicas: 2+`, leader-elected reconcilers where needed
- Audit ledger on replicated storage (Postgres or object store)
