# Database Schema

The portal uses MySQL 8.0 with `utf8mb4` collation.

## Tables

- `dimensions`: scoring dimensions and weights.
- `assessments`: assessment subject, weighted score, maturity band, and notes.
- `assessment_scores`: per-dimension scoring evidence.
- `initiatives`: improvement initiatives linked to impact areas.
- `evidence_items`: examples and supporting evidence records.
- `audit_events`: system activity trail.

## Portal Dimensions

- `reporting_quality`: Reporting Quality - Measures quality, speed, and usefulness of security issue reports.
- `phishing_resilience`: Phishing Resilience - Tracks susceptibility, reporting, and repeat-risk behavior.
- `secure_workflow_adoption`: Secure Workflow Adoption - Measures use of secure processes in daily work.
- `manager_reinforcement`: Manager Reinforcement - Connects manager actions to team behavior outcomes.
- `risk_exposure_reduction`: Risk Exposure Reduction - Measures movement in risky behaviors and control bypasses.
- `learning_transfer`: Learning Transfer - Tracks whether learning changes decisions in real contexts.

## Seeded Initiatives

- Behavior evidence catalogue (Security Awareness, high)
- Phishing resilience scorecard (Security Operations, high)
- Manager reinforcement nudges (HR, medium)
