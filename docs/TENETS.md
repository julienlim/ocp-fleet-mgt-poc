# Tenets: Red Hat OpenShift Fleet Intelligence

These principles govern every feature, API, and UX decision. When trade-offs arise, **higher-numbered tenets yield to lower-numbered tenets**.

---

## 1. Human authority over automation

**Plans, not surprises.** Agentic workflows produce explainable proposals with evidence. Production mutation requires explicit human approval—or a pre-declared, auditable auto-approve policy scoped to low blast-radius actions. The system must always answer: *who approved this, under which policy, with what rollback?*

---

## 2. OpenShift-native and fleet-aware by default

**Use the platform customers already run.** Inventory, placement, policy, GitOps, pipelines, security, and lifecycle execution flow through RHACM, OpenShift APIs, and Red Hat operators—not parallel control planes. Every recommendation respects cluster version, topology (including Hosted Control Planes), landing-zone boundaries, and connectivity mode (connected, disconnected, air-gapped).

---

## 3. Opt-in intelligence; always-operable fleet UX

**AI complements; it never blocks.** Non-agentic fleet dashboards, runbooks, and guided workflows must remain complete and production-viable with Fleet Intelligence agents disabled. Enabling agentic features is a deliberate administrative and regulatory choice, revocable per fleet, cluster, or persona.

---

## 4. Evidence, policy, and audit for every action

**If it cannot be proved, it cannot ship.** Every observe, plan, and execute step emits structured evidence (signals, diffs, simulation results) validated against customer policy-as-code. Regulated enterprises can export immutable audit trails, enforce segregation of duties, and operate in FIPS and air-gapped environments without sacrificing control.

---

*Four tenets maximum — no additions without retiring or merging an existing tenet.*
