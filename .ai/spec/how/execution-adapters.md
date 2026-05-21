# Execution Adapters

## Interface

```go
type ExecutionAdapter interface {
    Simulate(ctx context.Context, step PlanStep) (SimulationResult, error)
    Execute(ctx context.Context, step PlanStep) (StepResult, error)
    Rollback(ctx context.Context, step PlanStep) (StepResult, error)
    SupportedActions() []ActionClass
}
```

## RHACM Adapter

- Actions: `policy.apply`, `placement.update`, `addon.enable`
- Uses hub dynamic client; waits for policy compliance status with timeout.

## GitOps Adapter

- Actions: `gitops.sync`, `gitops.rollback`
- Targets Application/ApplicationSet; respects sync waves in step parameters.

## Pipelines Adapter

- Actions: `pipeline.run`, `pipeline.cancel`
- Creates TaskRun in target cluster namespace.

## Manual Adapter

- Actions: `manual.runbook`
- Surfaces documented steps; operator marks complete in UI; no API mutation.

## Orchestrator

`PlanExecutor` runs DAG of steps; parallel only when `dependsOn` allows and blast-radius policy permits.

## Failure Handling

On error: pause, emit `plan.failed`, generate rollback Plan via inverse action mapping table.
