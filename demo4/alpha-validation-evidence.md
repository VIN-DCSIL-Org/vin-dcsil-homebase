# Demo 4 — Alpha Release Validation Evidence

**Review date:** 2026-12-02  
**Decision:** **GO for a small, supervised alpha with explicit safeguards.** The implementation has meaningful core workflows and passes local type-check and frontend build checks. The available evidence does not establish production readiness, so alpha participation should be limited and observed.

## Validation scope and revision

The available local checks were run against the `Coding_Vin_DCSIL` working copy at HEAD `8d67c99` (2026-12-02). No immutable release tag or deployed revision was supplied. The frontend build output was directed to a temporary directory so the repository's existing `dist/` working-tree state was not overwritten. These checks support proceeding with a supervised alpha, not claiming that every deployment or operational criterion has passed.

## Checks run

| Check | Result | What it establishes |
| --- | --- | --- |
| `npm test` | **Passed** (`tsc --noEmit`, exit code 0) | TypeScript sources type-check. The package script is not a behavioral test suite. |
| `npm run build -- --outDir <temporary-directory>` | **Passed with warning**; Vite completed in 29.43 seconds | The frontend can produce a production bundle from this local working copy. Several minified chunks exceed Vite's 500 kB warning threshold; the largest reported chunk is 1,820.54 kB (735.73 kB gzip). |

These are local build checks. They do not prove that the deployed application starts, that backend services are healthy, or that a user can complete an assessment.

## Prior Demo 3 evidence boundary

Demo 3 reported team-run results of 0.75 capability parity against HackerRank, a 249 ms median round trip for 20 tests (n=5), a 131 ms median preview response (n=6), an approximately 0.96-second full-stack app start (n=3), and two concurrent apps verified. Demo 3 also states that competitor CUJs and external-user performance were not measured. These results explain why the current feature scope retains grading, review, and preview, but they are not current-alpha deployment or user-validation evidence.

## Alpha exit criteria

| Criterion | Evidence available | Status |
| --- | --- | --- |
| Feature completeness | The source and project documentation describe assignment, coding workspace, grading/review, and system-design workflows. | **Implemented scope; run the workflows with alpha participants and record gaps.** |
| Internal stability | A local type check and frontend build passed. No duration-based session, monitoring record, or failure log was supplied. | **Suitable to evaluate with close supervision; stability over time is not yet established.** |
| Repeatability | `npm test` only runs the TypeScript compiler. No repeated candidate-flow or grading test record was supplied. | **Open validation item.** Repeat core journeys and grading checks during alpha. |
| Error handling | Routes contain request validation and explicit error responses; some UI flows document error states. No observed invalid-input, workspace-startup, or grading-failure run was supplied. | **Partial, code evidence only.** Observe and record failure behavior. |
| Authentication and authorization | The implementation verifies Firebase ID tokens and reads HR roles server-side; assignment access is scoped in application code. | **Implemented, not independently validated.** Restrict participation to known users and test role/cross-account boundaries. |
| Workspace isolation | Terraform configures one ECS Fargate task per assignment, private networking, and no task role for candidate workspace tasks. | **Isolation controls are implemented in configuration; runtime isolation has not been independently reviewed.** Keep alpha access supervised; do not use sensitive data. |
| Hidden-test handling | The grading implementation keeps hidden test sources server-side and redacts hidden details in candidate-facing reports. | **Implemented in code, not verified against a deployed API.** Check the behavior during alpha. |
| Operations | Terraform defines CloudWatch log groups and a CodePipeline/CodeBuild deployment path. | **Infrastructure is configured; live monitoring/alerting and incident response are not evidenced.** Watch logs during sessions and have a named responder. |
| Workspace reliability | The application implements workspace snapshots and restore for Fargate-backed tasks. | **Implemented, recovery behavior not demonstrated.** Exercise stop/restart/restore and retain logs. |
| User acceptance | Demo 3 evidence is explicitly team-run. No external alpha participant sessions or current Product Review CUJ measurements were supplied. | **The alpha is the opportunity to collect this evidence.** Do not claim user acceptance in advance. |
| Release identity and access | Terraform defines CloudFront URL outputs, but no deployed output value was supplied. No release tag was found. | **Submission detail still needed before invitations:** record the live URL and exact deployed revision. |

## Build-size follow-up

The build succeeds, but Vite reports chunks larger than 500 kB after minification, including a 1,820.54 kB chunk (735.73 kB gzip). Before broadening access, measure the effect on initial load over the intended network and decide whether code splitting or another optimization is required. This warning is not itself a failed build, but its user impact is unmeasured.

## Safeguards and evidence to collect during alpha

1. Before invitations, publish the actual CloudFront URL and record the exact deployed commit or immutable tag.
2. Keep the cohort small and supervised; use test accounts and non-sensitive sample data, not real hiring decisions.
3. Execute the manager assignment/review and candidate coding/system-design journeys against that revision; capture expected versus actual results, dates, failures, and repeat runs.
4. Verify known passing and failing grading cases, including candidate-facing hidden-test redaction.
5. Exercise workspace start, idle stop, snapshot/restore, and a failure/recovery case; retain relevant logs.
6. Restrict access to known participants, watch CloudWatch logs during sessions, identify a responder, and have a pause/rollback plan.
7. Complete the team's security review of role enforcement, cross-candidate isolation, hidden tests, and workspace threat boundaries before expanding access.
8. Collect Product Review CUJ sessions as described in [product-review-cuj.md](product-review-cuj.md).
9. Reassess the large-chunk warning using measured load behavior.

## Alpha decision

**GO for a limited, supervised alpha, with the safeguards above.** There is enough implemented product to learn from a small cohort; waiting for production-level proof would defeat the purpose of an alpha. Be transparent that deployed end-to-end behavior, recovery, security review, and user acceptance remain to be established. This is not a GO for a broad public launch or production use.

## Related documentation

- [Feature-lock justification](feature-lock-justification.md)
- [Product Review CUJ](product-review-cuj.md)
- [Updated system topology](evolved-topology.svg)
- [Demo 3 pivot contract](../demo3/pivot-contract.md)
