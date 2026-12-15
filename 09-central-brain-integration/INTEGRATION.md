# CENTRAL-BRAIN integration — public design

Founder requirement: cb_agent_platform is the shared Brain. This is a proposed integration, not a claim of live connectivity. Verify actual private implementation and contracts in authorized engineering workspace.

Use a typed Python HTTP adapter, project-scoped credentials held server-side, immutable agent/workflow versions, idempotent run submission, status and cancellation, execution event streaming, authenticated callbacks and completion webhooks. AIROS stores business task and external run correlation; transactional outbox submits, webhook inbox deduplicates, reconciliation handles unknown outcomes. Validate all outputs against schema and source evidence. Run ownership and original actor/resource authorization are mandatory on every tool call; tenant alone is insufficient.

Tools should be read or propose only: read authorized resume, job, skills, assessment evidence; propose profile updates, feedback, interview questions, learning plans. Apply side effects only through authenticated AIROS logic. Never expose direct SQL or shell. Use approved commercial providers; no subscription quota evasion. Do not assume embedding, reranking or realtime voice APIs exist; verify and extend only with justified contracts. No private source code or exact internal implementation details in this public document.

```mermaid
sequenceDiagram
 participant UI
 participant A as AIROS
 participant B as Brain
 UI->>A: Request analysis
 A->>A: Authorize and persist task
 A->>B: Submit versioned workflow with idempotency
 B-->>A: Run identifier
 A-->>UI: Pending status
 B->>A: Signed scoped tool request
 A-->>B: Authorized evidence
 B->>A: Completion event
 A->>A: Deduplicate, validate and persist
 A-->>UI: Reviewable result
```

Before real candidate data: cross-system retention/deletion, provider agreements, tenant/resource authorization and failure recovery. Test with synthetic data then permitted real-model smoke tests.