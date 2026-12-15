# Assessment Cloud

Flagship: realistic software/AI/data engineering tasks, debugging, code review, architecture and AI-assisted engineering with disclosed rules. Candidate receives a synthetic repository and requirements, submits artifact, isolated runner compiles and runs deterministic tests. Human reviewer uses validated job-specific rubric; Brain may summarize evidence, never invent pass results.

```mermaid
flowchart TD
 T[Versioned task and rubric] --> W[Candidate workspace]
 W --> S[Submission]
 S --> I[Isolated runner]
 I --> E[Test evidence and artifacts]
 E --> R[AI-assisted review]
 E --> H[Qualified human review]
 R --> H
 H --> F[Report and correction path]
```

No host subprocess for untrusted code. Evaluate microVM or managed sandbox; deny network by default, no application secrets, bounded CPU/memory/process/time/output, immutable images, cleanup and artifact hashes. Separate from Brain runtime. Test malicious workloads, timeouts and cross-tenant isolation. Offer accessible alternatives, disclose scoring, validate reliability and job relevance.