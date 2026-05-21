# Execution Engine

## Wave Model

```yaml
spec:
  waves:
    - name: canary
      clusters: [cluster-a]
      actions: [...]
      gates: [apiAvailable, operatorsHealthy]
    - name: wave-1
      clusters: ["region=eu"]
      ...
```

## Gate Interface

```go
type HealthGate interface {
    Name() string
    Evaluate(ctx, cluster string) (GateResult, error)
}
```

Built-in gates: `APIAvailable`, `ClusterOperators`, `CriticalAlerts`, `GitOpsSync`, `ACSCritical`, `SLOErrorBudget`.

## Promotion Loop

1. Apply actions for wave (ManifestWork, ACM policy, Argo CD PR merge hook).
2. Wait `spec.gatePollingInterval` (default 30s).
3. Evaluate all gates.
4. Pass → next wave; Fail → `Halted` + spawn rollback `FleetProposal`.

## Concurrency

- `spec.maxConcurrentClusters` per execution (default 10).
- Per-cluster mutex prevents overlapping executions.

## Rollback

- Rollback proposal references parent execution ID.
- Actions are inverse operations where possible; else documented manual steps.

## Zero-Downtime

- PDB checker blocks node drain proposals.
- Optional Argo Rollouts / Deployment analysis hooks via mesh/gitops gates.

## Observability

Metrics: `fleet_execution_duration_seconds`, `fleet_wave_gate_failures_total`, `fleet_rollback_proposals_created_total`.
