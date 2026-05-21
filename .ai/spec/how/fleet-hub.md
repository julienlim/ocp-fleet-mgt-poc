# Fleet Hub

## Deployment Model

1. **Primary**: co-locate on RHACM hub cluster in `fleet-intelligence` namespace (or customer-chosen).

2. **High-scale**: dedicated management cluster with RHACM remote hub config. [PLANNED: OFI-500]

## Custom Resources

### FleetIntent

Top-level enablement and config: `agentic`, `policy`, `llmRef`, `integrations`, `fabric` settings.

### Plan

User-visible plan resource mirroring API model; status subresource tracks FSM transitions.

### LandingZoneBaseline

Declared labels + policy references for drift detection.

## Operator Responsibilities

- Deploy hub-service with correct replicas (HA: 3+ with leader election).
- Register Console plugin `ConsolePlugin` CR.
- Create ClusterRoles: viewer, operator, approver, admin, emergency.
- Wire `ServiceMonitor` for Prometheus.

## Hub ↔ Spoke Communication

- Uses RHACM managed cluster kubeconfig Secrets; no direct spoke→hub agent callback required for v1.
- MCP tools execute from hub with impersonated credentials; network via RHACM proxy tunnel where configured.

## Disconnected

- `FleetIntent.spec.airgap: true` sets LLM and RAG to on-cluster endpoints only.
- RAG bundle delivered via mirrored OCI image; operator verifies checksum at reconcile.
