# Core workflows

## Resume
```mermaid
flowchart LR
 U[Upload] --> V[Validate and extract] --> P[Persist source] --> B[Brain extraction] --> E[Evidence validation] --> C[Candidate review] --> D[Durable profile]
```
## Hiring
```mermaid
flowchart LR
 J[Requisition] --> A[Application] --> R[Evidence review] --> S[Assessment] --> I[Interview] --> H[Human decision] --> N[Notify candidate]
```
## Data rights
```mermaid
flowchart TD
 R[Rights request] --> A[Authenticate and scope] --> I[Inventory copies]
 I --> D[Domain stores]
 I --> B[Brain and provider stores]
 D --> V[Verify deletion or lawful exception]
 B --> V
 V --> C[Record completion]
```
