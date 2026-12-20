# Demo 4 — CodeCheck Alpha Release Summary

## Release Summary

Demo 4 prepares CodeCheck for a limited, supervised alpha. The release brings the core assessment workflows together:

- HR assignment and review for coding and system-design assessments.
- Candidate coding workspace with file editing, execution, terminal, and app preview.
- Visible and hidden grading, AI-assisted review, and candidate-facing hidden-test redaction.
- System-design whiteboard and submission workflow.
- ECS Fargate workspaces with snapshot-based recovery configured for cloud deployment.

## Direct Links

- **Live application:** Not provided. Add the deployed URL before inviting participants.
- **Source code:** [Coding_Vin_DCSIL](https://github.com/VIN-DCSIL-Org/Coding_Vin_DCSIL)
- **Documentation:** [vin-dcsil-homebase](https://github.com/VIN-DCSIL-Org/vin-dcsil-homebase)
- **Project board:** [VIN-DCSIL Project Board](https://github.com/orgs/VIN-DCSIL-Org/projects/1)
- **Local revision checked:** `8d67c99` (2026-12-02); no release tag was found.

## Release Artifacts

| Artifact | Purpose |
| --- | --- |
| [feature-lock-justification.md](feature-lock-justification.md) | Alpha scope and feature-lock rationale. |
| [product-review-cuj.md](product-review-cuj.md) | Primary user journeys and measurement status. |
| [alpha-validation-evidence.md](alpha-validation-evidence.md) | Validation results, open risks, and alpha safeguards. |
| [evolved-topology.svg](evolved-topology.svg) | Current application and cloud deployment topology. |

## Decision and Evidence

**GO for a small, supervised alpha; not for a broad public launch or production use.**

- `npm test` passed; it runs the TypeScript check, not behavioral tests.
- The frontend production build passed with a large-chunk warning; the largest chunk was 1,820.54 kB (735.73 kB gzip).
- No deployed URL, current-deployment end-to-end results, independent security review, or current user-study results were provided.

## Key Risks

- Verify the deployed revision and core workflows before inviting participants.
- Review authorization, workspace isolation, hidden-test handling, and workspace recovery.
- AI scores are not calibrated against human reviewers; treat them as advisory.
- User completion, usability, and load-time impact have not been measured for this alpha.

Use test accounts and non-sensitive data, keep the cohort supervised, monitor logs, and maintain a pause/rollback plan. The feature lock limits new scope while the team validates these workflows; it does not prevent alpha use.
