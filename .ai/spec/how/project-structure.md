# Project Structure

Proposed implementation layout (Technology Preview).

## Components

```
fleet-agent/
├── operator/              # OLM bundle, FleetAgent CRD, hub deployment
├── control-plane/         # API server, workflow engine, inventory syncer
├── worker/                # Async execute workers, wave coordinator
├── ui-plugin/             # ACM console dynamic plugin (opt-in Fleet views)
├── skills/                # Signed playbook bundles (YAML + prompts)
└── charts/                # Hub install overlays (disconnected mirrors)
```

## Hub Deployment

1. **Operator** installs on ACM hub namespace `fleet-agent-system`.

2. **Control plane** Deployment: 2+ replicas, exposes aggregated API via kube-aggregator.

3. **Worker** Deployment: Job/CronJob for sync; long-running execute via workflow queue.

4. **PostgreSQL** (or reuse ACM observability DB with separate schema): plans, proposals, transcripts.

## CRDs

| CRD | Controller |
|-----|------------|
| `FleetAgent` | Enable features, Lightspeed URL, landing zones |
| `FleetWorkflow` | User-facing workflow instance |
| `WorkflowTemplate` | `[PLANNED]` Admin skill templates |

## UI Plugin

5. Dynamic plugin registered in ACM Console plugin registry; routes under `/fleet-agent/*`.

6. Does not modify core OpenShift Console binary; optional **deep link extension** registers fleet context handoff.

## Multi-Repo Strategy

| Repo | Contents |
|------|----------|
| `fleet-agent-operator` | CRDs, RBAC, OLM |
| `fleet-agent` | Control plane + worker Go code |
| `fleet-agent-ui` | PatternFly React plugin |
| `fleet-agent-skills` | Versioned skill bundles |

## Constraints

- No member-cluster DaemonSet in TP1; hub-pull model only.
- Skills signed in CI; embedded hashes in operator bundle.
