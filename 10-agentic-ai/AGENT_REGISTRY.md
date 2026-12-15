# Proposed agent and workflow registry

Opportunity: source research, job normalization, employer research. Career: application drafting, interview preparation, career transition, learning plan. Hire: requisition analysis, resume claim extraction, evidence review, feedback draft. Assess: rubric drafting and artifact review. Workforce: task transformation and scenario explanation. Trust: data quality and provenance checks.

Every definition needs immutable version, purpose, input/output schema, scoped tools, max time/steps/cost, allowed data classes, evaluation cases, human review and failure states. Agent-generated text is not proof a tool executed. Validate provenance. Prefer one model call for extraction; use multi-step agents only when later actions depend on findings.