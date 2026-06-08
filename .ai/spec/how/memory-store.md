# Memory Store Architecture

## Storage tiers

| Tier | Backend | Scope |
|------|---------|-------|
| Hot | Hub PostgreSQL or etcd cache | Active partition patterns |
| Warm | Object store (S3-compatible PVC) | Episodic history, exports |
| Index | Vector + metadata (pgvector or equivalent) | RAG retrieval for flywheel |

## Write path

```
Plan terminal state → OutcomeLabeler → EpisodicRecord
                                   → PatternExtractor (async)
                                   → PlaybookPromoter (if certified)
```

## Read path

```
AgentSession RAG stage → MemoryRetriever.query(signature, partition, version)
                      → cited in ReasoningTrace as memoryEntryIds[]
```

## Governance

- Partition isolation: row-level security or separate schemas per partition.
- Cross-partition export: admin API with audit; fields filtered by permeability policy.
- Air-gap: no external vector service; bundled indexes on PVC.

## Retention

- Follows `FleetIntelligence.spec.audit.retention` unless longer memory retention configured.
- Legal hold blocks purge.

## Performance

- Retrieval P95 <200ms for top-k patterns (k=5).
- Async extraction does not block plan completion UI.
