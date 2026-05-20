# Compatibility

Testable rules for multi-cloud, multi-version OpenShift, all topologies, self-managed and managed clusters, and optional OLM operators.

## Behavioral Rules

### Multi-Cloud

1. The platform MUST NOT assume a single cloud provider API. Cloud-specific tools (e.g., AWS EC2, Azure Resource Graph) are **optional modules** activated only when `cloud_provider` and credentials are present.

2. Core fleet operations MUST use **Kubernetes and OpenShift APIs** as the portable baseline across clouds.

3. Cloud metadata (region, account/subscription, instance type) SHOULD be attached to cluster records when discoverable via CCM, RHACM, or cloud MCP tools.

4. Network path diversity (public API, private link, bastion) MUST be modeled in `connectivity` profiles per cluster, not hardcoded per cloud.

### Multi-Version OpenShift

5. The fleet MAY contain clusters on different supported OCP minor versions simultaneously (e.g., 4.14, 4.15, 4.16, 4.17).

6. For each member, the system MUST maintain a **capability profile** derived from:
   - `openshift_version`
   - `/apis` and `/apis/operator.openshift.io` discovery
   - Installed CSVs from OLM (when accessible)

7. Tools and prompts MUST declare `min_ocp_version` and `max_ocp_version` (optional). Tools outside a cluster's range MUST be hidden from the LLM for that cluster, not fail at runtime.

8. RAG indexes MUST be **version-scoped** per cluster (or per minor version band). Answers about APIs MUST cite the cluster version used.

9. Upgrade guidance MUST be conservative: recommend sequential upgrades per Red Hat paths; never suggest skipping minors unless policy explicitly allows and version matrix confirms.

10. **[PLANNED: FLEET-120]** — Automated compatibility reports: "feature X requires 4.16+; these N clusters are blocked."

### Deployment Models

11. Supported `deployment_model` values and required behaviors:

    | Model | Credential pattern | Constraints |
    |-------|-------------------|-------------|
    | `self-managed` | Hub-stored kubeconfig or OIDC delegation | Full API surface subject to RBAC |
    | `rosa` | STS / OIDC / limited break-glass | Respect ROSA SRE-owned resources |
    | `aro` | AAD/OIDC integration | Azure-specific networking tools optional |
    | `osd-gcp` | OSD identity | Red Hat SRE boundary for infrastructure |
    | `okd` | Same as self-managed | Community docs in RAG where applicable |

12. Managed clusters MUST surface **managed boundaries** in agent system prompts (e.g., do not cordon control plane nodes on ROSA).

13. The platform MUST detect deployment model from RHACM labels, cluster claims, or import metadata; user override requires `fleet_admin` role.

### Topology Matrix

14. Each topology in `what/fleet-model.md` MUST map to feature flags:

    | Topology | Tool notes |
    |----------|------------|
    | `hosted-control-planes` | Node debugging targets hosted clusters; separate MCP toolset |
    | `compact` / `single-node` | Resource pressure warnings in remediation |
    | `remote-workers` | Machine/Node objects may be on hub |
    | `disconnected` | No pull-image remediation without mirrored registry info |
    | `edge` | Reduced fan-out defaults; longer timeouts |

15. HCP: fleet agent MUST support **hosted cluster namespace** as a first-class scope without treating it as a full spoke cluster where ACM models it as hosted.

16. Stretched / multi-network: networking tools MUST accept additional interface and egress labels when present on Node or NNCP resources.

### OLM Operators (Optional)

17. Operator presence MUST be detected via `ClusterServiceVersion` or subscription status; never assumed from fleet defaults.

18. Integration tiers:

    | Tier | Operators | Behavior if absent |
    |------|-----------|-------------------|
    | Core | None required | Inventory, events, workloads, RBAC |
    | Fleet | RHACM | Placement, policies, addons |
    | Security | RHACS | Risk context, violations |
    | Assist | OpenShift Lightspeed | Delegate per-cluster chat |
    | GitOps | OpenShift GitOps / Flux | PR-first changes |
    | Policy | Kyverno, ACM governance | Pre-flight validation |

19. When an operator is absent, dependent tools MUST be omitted from the LLM tool list; the agent MAY explain which operator would enable the capability.

20. Multiple operators providing overlapping capability (e.g., two policy engines) MUST use configured **precedence** (`governance.primary_engine`).

### Self-Managed vs Managed Feature Parity

21. **Read parity** — All deployment models MUST support fleet-wide read aggregation for Kubernetes resources and OpenShift console-equivalent objects within RBAC.

22. **Write parity** — Write operations MUST be available where customer RBAC allows; managed-model restrictions are enforced via policy templates, not code branches that silently no-op.

23. **Disconnected** — LLM, MCP, registry, and telemetry MUST be configurable for on-prem mirrors; no hard dependency on `registry.redhat.io` at runtime.

### Architecture and Scale

24. Supported CPU architectures: `amd64`, `arm64` (`ppc64le` [PLANNED: FLEET-130]).

25. FIPS mode MUST be supported when hub cluster runs in FIPS-enabled OpenShift.

26. Hub agent components MUST scale horizontally for API and MCP gateway; conversation state requires shared store (PostgreSQL or equivalent).

## Configuration Surface

| Field Path | Type | Default | Purpose |
|------------|------|---------|---------|
| `fleet_config.version_policy.allowed_minors` | list | [] | Empty = all supported |
| `fleet_config.version_policy.enforce_rag_match` | bool | true | Strict doc version per cluster |
| `connectivity.profiles[]` | list | [] | Per-cluster network/auth profile |
| `integrations.operators.auto_detect` | bool | true | OLM discovery on sync |
| `integrations.operators.required` | list | [] | Fail readiness if missing |
| `governance.primary_engine` | enum | `acm` | `acm`, `kyverno`, `both` |

## Constraints

1. **No lowest-common-denominator lies** — If a feature is unavailable on a subset of clusters, aggregated answers MUST say which clusters support it.

2. **API version fallback** — Tools MUST try preferred API version, then fall back within the same group if discovery shows older storage version.

3. **Operator CRDs** — Never call operator-specific CRDs without verifying CRD exists on that cluster.

4. **Test matrix** — CI MUST include at least: one self-managed + one managed representative, two minor versions, and HCP + standard topology samples (can be simulators).

## Planned Changes

| Key | Summary |
|-----|---------|
| FLEET-120 | Fleet-wide version compatibility dashboard for agents |
| FLEET-130 | ppc64le agent images |
| FLEET-131 | OKD-specific RAG pack selection |
