# Audit and AI Governance

## Behavioral Rules

### Logging scope

1. **Log every:**
   - Transparency notice display/acceptance
   - Agent session lifecycle
   - Prompt to model (redacted body + cryptographic hash of raw)
   - RAG retrieval summary (source IDs, not full text, unless configured)
   - Tool call: name, args hash, cluster target, outcome, duration
   - Plan transition and approver identity
   - Execution step result
   - Token debit/credit events

2. **Do not log** (or log hash only): raw secrets, kubeconfig, full private keys, unredacted PII per `redactionProfile`.

### Transparency and regulations

3. **Transparency notice** includes: AI used, data leaves cluster or not, retention period, human oversight model, contact for appeals.

4. Jurisdictional profiles (`eu`, `us`, `custom`) adjust notice text and retention defaults—not legal advice; customer-configurable.

5. **Right to export:** auditors with `fleet-auditor` role can export without `fleet-admin`.

### Immutability

6. Audit store is **append-only**; deletes only via retention job with audit of deletion (meta-audit).

7. **Legal hold** flag on partition blocks retention purge.

### Token usage

8. Meter **input tokens**, **output tokens**, **tool overhead tokens** per request.

9. Reports: daily aggregate by team, partition, model; drill-down to plan/session.

10. Quota enforcement: soft warn 80%, hard block 100% of partition budget (configurable).

### AI content labeling

11. UI marks AI-generated plan sections with badge; exported PDF includes legend.

12. **Human edits** to plan steps after agent draft are audited as `humanOverride` events.

## Acceptance Scenarios

- Export 30-day range → bundle contains manifest + events + signature
- User exceeds quota → new sessions return 429 with retry-after
- Legal hold on → retention job skips partition
