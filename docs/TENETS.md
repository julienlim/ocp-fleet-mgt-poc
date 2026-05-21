# Tenets: Red Hat OpenShift Fleet Intelligence

These four principles govern every design and prioritization decision. When requirements conflict, **higher-numbered tenets yield to lower-numbered tenets**.

---

## 1. Governed Before Autonomous

**Fleet changes must be attributable, approvable, and reversible before they are automated.**

Agents propose; humans or policy gates approve; executors enforce blast-radius limits, dry-runs, and rollback. We never trade auditability for speed. In regulated estates, "move fast" means "move with evidence."

*Implication:* No silent mutations; every execution links to a proposal ID, approver identity, and audit ledger entry.

---

## 2. OpenShift-Native, Fleet-Scoped

**Depth beats breadth: integrate the Red Hat OpenShift platform, OLM operators, ACM, GitOps, pipelines, mesh, HCP, and security stack—at fleet scope.**

Fleet Intelligence is not a generic chat layer. It understands version skew, topology, landing zones, and operator lifecycle across the entire Red Hat OpenShift portfolio.

*Implication:* Prefer MCP tools and APIs on-platform over bespoke shims; version-aware behavior is mandatory.

---

## 3. Opt-In Complement, Not Replacement

**Console and ACM remain the source of truth for single-cluster and policy operations; Fleet Intelligence is an optional agent workspace.**

Customers choose enablement per tenant and per workflow. Non-agentic paths must remain first-class and equally capable of reaching the desired end state.

*Implication:* Deep links, not duplicated CRDs; no forced agent UI for core tasks.

---

## 4. Transparent AI Operations

**AI assistance must meet enterprise and regulatory expectations for notice, purpose, logging, metering, and data minimization.**

Token usage is visible. Transcripts are explainable. Transparency notices precede action. Redaction precedes egress. Disconnected and air-gapped modes are parity citizens, not edge cases.

*Implication:* AI features ship with compliance templates, not as add-on documentation.

---

*One page | Four tenets | Ordered precedence*
