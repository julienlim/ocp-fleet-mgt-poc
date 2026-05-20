# System Overview

The **Red Hat OpenShift Fleet Agent** is an AI-powered, multi-cluster operations layer that lets platform and application teams reason about, troubleshoot, and safely act across a **fleet** of OpenShift clusters using natural language, MCP tools, and policy-bound automation.

It composes:

- A **fleet control plane** (hub) that registers clusters, enforces scope, and brokers credentials.
- An **agent runtime** that orchestrates LLM reasoning, skills, and tool calls with human approval where required.
- An **MCP gateway** that exposes fleet-scoped and per-cluster tools without giving the LLM raw unlimited API access.
- A **console experience** (plugin and/or standalone UI) for fleet context, streaming answers, and action confirmation.

## Behavioral Rules

### Identity and Scope

1. The platform is a set of cooperating services and UI extensions. It does NOT replace OpenShift, RHACM, RHACS, or cluster-local Lightspeed; it **coordinates** them for fleet-wide intent.

2. A **fleet** is the primary management scope: a bounded set of OpenShift clusters with shared governance, identity, and observability context. Users operate in fleet context first, then narrow to cluster(s) or namespace(s).

3. The platform MUST support fleets ranging from **2 clusters** to **thousands**, with graceful degradation (sampling, pagination, async jobs) when fan-out exceeds configured limits.

4. Every user-facing operation MUST be attributable to: authenticated identity, fleet ID, target cluster set, and agent mode. Audit records MUST be immutable and exportable.

### Core Capabilities

5. **Fleet awareness** — Answer questions that require comparing or aggregating state across clusters (e.g., "which clusters are not compliant with policy X?", "list pods in CrashLoopBackOff in production namespaces fleet-wide").

6. **Version awareness** — Responses and tool availability MUST reflect each cluster's OpenShift version, enabled capabilities, and installed operators. The system MUST NOT assume a single cluster version for the fleet.

7. **Topology awareness** — The system MUST understand hub/spoke (ACM), standalone clusters, HCP, managed vs self-managed, and cloud provider; topology influences routing, credentials, and safe remediation paths.

8. **Governed action** — Mutating operations (create/update/delete, rollout, cordon, policy exception) MUST pass policy checks and MAY require explicit user approval based on blast radius and classification.

9. **GitOps alignment** — When GitOps is the source of truth for a resource, the agent MUST prefer proposing a PR/commit or Application sync over direct API mutation unless policy allows break-glass.

10. **Security context** — RHACS (or equivalent) findings MUST be injectable into troubleshooting flows so agents do not recommend changes that increase risk without surfacing violations.

### User Personas

| Persona | Primary goals |
|---------|----------------|
| Platform engineer | Fleet health, upgrades, node/machine issues, networking, storage |
| SRE / operations | Incident triage, blast-radius analysis, runbook execution |
| Security engineer | Policy compliance, vulnerability remediation, audit |
| Application team | Workload health across environments (dev/stage/prod clusters) |
| Fleet administrator | Onboarding clusters, RBAC, quotas, agent configuration |

### Agent Architecture (Logical)

11. A **supervisor agent** receives user intent, resolves fleet scope, selects one or more **specialized agents** (Kubernetes core, networking, GitOps, security, upgrade, provisioning), and merges results into a coherent response.

12. Specialized agents use a **Reason + Act** loop: LLM plans → MCP tools execute → results fed back until answer or iteration limit. See `what/agent-modes.md`.

13. Agents MUST NOT hold long-lived cluster admin credentials in prompts or logs. Credentials are brokered per request via the connectivity layer. See `what/security.md`.

### Deployment Models

14. **Hub-hosted** — Primary deployment: agent runtime and MCP gateway run on a designated hub cluster (often the RHACM hub or a dedicated management cluster).

15. **Cluster-local augmentation** — Optional: per-spoke Lightspeed/MCP for deep single-cluster diagnostics; fleet agent delegates when query is single-cluster scoped.

16. **Disconnected / air-gapped** — All features MUST work without public internet when LLM and image registries are reachable inside the customer environment.

17. **Multi-tenant** — Fleet boundaries MUST isolate data, conversations, credentials, and quotas per tenant where the hub serves multiple business units.

### Relationship to OpenShift Lightspeed

18. Where OpenShift Lightspeed (OLS) is installed on a cluster, the fleet agent MAY delegate single-cluster Q&A to OLS APIs rather than duplicating RAG/tool stacks.

19. Fleet-wide RAG MUST index fleet-specific knowledge (runbooks, standards, ACM policies) in addition to version-scoped OpenShift product docs per cluster.

20. Tool approval semantics from OLS (`never` / `always` / `tool_annotations`) MUST be honored for delegated calls and extended for fleet-scoped tools. See `what/tools.md`.

## Configuration Surface (Top-Level)

| Section | Purpose |
|---------|---------|
| `fleet_config` | Fleet identity, hub reference, membership sources, limits |
| `agent_config` | LLM providers, modes, iteration caps, skills directory |
| `mcp_gateway` | MCP servers, toolsets, filtering, timeouts |
| `connectivity` | Spoke access: kubeconfig secrets, proxy, managed-cloud identity |
| `governance` | Policy engines, GitOps repos, approval rules |
| `integrations` | RHACM, RHACS, observability endpoints |
| `security` | TLS, FIPS, redaction, audit sinks |
| `ui_config` | Console plugin, branding, feature flags |

## Constraints

1. **No silent cross-tenant access.** Cluster credentials and conversation history MUST NOT leak across fleet tenants.

2. **Fail closed on authZ.** If RBAC or policy evaluation cannot complete, the operation MUST be denied, not attempted with elevated defaults.

3. **Explicit cluster targeting for mutations.** Fleet-wide mutating tools MUST require either an explicit cluster list from the user or a policy-approved placement rule; the LLM MUST NOT invent cluster targets.

4. **Version-safe APIs.** Tools MUST use capability negotiation (OpenShift/Kubernetes API discovery, operator presence checks) before calling version-specific endpoints.

5. **Operator-optional.** Core read-only fleet inventory MUST work with hub + Kubernetes API only; enhanced features activate when RHACM, RHACS, GitOps, or other operators are detected.

## Planned Changes

| Key | Summary |
|-----|---------|
| FLEET-100 | Autonomous remediation playbooks with policy-as-code guardrails |
| FLEET-101 | Natural-language fleet provisioning (day-0/1 bootstrap) |
| FLEET-102 | Cost and capacity optimization recommendations across clouds |
| FLEET-103 | Integration with Red Hat Insights fleet recommendations |
| FLEET-104 | MCP catalog operator for curated tool lifecycle |
