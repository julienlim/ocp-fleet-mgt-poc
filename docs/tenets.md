# OpenShift Fleet Intelligence — Product Tenets

*One page. Four principles. These tenets resolve tradeoffs when requirements conflict.*

---

## 1. Human sovereignty over fleet mutation

**Every destructive or production-impacting change requires explicit human approval** (or a pre-authorized, audited policy contract with separation of duties). Agents diagnose, propose, and simulate; people—or delegated policy engines with recorded bounds—dispose. Operators can **pause, inspect, or kill** any in-flight agent workflow at any time. When in doubt, halt and show evidence.

## 2. Constitutional trust — policy before permission

**RBAC is necessary but not sufficient.** Every agent persona ships with a machine-readable **constitution** declaring what it may never do. An inline policy engine enforces constitutions at admission and runtime. Every action produces a tamper-evident audit event with **risk score**, **token cost estimate**, and **reasoning trace**. If it cannot be proven, it did not happen.

## 3. One fleet truth, three surfaces, zero parity gaps

**UI, CLI, and API are peers.** Fleet inventory, plans, approvals, audit IDs, and agent run state are singular; surfaces are projections. No console-only shortcuts. The same plan ID works in the OpenShift Console plugin, `oc fleet`, and REST API.

## 4. OpenShift-native, opt-in, complementary

**Extend Advanced Cluster Management and the OpenShift Console; do not fork them.** Fleet Intelligence is opt-in per partition, works across self-managed and managed OpenShift, all supported topologies and landing zones, and **non-agentic paths remain fully supported**. Prefer platform operators, OpenShift GitOps, OpenShift Pipelines, and ACM policies over bespoke orchestration.

---

*Tenets apply to MVP and all subsequent releases unless explicitly excepted by executive review.*
