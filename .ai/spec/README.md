# Red Hat OpenShift Fleet Agent — Specifications

These specs define the requirements, behaviors, and architecture for a **multi-cluster agentic experience** on Red Hat OpenShift. They are organized into two layers, following the [OpenShift Lightspeed Service spec model](https://github.com/openshift/lightspeed-service/tree/main/.ai/spec):

- **[`what/`](what/README.md)** — Behavioral rules: WHAT the system must do and WHY. Technology-neutral, testable assertions. Use these to understand requirements, fix bugs, or rebuild components.
- **[`how/`](how/README.md)** — Architecture specs: HOW the implementation is structured. Module boundaries, data flow, integration points. Use these to navigate, modify, and extend the codebase.

## Design Philosophy (Working Backwards)

The experience is defined from **operator outcomes** backward to **platform primitives**:

1. **Fleet outcomes** — Safe, auditable operations across many clusters (health, drift, remediation, provisioning).
2. **Agent outcomes** — Natural-language intent translated into bounded, policy-checked actions with human approval where required.
3. **Platform outcomes** — Reuse OpenShift, OLM operators, RHACM, RHACS, GitOps, and MCP rather than reinventing fleet control planes.

Inspiration and parity targets (non-normative references):

| Source | Pattern adopted |
|--------|-----------------|
| [Rancher AI Agent / MCP / UI](https://github.com/rancher/rancher-ai-agent) | Supervisor + specialized agents, MCP tool gateway, console UI |
| [GKE Fleet Management](https://docs.cloud.google.com/kubernetes-engine/fleet-management/docs/fleet-concepts) | Fleet as management scope, multi-cluster services, hierarchy |
| [Azure Kubernetes Fleet Manager](https://azure.microsoft.com/en-us/products/kubernetes-fleet-manager) | Hub orchestration, multi-cluster scheduling, governance |
| [Karmada](https://github.com/karmada-io/karmada) | Policy propagation, override, multi-cluster workload placement |
| [Komodor](https://komodor.com/) | Cross-cluster troubleshooting narrative, timeline, blast-radius context |
| [RHACM](https://access.redhat.com/documentation/en-us/red_hat_advanced_cluster_management_for_kubernetes) | Hub-spoke, policies, placement, observability aggregation |
| [RHACS](https://access.redhat.com/products/red-hat-advanced-cluster-security-for-kubernetes) | Security context, risk scoring, policy violations in agent prompts |
| [AWS / Rafay / Nirmata EKS fleet samples](https://github.com/nirmata/aws-eks-fleet-management) | GitOps bootstrap, Kyverno governance, fleet provisioning workshops |
| [OpenShift Lightspeed](https://github.com/openshift/lightspeed-service) | MCP tools, skills, approval workflow, query modes, spec structure |

## Scope

These specs cover the **fleet agent platform** (control plane services, MCP gateway, agent runtime, console experience contracts). They intentionally **integrate with** but do not replace:

- OpenShift platform core (API server, OVN-K, Machine API, etc.)
- OLM-installed operators (including Lightspeed, ACM, ACS, GitOps, Kyverno, etc.)
- Customer GitOps and policy repos

## Audience

AI agents and platform engineers. Specs optimize for precision, unambiguous rules, and machine-parseable structure.

## Quick Start

| I want to... | Read |
|--------------|------|
| Understand the product vision | `what/system-overview.md` |
| Model clusters and fleet membership | `what/fleet-model.md` |
| Design multi-cluster agent behavior | `what/multi-cluster-query.md` + `what/agent-modes.md` |
| Wire MCP tools across clusters | `what/tools.md` + `how/mcp-gateway.md` |
| Support all deployment topologies | `what/compatibility.md` |
| Integrate RHACM / RHACS / GitOps | `what/integrations.md` + `what/governance.md` |
| Navigate implementation layout | `how/project-structure.md` |

## Conventions

- `[PLANNED: FLEET-XXXX]` markers indicate rules for capabilities not yet implemented.
- "Planned Changes" sections list future capabilities.
- Config field names use dotted paths (e.g., `fleet_config.hub.max_concurrent_cluster_calls`).
- Cross-references use `what/` and `how/` paths.

## Compatibility Mandate (Summary)

The solution MUST be compatible with:

- **Multi-cloud** — AWS, Azure, GCP, IBM Cloud, VMware (VCF/OVA), bare metal, edge, on-prem
- **Multi-version OpenShift** — Concurrent supported OCP versions per [Red Hat support policy](https://access.redhat.com/support/policy/updates/openshift); version-aware RAG, API capability negotiation, and safe degradation
- **All topologies** — Single-node, compact, standard, hosted control planes (HCP), remote workers, stretched, multi-network
- **Deployment models** — Self-managed (OCP, OKD) and managed (ROSA, ARO, OSD on GCP)
- **Platform + operators** — Core OpenShift APIs and optional OLM operators without hard dependency on a single cloud

See `what/compatibility.md` for testable rules.
