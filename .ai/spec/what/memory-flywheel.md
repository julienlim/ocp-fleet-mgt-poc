# Memory Flywheel (Cross-Cluster Learning)

Institutional knowledge that accumulates across agent runs, clusters, and partitions—with governance.

## Behavioral Rules

### Memory types

1. **Episodic memory** — incident → diagnosis → recovery strategy → outcome (success/fail/rollback).

2. **Pattern memory** — generalized signatures (e.g., GitOps sync loop + OOM on specific operator version).

3. **Playbook memory** — certified plan templates promoted from successful executions.

4. Memory entries MUST record: source cluster(s), OpenShift version, operators involved, constitution version, opt-in sharing scope.

### Storage and scope

5. Default: memory scoped to **partition** (tenant-isolated).

6. Optional **fleet-wide** and **cross-partition** sharing requires explicit admin enablement and permeability rules (which fields may cross boundaries).

7. Disconnected hubs: memory remains on-cluster; optional export/import bundles for air-gap knowledge transfer.

### Retrieval

8. Agent sessions MUST query memory flywheel during RAG stage; influencing entries cited in **interpretability trace**.

9. Learned patterns MAY trigger proactive Draft proposals when confidence exceeds threshold (configurable; default off for production).

### Learning loop

10. On plan `Succeeded` or `Failed`, system prompts optional **outcome labeling** (human or automated heuristic).

11. Failed recoveries MUST feed negative examples; successful repeats increase pattern confidence.

12. Memory pruning respects retention policy; PII never stored in pattern text.

### Privacy and regulations

13. No training on customer data for shared foundation models (contractual).

14. Customer opt-out disables cross-fleet anonymized contribution (if offered).

## Acceptance Scenarios

- Repeat GitOps drift signature → agent cites prior successful PR plan from memory.
- Partition admin disables flywheel → sessions proceed without cross-run retrieval.
- Export memory bundle for air-gap hub import → patterns available offline.

## Planned Changes

| Key | Summary |
|-----|---------|
| FI-PLANNED-MEM-001 | Knowledge graph UI for pattern exploration |
| FI-PLANNED-MEM-002 | Certified playbook marketplace |
