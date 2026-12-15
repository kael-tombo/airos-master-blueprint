# Talent knowledge and evidence graph

Person, Organization, Tenant, Profile, Skill, SkillClaim, SkillEvidence, Occupation, Role, Task, Opportunity, Requirement, Application, Assessment, Artifact, Result, Interview, Credential, Issuer, LearningResource, CareerGoal, Transition, WorkforceScenario, Consent, AccessGrant, AIExecution, Proposal, Review, AuditEvent.

```mermaid
erDiagram
 PERSON ||--o{ SKILL_CLAIM : declares
 SKILL ||--o{ SKILL_CLAIM : describes
 SKILL_CLAIM ||--o{ EVIDENCE : supported_by
 OPPORTUNITY ||--o{ REQUIREMENT : requires
 SKILL ||--o{ REQUIREMENT : identifies
 PERSON ||--o{ APPLICATION : submits
 OPPORTUNITY ||--o{ APPLICATION : receives
 ASSESSMENT ||--o{ EVIDENCE : produces
 OCCUPATION ||--o{ TASK : contains
```

Record self-declared, extracted, observed, assessed and issuer-verified status separately; never equate extraction with verification. Track source, version, timestamps, owner, sharing grants and revocation. Start relational; benchmark graph queries before choosing graph DB. Evaluate ESCO, O*NET, ISCO and relevant licensing. Signed credential authenticity does not guarantee claim truth.