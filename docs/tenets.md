# OpenShift Fleet Intelligence — Product Tenets

*One page. No more than four principles. These tenets resolve tradeoffs when requirements conflict.*

---

## 1. Human sovereignty over fleet mutation

**Every change that affects production fleet state requires an explicit human approval** (or a pre-authorized policy contract recorded in audit). Agents propose; people (or delegated policy engines with separation of duties) dispose. Autonomy increases only through documented guardrails—not by default. When in doubt, stop and show evidence.

## 2. One fleet truth, three surfaces, zero parity gaps

**UI, CLI, and API are peers.** If a capability exists in one surface, it exists in all with the same identifiers (plan ID, approval ID, audit event ID). Fleet inventory, health, and history are singular; surfaces are projections. No "console-only" shortcuts.

## 3. Compliance and audit are features, not paperwork

**If it is not logged, it did not happen.** AI prompts, context retrieval, plans, approvals, denials, tool calls, token usage, and executions are immutable, exportable, and retention-aware. Transparency notices and jurisdictional logging rules are first-class configuration. Security and legal reviewers are primary personas, not afterthoughts.

## 4. OpenShift-native, opt-in, complementary

**Extend ACM and the OpenShift Console; do not fork them.** Fleet Intelligence is opt-in per scope, works across self-managed and managed OpenShift, all supported topologies, and non-agentic paths remain fully supported. Prefer platform operators, GitOps, and ACM policies over bespoke orchestration.

---

*Tenets apply to MVP and all subsequent releases unless explicitly excepted by executive review.*
