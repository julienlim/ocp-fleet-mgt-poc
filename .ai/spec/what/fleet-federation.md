# Fleet Federation and Cross-Cluster Intelligence

Hub-spoke coordination for remediation, shared memory, and learned playbooks across regional partitions.

## Behavioral Rules

1. **Hub cluster** coordinates PersonaPack proposals and approved executions for registered spokes (via ACM).

2. **Read federation** (post-MVP): regional hubs export inventory and health summaries to global read mesh; no cross-hub writes in MVP.

3. **Coordinated remediation:** security finding on cluster A MAY trigger Draft proposals on clusters B–Z sharing workload class labels—requires federation policy and human approval per hub.

4. **Memory permeability:** cross-partition memory sharing requires explicit `MemoryFederationPolicy`; fields filtered (no customer-identifying data by default).

5. **Playbook propagation:** certified playbooks MAY publish to fleet catalog; import requires signature validation in regulated mode.

6. **Landing zone alignment:** federation policies respect compliance zone boundaries—no automatic proposals across sovereign partitions.

## Acceptance Scenarios

- Critical ACS on `payment` class in hub-east → Draft plans on all clusters with label `app=payment` in hub-east only.
- Cross-zone federation disabled → no proposals leave compliance zone.

## Planned Changes

| Key | Summary |
|-----|---------|
| FI-PLANNED-FED-001 | Write coordination for upgrade waves across hubs |
| FI-PLANNED-FED-002 | Global anomaly correlation dashboard |
