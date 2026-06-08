# Inference Routing and Economics

Treat inference as a schedulable, optimizable cluster-wide resource.

## Architecture

```
AgentSession → Router → [Frontier API | On-cluster vLLM | Small model sidecar]
                ↓
         TokenBudget / CostLedger
```

## Components

| Component | Role |
|-----------|------|
| `InferenceRouter` | Selects model by task class, latency SLO, budget, FIPS/disconnected policy |
| `TokenBudget` CR | Partition-level caps (like ResourceQuota for tokens) |
| `ModelProfile` | Capability tags: `analysis`, `log-parse`, `plan-json`, `embedding` |
| `CostLedger` | Real-time debit; feeds OpenShift Cost Management attribution labels |

## Routing rules (default)

| Task | Route preference |
|------|----------------|
| Troubleshoot hypothesis | Capable frontier or 70B-class on-cluster |
| Log/event parsing | Small model sidecar (8B-class) |
| Plan JSON generation | Schema-tuned model |
| Embedding / RAG | Local embedding service |
| Regulated partition | On-cluster only; no egress |

## Behavioral implementation

1. Router receives `purpose`, `riskClass`, `partition`, `remainingBudget`.

2. If budget < estimate → reject before LLM call with 429.

3. Route decision logged in ReasoningTrace and audit.

4. **Cold start mitigation:**
   - Warm sandbox pool for read-only sessions
   - Pre-provisioned skill sidecars
   - Cached fleet scope JSON (8KB cap) per partition

5. Target: P95 time-to-first-token <1s read-only; <3s propose path (connected).

## Disconnected

- Router allowlist: only `ModelProfile` entries with `airgap: true`.
- No fallback to external endpoints.

## Integration

- OpenShift Lightspeed / Intelligent Assistant: reuse provider adapters where possible.
- Fleet layer adds partition budget and route policy overlay.
