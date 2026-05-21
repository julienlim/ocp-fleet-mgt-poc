# Integrations

Required integrations with Red Hat OpenShift platform components.

## RHACM (Advanced Cluster Management)

1. Source of truth for ManagedCluster, policies, placements, Channel/Subscription (if used).
2. Execute adapter applies `Policy`, `PlacementBinding`, and provisioning CRs as plan steps.
3. Governance policy violations feed OBSERVE correlation.

## OpenShift Console

1. Console plugin registers "Fleet" nav item when Fleet Intelligence operator detected.
2. Deep links: cluster → fleet context; fleet Plan → Console resource YAML (read-only).
3. Plugin respects Console auth; no separate login.

## OpenShift Lightspeed / Intelligent Assistant

1. Shared LLM provider configuration optional via `FleetIntent.spec.llmRef`.
2. MCP tool servers may be shared; fleet tools add multi-cluster scope headers.
3. Conversation history is fleet-scoped (`fleetConversationId`) distinct from cluster Lightspeed threads.

## OpenShift GitOps

1. Discovers Application/ApplicationSet per managed cluster via hub pull secret or hosted Argo CD API.
2. Plans never bypass GitOps RBAC; sync uses user's elevated token or dedicated SA per policy.

## OpenShift Pipelines

1. Lists PipelineRun/TaskRun across fleet with failure taxonomy.
2. Execute adapter creates TaskRun only on approved clusters.

## Advanced Cluster Security

1. Ingests violations and network policies; critical severity blocks auto-approve.
2. Remediation plans reference ACS deployment endpoints per cluster.

## Hosted Control Planes

1. Discovers `HostedCluster` resources and node pools via management cluster API.
2. Plans label steps as `controlPlaneImpact: true|false`.

## OpenShift Service Mesh

1. Reads mesh control planes and federation gateways where installed.
2. Troubleshooting skills include mesh telemetry tools when MCP server present.

## OLM Operators

1. Tracks `ClusterServiceVersion` health fleet-wide.
2. Upgrade plans include operator dependency ordering from OLM graph.

## Insights (Optional)

1. Telemetry export opt-in; disabled by default for air-gapped.
2. Feedback on plan quality may forward to Red Hat when `telemetry.feedbackEnabled: true`.

## Constraints

- No integration may store long-lived cluster admin credentials in Fleet Intelligence DB; use short-lived tokens or credential proxies.
