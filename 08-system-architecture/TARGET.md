# Target architecture

Keep current FastAPI and Next.js modular architecture unless evidence justifies a change. PostgreSQL transactional data, pgvector and full-text retrieval, object storage for documents, Redis transient cache, transactional outbox and background workers. Separate assessment execution. Independent Brain service and database. No premature microservice split, Kafka or Kubernetes.

```mermaid
flowchart TD
 UI[AIROS web] --> API[FastAPI domain API]
 API --> DB[(AIROS PostgreSQL)]
 API --> OBJ[(Object storage)]
 API --> G[Brain Gateway]
 G --> CB[Central Brain execution]
 CB --> MODEL[Approved models]
 CB --> TOOL[Signed scoped tools]
 TOOL --> API
 API --> RUN[Isolated assessment runner]
 RUN --> OBJ
```

AIROS owns business state, permissions, domain knowledge and side effects. Brain owns execution state, routing, budgets and runtime orchestration. Deterministic code handles rules; models handle bounded language tasks; agents handle tool-dependent discovery. Keep non-AI workflows available during AI outages.