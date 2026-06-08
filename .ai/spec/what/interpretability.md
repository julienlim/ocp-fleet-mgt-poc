# Interpretability and Causal Debugging

Every agent decision is replayable and explainable—not a black-box "Failed" status.

## Behavioral Rules

### Structured reasoning traces

1. Every **AgentRun** MUST emit a structured **ReasoningTrace** (stored, indexed, queryable) containing:
   - Step sequence with uncertainty scores
   - Alternative actions considered and rejected (with reason codes)
   - Memory entries that influenced the decision (IDs only)
   - Tool call graph with timings
   - Model route selected (see inference routing)
   - Constitution checks applied

2. Traces link to Plan ID, session ID, and audit event IDs for end-to-end replay.

### Proof artifacts

3. Executed plans MUST attach **proof artifacts**:
   - Pre/post object state hashes or diffs
   - Simulation results when run
   - Policy pre-check report
   - Health gate outcomes

4. Verification failure MUST surface **why** with trace excerpt—not generic error.

### Query API

5. Auditors and operators MAY query:
   - "Runs where delete was considered but not executed"
   - "Runs influenced by memory pattern X"
   - "Runs exceeding risk threshold without approval"

6. Export bundles include traces redacted per profile.

### Replay

7. **Causal replay** mode reconstructs timeline: metrics + GitOps revision + ACS events + rollout steps at T−Δ across affected clusters.

8. Replay is read-only; does not re-execute mutations.

### Regulatory alignment

9. Traces satisfy transparency obligations alongside audit ledger (complementary, not duplicate).

10. UI distinguishes **AI-generated** vs **human-overridden** steps on trace timeline.

## Acceptance Scenarios

- Failed upgrade step → operator views trace showing rejected alternative (rollback) and gate failure reason.
- Compliance export includes reasoning trace manifest for sample of plans.

## Constraints

- Trace retention follows partition audit retention.
- Raw LLM completions optional; structured trace mandatory.
