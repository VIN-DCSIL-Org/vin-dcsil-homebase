# Demo 4 — Alpha Feature-Lock Justification

**Review date:** 2026-12-02  
**Status:** Recommend locking this scope for a small, supervised alpha. The lock prevents scope growth; it does not prevent alpha use. Team sign-off should be recorded with the rollout.

## Proposed alpha scope

The freeze covers the existing end-to-end assessment workflows:

- **Hiring manager:** sign in with an HR role, create a coding or system-design assignment, assign it to a candidate, and review the candidate's work and assessment record.
- **Coding candidate:** sign in, open an assigned test, read the instructions, edit and save workspace files, run code or tests, use the terminal and app preview when available, and submit.
- **System-design candidate:** open an assigned design prompt, create and autosave a whiteboard, use the associated interviewer workflow, and submit for review.
- **Hiring manager review:** inspect assignment status, visible and hidden grading outcomes, AI review information, and submitted work; record or undo an Accept/Reject decision where supported.

This boundary follows the product workflows in the application and the competitive-parity capabilities documented for Demo 3. The current implementation uses Firebase Authentication and server-side role lookup, a Node.js/TypeScript backend, browser-based React UI, and Docker or ECS Fargate workspace providers. The cloud topology is documented in [evolved-topology.svg](evolved-topology.svg).

## Why freeze

The highest-value alpha question is whether people can complete the existing workflows and where they encounter friction, not whether another feature can be added. A feature lock protects time for validation and fixes while a small cohort tries the product. It does not mean the feature set is incomplete or that an alpha must wait for production-level evidence.

The Demo 3 results support keeping grading, AI review, and candidate preview in the product scope, but those were team-run results from a prior sprint. They do not prove the current cloud deployment or the current alpha's readiness.

The prior Demo 3 measurements were a 0.75 parity ratio against HackerRank, a 249 ms median grading round trip for 20 tests (n=5), a 131 ms median preview-page response through the tunnel (n=6), an approximately 0.96-second full-stack app start (n=3), and two concurrent preview apps verified. These measurements came from team-run journeys on 2026-11-19; they are historical context, not Demo 4 acceptance results or competitor speed comparisons.

## Freeze rules

During the proposed freeze:

1. Do not add assessment types, new candidate-facing surfaces, or new integrations.
2. Allow defect fixes and work required for security, privacy, accessibility, reliability, performance, and alpha validation.
3. Treat AI-generated scores and feedback as advisory until agreement with human reviewers is measured.
4. Do not describe the product as production-ready or as having passed the alpha gate without the evidence listed in [alpha-validation-evidence.md](alpha-validation-evidence.md).
5. Revisit scope only after the [Product Review CUJ](product-review-cuj.md) and alpha exit evidence have been reviewed.

## Deferred or unverified

- Plagiarism detection and paste tracking.
- Independent calibration of AI code and communication ratings against human reviewers.
- Real-candidate and real-hiring-manager completion rates and task timings.
- Deployed concurrency, recovery, and failure-response behavior.
- Security review of authorization boundaries, workspace isolation, hidden-test handling, and candidate data.
- Assignment invitation email: the current documentation says candidates sign in to find assigned tests; a working notification flow is not established.
- Any claim of feature parity, speed advantage, or readiness beyond the evidence recorded for the specific demo.

## Product Review CUJ status

The workflows and measurement fields are in [product-review-cuj.md](product-review-cuj.md). The earlier baseline defines **proposed** targets, not observed baseline results. No comparable current-alpha user measurements were supplied, so completion-rate or time-improvement claims would be unsupported.

## Decision

**GO for a controlled alpha with the scope above.** Keep the cohort small and supervised, prioritize defects and safety issues over new features, and collect the missing deployment, workflow, security, reliability, and user evidence during the alpha. This decision is not approval for an unsupervised public launch or a production-readiness claim.
