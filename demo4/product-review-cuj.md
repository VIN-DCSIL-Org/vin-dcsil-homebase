# Demo 4 — Product Review Critical User Journeys

**Review date:** 2026-12-02  
**Evidence status:** The workflows below are documented product journeys. No comparable baseline/current user-study measurements were supplied for this review.

## Primary journey — Hiring manager assigns and reviews an assessment

**Persona:** Hiring manager or technical lead at a small business.  
**Goal:** Assign a relevant assessment and use the resulting candidate evidence to make a review decision without coordinating files and access manually.

1. Sign in with an HR account.
2. Select or upload a coding or system-design assessment.
3. Enter the candidate's email and assign the assessment.
4. Track its status in the assignment/results view.
5. Open the submitted work and inspect grading, AI review, and relevant work artifacts.
6. Record an Accept/Reject decision where supported.

**Documented value:** Assignment, candidate work, and review records are connected in one product. Candidate assignment notifications are not established; candidates can find assignments after signing in.

## Supporting journey — Candidate completes a coding assessment

**Persona:** Candidate completing a technical assessment.  
**Goal:** Understand the prompt, write and run a solution, and submit it without setting up a local development environment.

1. Sign in and open an assigned coding test.
2. Read the instructions and inspect the provided files.
3. Edit and save code in the browser workspace.
4. Run code and available tests; use terminal and preview features when the test requires them.
5. Submit the work and complete the follow-up workflow presented by the application.

**Documented value:** The browser workspace combines editing, execution, terminal access, preview, and submission. Demo 3 measured parts of a prior release with team-run journeys; those measurements are not a current-alpha user study.

## Supporting journey — Candidate completes a system-design assessment

**Persona:** Candidate demonstrating architecture reasoning.  
**Goal:** Explain a system design visually and leave a reviewable submission.

1. Open an assigned system-design assessment.
2. Read the prompt and construct a design on the whiteboard.
3. Use the interviewer workflow to explain design choices where enabled.
4. Allow the board to save and submit it for review.

**Documented value:** The candidate's visual work and explanations are available to the reviewer. Successful operation in the deployed alpha has not been demonstrated by the evidence supplied.

## Measurement record

| Metric | Earlier baseline | Current alpha | Change |
| --- | --- | --- | --- |
| Manager journey completion rate | Not measured; the Demo 1 document lists a proposed 100% target | Not measured | Not calculable |
| Manager time from assessment setup through decision | Not measured; the Demo 1 document lists a proposed 10-minute target | Not measured | Not calculable |
| Candidate journey completion rate | Not measured; the Demo 1 document lists a proposed 100% target | Not measured | Not calculable |
| Candidate time to complete a fixed coding test | Not measured; the Demo 1 document lists a proposed 15-minute target | Not measured | Not calculable |
| Context switches | Not measured; the earlier document lists proposed targets, not results | Not measured | Not calculable |
| Friction points and failures | Potential friction only; not validated with users | No current-alpha sessions supplied | Not comparable |

The earlier thresholds are hypotheses, not benchmark data. No percentages or reductions are calculated because there are no observed values on both sides.

## Evidence needed for a valid comparison

Use the same assessment, persona, instructions, start/end events, and success definition for baseline and current alpha. Record the date, deployment revision, participant role, completion/failure, elapsed time, number of context switches, assistance required, and observed friction for each session. Include all sessions and failures; do not report only successful runs.

Until that evidence exists, the product review supports a scope decision only. It does not establish improved usability, faster hiring decisions, candidate completion, or external user acceptance.
