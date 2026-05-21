# Integration Boundaries

## OpenShift Console

1. Console plugin is optional; registers **Fleet** nav item when `FleetAgentConfig.spec.consoleEmbed=true`.

2. Plugin passes cluster/namespace/resource context to Fleet UI via URL params.

3. Console does not host proposal execution engine.

## Red Hat Advanced Cluster Management

1. ACM remains source for ManagedCluster, policies, placements, apps.

2. Fleet Intelligence reads ACM APIs; writes via proposals → approved ACM policies or ManifestWork.

3. Deep links: `acm.example/policy/{name}`, `fleet.example/proposal?violation={id}`.

## OpenShift Intelligent Assistant

1. Fleet hub deploys IA operator or connects to existing IA instance.

2. Fleet adds MCP servers: `fleet-acm`, `fleet-metrics`, `fleet-gitops`, `fleet-security` (read/mutate tiers).

3. IA quota and approval configs are fleet-extended, not replaced.

## Red Hat Advanced Cluster Security

1. Findings ingested via ACS API or Kubernetes CR sync.

2. No duplicate vulnerability DB in fleet layer.

## Red Hat Insights

1. Optional upgrade risk signals attached as evidence on proposals.

2. Disabled in air-gap unless on-cluster Insights operator present.

## Constraints

- Single sign-on via hub OAuth only.
- No duplicate cluster credential store; uses ACM cluster secrets.
