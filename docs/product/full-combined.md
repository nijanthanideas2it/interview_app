# INTERVIEW-APP-BRD-01 — interview_app

**Source idea:** INTERVIEW-APP-IDEA-01 | **Status:** pending

---

## 1. Business Context

**Problem statement:** The internal Interview-Readiness Program lacks enough senior mentors to run consistent, timely technical mock interviews at scale; evaluations vary by mentor and are insufficiently auditable, while client-JD-driven preparation must happen quickly.
**Business objective:** Enable a single organization to conduct realistic, evidence-based technical mock interviews and calibrated bench assessments, while retaining mentor accountability for every released result.
**Success metrics:** Within 60 days of launch, 100% of pre-client mocks run through the platform; by day 90, at least 80% of weekly program mocks run through it. Reduce mentor time per assessed candidate to 15 minutes or less and produce JD-to-readiness reports within 48 hours. Achieve candidate fairness ratings of at least 4/5, abandonment below 5%, and no released go verdict with unresolved integrity flags. Track whether candidates rated go clear client interviews at least twice the historical rate.
**Stakeholders:** Candidate (bench engineer), Mentor / Reviewer, Program owner, Staffing/Sales coordinator, Question-bank Curator, Interview-Readiness Program leadership

## 2. Business Capabilities

_Capabilities are minted at module decomposition; not yet decomposed._

## 3. Assumptions & Constraints

### Assumptions

- **ASM-01:** The existing Readiness Tracker can accept the program outputs required for bench assessments.
  Risk if wrong: Bench-assessment results may require a manual interim process or a revised scope decision. | Source: stated_in_idea
- **ASM-02:** The organization will define whether a mentor-signed AI session counts toward the required-interviewer policy for certification-gate mocks.
  Risk if wrong: Platform results could be used inconsistently in certification decisions. | Source: stated_in_idea
- **ASM-03:** The v1 editor's code-execution capability remains undecided.
  Risk if wrong: Interview design and candidate expectations could diverge from the delivered capability. | Source: stated_in_idea
- **ASM-04:** Speech recognition will be sufficiently robust for Hindi and Tamil accents after validation with internal engineers.
  Risk if wrong: Candidates may receive an unfair experience or incomplete assessment evidence. | Source: stated_in_idea

### Constraints

- **CON-01** [organizational]: v1 is for internal use by a single organization. | Source: stated_in_idea
- **CON-02** [organizational]: The Staffing/Sales coordinator manually sends each scheduled-session link to the candidate in v1. | Source: stated_in_idea
- **CON-03** [organizational]: User access and provisioning in v1 use company SSO with roles. | Source: stated_in_idea
- **CON-04** [timeline]: A client-JD readiness report is targeted within 24–48 hours after the client JD arrives. | Source: stated_in_idea
- **CON-05** [timeline]: A candidate scorecard is targeted within 24 hours after mentor sign-off. | Source: stated_in_idea
- **CON-06** [regulatory]: The platform must support the candidate's right to view their own assessment data and retain recordings for 12 months before purge, with configurable retention. | Source: stated_in_idea

## 4. Personas

### PERSONA-01 — Candidate (bench engineer)
Goals: Complete a fair, realistic technical mock interview., Understand strengths, gaps, and an improvement plan from a released scorecard., Review their own recorded evidence after results are released.
Pain points: Mock quality and standards can vary across human interviewers., It is difficult to know precisely what to improve before a client interview., Technical or bandwidth problems can increase interview anxiety.
Source: stated_in_idea

### PERSONA-02 — Mentor / Reviewer
Goals: Review assessment evidence efficiently., Apply human judgment and sign off trustworthy scorecards., Identify results requiring revision or integrity follow-up.
Pain points: Conducting full mocks consumes substantial senior delivery time., Inconsistent evidence makes scores hard to defend., AI recommendations require calibration against the human bar.
Source: stated_in_idea

### PERSONA-03 — Program owner
Goals: Run individual and cohort assessment waves., Monitor sessions, outcomes, integrity flags, and reviewer workload., Use assessment results in the existing readiness program.
Pain points: Assessment operations do not scale through manual mentoring alone., Program visibility is fragmented., Calibration and integrity exceptions need active oversight.
Source: stated_in_idea

### PERSONA-04 — Staffing/Sales coordinator
Goals: Create a targeted pre-client mock from a client JD., Select shortlisted candidates and arrange their sessions., Receive readiness reports in time for client preparation.
Pain points: Client interview requirements can arrive with little notice., Manual mentor scheduling cannot reliably support parallel mocks., Session links must be sent manually in v1.
Source: stated_in_idea

### PERSONA-05 — Question-bank Curator
Goals: Maintain calibrated assessment material and answer guidance., Keep JD-mapping coverage current., Review material created for uncovered skills.
Pain points: Question-bank gaps can undermine targeted interview plans., Uncalibrated material must be distinguishable from approved content., Updates must reach future interviews without engineering work.
Source: stated_in_idea

## 5. Data Entities

### ENT-01 — Candidate Profile
The program record that represents a candidate's resume-based claims, role context, and Skill Depth Matrix self-ratings for interview preparation.
Business owner: Program owner
Related entities: Interview Plan (provides candidate context for), Interview Session (is assessed through), Draft Scorecard (receives)
Used by features: `FEAT-02` — Candidate Profile Preparation, `FEAT-04` — Client JD Intake and Skill Mapping, `FEAT-05` — JD-Targeted Interview Planning, `FEAT-06` — Bench Assessment Wave Planning, `FEAT-09` — Live Technical Interview, `FEAT-12` — Candidate Scorecard and Evidence Access
Created by journey: `JRN-02` — Program owner initiates a bench assessment wave
Updated by journeys: `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock, `JRN-02` — Program owner initiates a bench assessment wave
Source: stated_in_idea

### ENT-02 — Client JD Input
A client job description, technical-requirements document, text, or client email used to define a pre-client mock.
Business owner: Staffing/Sales coordinator
Related entities: Skill Mapping and Coverage Report (is assessed by), Interview Plan (drives)
Used by features: `FEAT-04` — Client JD Intake and Skill Mapping, `FEAT-05` — JD-Targeted Interview Planning
Created by journey: `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock
Source: stated_in_idea

### ENT-03 — Skill Mapping and Coverage Report
The business assessment of a Client JD Input against required skills, seniority, domain context, and available calibrated assessment coverage.
Business owner: Question-bank Curator
Related entities: Client JD Input (interprets), Question Bank (measures coverage against), Interview Plan (informs)
Used by features: `FEAT-03` — Question Bank Curation, `FEAT-04` — Client JD Intake and Skill Mapping
Created by journey: `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock
Updated by journeys: `JRN-06` — Question-bank Curator maintains assessment material
Source: stated_in_idea

### ENT-04 — Question Bank
The maintained collection of calibrated technical questions, probe ladders, answer guidance, wrong-answer traps, and mapping tags used to compose interviews.
Business owner: Question-bank Curator
Related entities: Interview Plan (supplies questions to), Skill Mapping and Coverage Report (provides coverage for)
Used by features: `FEAT-03` — Question Bank Curation, `FEAT-04` — Client JD Intake and Skill Mapping, `FEAT-05` — JD-Targeted Interview Planning, `FEAT-06` — Bench Assessment Wave Planning
Created by journey: `JRN-06` — Question-bank Curator maintains assessment material
Updated by journeys: `JRN-06` — Question-bank Curator maintains assessment material
Source: stated_in_idea

### ENT-05 — Interview Plan
The approved composition of a technical interview, including its purpose-specific weighting, selected assessment material, and candidate context.
Business owner: Program owner
Related entities: Candidate Profile (is tailored to), Client JD Input (may be weighted by), Question Bank (draws from), Interview Session (governs)
States: Prepared, Scheduled, Completed, Cancelled
Transitions:
  - Prepared → Scheduled (triggered by: A coordinator or program owner schedules an interview session., if: A candidate and a valid interview plan are selected.)
  - Scheduled → Completed (triggered by: The candidate completes the interview session., if: The session reaches completion.)
  - Prepared → Cancelled (triggered by: The organizer cancels the planned session., if: No interview session has started.)
  - Scheduled → Cancelled (triggered by: The organizer cancels the scheduled session., if: The interview session has not started.)
Used by features: `FEAT-02` — Candidate Profile Preparation, `FEAT-05` — JD-Targeted Interview Planning, `FEAT-06` — Bench Assessment Wave Planning, `FEAT-07` — Interview Scheduling and Manual Invitation, `FEAT-09` — Live Technical Interview
Created by journey: `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock
Updated by journeys: `JRN-02` — Program owner initiates a bench assessment wave
Source: stated_in_idea

### ENT-06 — Interview Session
A scheduled or completed AI-conducted technical mock containing the candidate's interview participation, assessment evidence, and integrity-related signals.
Business owner: Program owner
Related entities: Interview Plan (is conducted from), Draft Scorecard (produces), Candidate Profile (assesses)
States: Scheduled, In Progress, Completed, Abandoned, Cancelled
Transitions:
  - Scheduled → In Progress (triggered by: The candidate starts the session after pre-flight., if: The scheduled session is available.)
  - In Progress → Completed (triggered by: The interview concludes., if: The planned interview is completed.)
  - In Progress → Abandoned (triggered by: The candidate cannot continue or leaves the session., if: The session cannot be resumed.)
  - Scheduled → Cancelled (triggered by: The organizer cancels the session., if: The session has not started.)
Used by features: `FEAT-07` — Interview Scheduling and Manual Invitation, `FEAT-08` — Candidate Pre-flight and Practice, `FEAT-09` — Live Technical Interview, `FEAT-10` — Auditable Scorecard Drafting, `FEAT-11` — Mentor Scorecard Review and Release, `FEAT-12` — Candidate Scorecard and Evidence Access, `FEAT-13` — Program Oversight
Updated by journeys: `JRN-03` — Candidate completes a technical mock interview, `JRN-02` — Program owner initiates a bench assessment wave
Source: stated_in_idea

### ENT-07 — Draft Scorecard
The evidence-based assessment recommendation prepared after an Interview Session and subject to mentor review before release.
Business owner: Mentor / Reviewer
Related entities: Interview Session (assesses), Candidate Profile (is issued to), Client-Readiness Report (contributes to)
States: Draft, Pending Review, Returned for Revision, Signed Off, Released
Transitions:
  - Draft → Pending Review (triggered by: The completed Interview Session is assessed., if: Interview evidence is available.)
  - Pending Review → Returned for Revision (triggered by: A Mentor / Reviewer requests revision., if: The evidence or recommendation requires correction.)
  - Returned for Revision → Pending Review (triggered by: The revised scorecard is prepared., if: Requested revision is complete.)
  - Pending Review → Signed Off (triggered by: A Mentor / Reviewer signs off., if: No unresolved issue prevents approval.)
  - Signed Off → Released (triggered by: The approved result is made available to the Candidate., if: The scorecard is signed off.)
Used by features: `FEAT-10` — Auditable Scorecard Drafting, `FEAT-11` — Mentor Scorecard Review and Release, `FEAT-12` — Candidate Scorecard and Evidence Access, `FEAT-13` — Program Oversight
Created by journey: `JRN-03` — Candidate completes a technical mock interview
Updated by journeys: `JRN-04` — Mentor reviews and releases a scorecard
Source: stated_in_idea

### ENT-08 — Client-Readiness Report
The client-JD-specific outcome summarizing readiness, gaps, and a targeted refresh plan for selected candidates.
Business owner: Staffing/Sales coordinator
Related entities: Client JD Input (is specific to), Draft Scorecard (summarizes)
Used by features: `FEAT-10` — Auditable Scorecard Drafting, `FEAT-11` — Mentor Scorecard Review and Release
Created by journey: `JRN-04` — Mentor reviews and releases a scorecard
Updated by journeys: `JRN-04` — Mentor reviews and releases a scorecard
Source: stated_in_idea

### ENT-09 — Assessment Wave
An individual or cohort arrangement for a primary-skill bench assessment at a selected stack and band.
Business owner: Program owner
Related entities: Candidate Profile (includes), Interview Plan (creates), Interview Session (schedules)
States: Planned, Scheduled, In Progress, Completed, Cancelled
Transitions:
  - Planned → Scheduled (triggered by: The Program owner confirms the assessment wave., if: Candidates, stack, and band are selected.)
  - Scheduled → In Progress (triggered by: The first scheduled session starts., if: At least one candidate starts.)
  - In Progress → Completed (triggered by: All intended sessions are resolved., if: No outstanding scheduled session remains.)
  - Planned → Cancelled (triggered by: The Program owner cancels the wave., if: No session has started.)
Used by features: `FEAT-06` — Bench Assessment Wave Planning, `FEAT-07` — Interview Scheduling and Manual Invitation, `FEAT-13` — Program Oversight
Created by journey: `JRN-02` — Program owner initiates a bench assessment wave
Updated by journeys: `JRN-02` — Program owner initiates a bench assessment wave
Source: stated_in_idea

## 6. User Journeys

### JRN-01 — Staffing/Sales coordinator prepares a client-JD mock
Primary actor: `PERSONA-04` — Staffing/Sales coordinator
Preconditions:
  - The coordinator has access through Company SSO Role Access.
  - A client technical-interview need and shortlisted candidate are available.
Steps:
  1. Submit the Client JD Input and select the shortlisted candidate or candidates.
  2. Review the Skill Mapping and Coverage Report.
  3. Decide whether coverage gaps or UNCALIBRATED material permit planning to continue.
  4. Create and confirm a JD-targeted Interview Plan.
  5. Schedule the Interview Session.
  6. Obtain the scheduled-session link.
  7. Manually send the session link to each selected Candidate.
Decision points:
  - Is the Client JD Input sufficiently clear to identify technical requirements? — Yes → Create the Skill Mapping and Coverage Report. | No → Obtain clearer client requirements before planning.
  - Does calibrated Question Bank coverage exist for the required skills? — Yes → Compose the plan from calibrated material. | No → Show coverage gaps, mark generated questions UNCALIBRATED, and queue them for curator review.
  - Is the Interview Plan usable for the selected Candidate? — Yes → Schedule the session. | No → Revise candidate context, coverage, or plan focus.
Outcome: A Scheduled Interview Session exists and the coordinator has manually sent its link to the Candidate.
Alternate flows:
  - If A coverage gap exists but the coordinator chooses to proceed. → The plan retains the visible gap and uses any generated material marked UNCALIBRATED.
  - If More than one candidate is selected. → The coordinator creates and schedules an appropriate session for each selected candidate.
Exception flows:
  - If The client requirement remains insufficient. → No plan is scheduled until the coordinator obtains clarification.
  - If The candidate becomes unavailable before the session. → The coordinator reschedules or cancels the Interview Session.

### JRN-02 — Program owner initiates a bench assessment wave
Primary actor: `PERSONA-03` — Program owner
Preconditions:
  - The Program owner has access through Company SSO Role Access.
  - Candidate Profiles and the relevant Skill Depth Matrix context are available.
Steps:
  1. Select an individual candidate or cohort.
  2. Select the target stack and band.
  3. Choose standard assessment or weekly-mock mode.
  4. Create the Assessment Wave.
  5. Review the resulting bench-assessment Interview Plans.
  6. Schedule the resulting Interview Sessions.
  7. Monitor progress and follow up on unresolved sessions or exceptions.
Decision points:
  - Is this an individual assessment or cohort wave? — Yes → If cohort, create sessions for the selected participant group. | No → Create a single-candidate assessment.
  - Is weekly-mock mode required? — Yes → Use the 40-minute rotated-question mode. | No → Use the standard bench-assessment plan.
  - Can the plan cover the required matrix items and dimensions? — Yes → Confirm and schedule the plan. | No → Keep the wave planned until the coverage issue is resolved.
Outcome: An Assessment Wave with scheduled bench-assessment sessions is underway.
Alternate flows:
  - If A candidate needs a shorter intensive weekly mock. → The owner uses weekly-mock mode with rotated questions.
Exception flows:
  - If A required coverage gap cannot be resolved. → The affected session is not scheduled.

### JRN-03 — Candidate completes a technical mock interview
Primary actor: `PERSONA-01` — Candidate (bench engineer)
Preconditions:
  - The Candidate has received a manually sent valid session link.
  - The Interview Session is Scheduled.
Steps:
  1. Open the session link.
  2. Complete microphone, camera, network, and browser checks.
  3. Complete the unscored practice question.
  4. Review the interview-format explanation.
  5. Start the live technical interview.
  6. Participate in questions, deeper probes, and any shared-editor discussion.
  7. Complete the interview or report an issue that prevents continuation.
Decision points:
  - Does the Candidate pass pre-flight readiness? — Yes → Start the live interview. | No → Use the available fallback or arrange rescheduling.
  - Is bandwidth sufficiently stable for the standard interview experience? — Yes → Continue with the standard session experience. | No → Continue in audio-only fallback where possible.
  - Can the Candidate continue the session? — Yes → Complete the planned interview. | No → Mark the session Abandoned and refer it for organizer follow-up.
Outcome: The Interview Session is Completed with assessment evidence, or is Abandoned for business follow-up.
Alternate flows:
  - If The Candidate requests accessibility support. → The Candidate uses captions or requests a question repeat.
  - If Bandwidth is degraded but participation remains possible. → The Candidate continues in audio-only fallback.
Exception flows:
  - If Pre-flight cannot be completed. → The session does not start and is rescheduled or cancelled.
  - If The session cannot continue. → The session becomes Abandoned and no result is released until appropriate follow-up.

### JRN-04 — Mentor reviews and releases a scorecard
Primary actor: `PERSONA-02` — Mentor / Reviewer
Preconditions:
  - An Interview Session is Completed.
  - A Draft Scorecard is Pending Review.
Steps:
  1. Open the Draft Scorecard and its assessment evidence.
  2. Review questions, answers, rubric rationale, scores, and flagged moments.
  3. Review integrity flags.
  4. Decide whether the draft requires revision.
  5. Sign off an acceptable scorecard.
  6. Release the signed-off scorecard to the Candidate.
  7. For a client-JD mock, make the Client-Readiness Report available to the Staffing/Sales coordinator.
Decision points:
  - Is the evidence sufficient and the recommendation appropriate? — Yes → Proceed to integrity review and sign-off. | No → Return the Draft Scorecard for revision.
  - Are integrity flags unresolved for a go verdict? — Yes → Do not release the go verdict; require follow-up. | No → Sign off and release the scorecard.
  - Is this a client-JD mock? — Yes → Provide the Client-Readiness Report to the coordinator after sign-off. | No → Complete the bench-assessment release workflow.
Outcome: A signed-off scorecard is released to the Candidate, with the applicable program or client-readiness outcome available.
Alternate flows:
  - If The scorecard needs correction. → The mentor returns it for revision and reviews the revised draft.
Exception flows:
  - If Integrity concerns remain unresolved. → The result is held from release pending appropriate business follow-up.

### JRN-05 — Candidate reviews released scorecard and evidence
Primary actor: `PERSONA-01` — Candidate (bench engineer)
Preconditions:
  - A signed-off scorecard has been released to the Candidate.
Steps:
  1. Open the released scorecard.
  2. Review assessment outcomes and improvement guidance.
  3. Open evidence-marked recording replay if desired.
  4. Use the feedback to prepare for subsequent program activity or a client interview.
Decision points:
  - Does the Candidate want to review interview evidence? — Yes → Replay their own evidence-marked recording. | No → Use the scorecard and improvement plan without replay.
Outcome: The Candidate has transparent access to their own released feedback and evidence.
Exception flows:
  - If The scorecard has not yet been released. → The Candidate is informed that mentor review is still in progress.

### JRN-06 — Question-bank Curator maintains assessment material
Primary actor: `PERSONA-05` — Question-bank Curator
Preconditions:
  - The curator has access through Company SSO Role Access.
Steps:
  1. Open the Question Bank Workspace or Coverage Review Queue.
  2. Review existing assessment material or a queued UNCALIBRATED item.
  3. Update or add questions, probe ladders, answer guidance, and mapping tags as appropriate.
  4. Record the curation decision.
  5. Make calibrated material available for future eligible plans.
Decision points:
  - Is the queued material suitable for calibration? — Yes → Calibrate and maintain it in the Question Bank. | No → Decline it while retaining the related coverage gap for follow-up.
Outcome: Question Bank coverage and calibration status are updated for future planning.
Exception flows:
  - If The curator cannot establish suitable coverage for a needed skill. → The gap remains visible to planning stakeholders.

### JRN-07 — Program owner monitors assessment operations
Primary actor: `PERSONA-03` — Program owner
Preconditions:
  - Program assessment activity exists.
  - The Program owner has access through Company SSO Role Access.
Steps:
  1. Open the Program Dashboard.
  2. Review Interview Sessions, scores, integrity flags, and reviewer workload.
  3. Identify exceptions requiring operational follow-up.
  4. Export tracker data for the existing readiness program when needed.
Decision points:
  - Are unresolved integrity or operational exceptions present? — Yes → Follow up through the responsible business workflow before relying on affected outcomes. | No → Continue routine program monitoring.
  - Is tracker data needed outside the platform? — Yes → Export the available tracker data. | No → Continue monitoring in the dashboard.
Outcome: The Program owner has operational oversight and, where needed, tracker data for the existing readiness program.
Exception flows:
  - If Tracker export cannot be completed. → The Program owner uses the available dashboard information and resolves the export issue before relying on an external tracker.

## 7. User Flows

### FLOW-01 (JRN-01)
Screens: SCR-01 → SCR-05 → SCR-06 → SCR-07 → SCR-09
- Branch at `SCR-05`: Client requirements are insufficiently clear. → Return to the coordinator to obtain clarification; do not create a plan.
- Branch at `SCR-06`: Calibrated Question Bank coverage is incomplete. → Show the gap, mark generated material UNCALIBRATED, and queue curator review.
- Branch at `SCR-07`: The plan is not usable for the selected Candidate. → Return to candidate context, coverage, or plan focus.
- Branch at `SCR-09`: The session is scheduled. → Provide the link for the coordinator to send manually.
Cancellation: Cancelling before the interview starts marks the Interview Plan or Interview Session Cancelled; no interview evidence or scorecard is created.

### FLOW-02 (JRN-02)
Screens: SCR-01 → SCR-08 → SCR-07 → SCR-09 → SCR-15
- Branch at `SCR-08`: Cohort mode is selected. → Create plans and sessions for the selected participant group.
- Branch at `SCR-08`: Weekly-mock mode is selected. → Use the 40-minute rotated-question plan.
- Branch at `SCR-07`: Required matrix coverage is unavailable. → Keep the affected plan or wave planned pending resolution.
- Branch at `SCR-15`: A scheduled session has an exception. → Follow up through the responsible assessment workflow.
Cancellation: Cancelling a planned or unstarted wave marks it Cancelled; completed or active sessions are handled individually.

### FLOW-03 (JRN-03)
Screens: SCR-10 → SCR-11
- Branch at `SCR-10`: Readiness checks pass. → Enter the Live Interview.
- Branch at `SCR-10`: Bandwidth is degraded but participation remains possible. → Continue using audio-only fallback.
- Branch at `SCR-10`: Pre-flight cannot be completed. → Do not start the session; arrange rescheduling or cancellation.
- Branch at `SCR-11`: The Candidate completes the planned interview. → Mark the Interview Session Completed and prepare assessment evidence.
- Branch at `SCR-11`: The Candidate cannot continue. → Mark the Interview Session Abandoned for organizer follow-up.
Cancellation: Leaving after the interview has started results in an Abandoned Interview Session unless the session can be resumed.

### FLOW-04 (JRN-04)
Screens: SCR-01 → SCR-12 → SCR-13
- Branch at `SCR-12`: Evidence or recommendation requires correction. → Return the Draft Scorecard for revision.
- Branch at `SCR-12`: A go verdict has unresolved integrity flags. → Hold release pending business follow-up.
- Branch at `SCR-12`: The scorecard is signed off for a client-JD mock. → Release the candidate scorecard and provide the Client-Readiness Report to the coordinator.
- Branch at `SCR-12`: The scorecard is signed off for a bench assessment. → Release the candidate scorecard and complete the program outcome workflow.
Cancellation: Leaving review without a sign-off leaves the Draft Scorecard Pending Review; no result is released.

### FLOW-05 (JRN-05)
Screens: SCR-01 → SCR-14
- Branch at `SCR-14`: The Candidate chooses evidence review. → Replay the Candidate’s own evidence-marked recording.
- Branch at `SCR-14`: No released scorecard exists. → Inform the Candidate that results remain under review.
Cancellation: Leaving the scorecard does not change its released status; the Candidate may return during the retention period.

### FLOW-06 (JRN-06)
Screens: SCR-01 → SCR-03 → SCR-04
- Branch at `SCR-04`: Queued material is suitable for calibration. → Maintain it as calibrated Question Bank material.
- Branch at `SCR-04`: Queued material is unsuitable for calibration. → Decline it and retain the coverage gap for follow-up.
Cancellation: Leaving without recording a decision leaves the material in its current curation state.

### FLOW-07 (JRN-07)
Screens: SCR-01 → SCR-15
- Branch at `SCR-15`: Unresolved integrity or operational exceptions are present. → Follow up through the responsible workflow.
- Branch at `SCR-15`: Tracker data is required. → Export available tracker data.
- Branch at `SCR-15`: Tracker export cannot be completed. → Use dashboard information and resolve the export issue before relying on external tracker data.
Cancellation: Leaving the dashboard does not change assessment records or outstanding exceptions.

## 8. Screens

### SCR-01 — Business Workspace
Purpose: Provide each internal role an entry point to its permitted business workflows.
Primary actor: `PERSONA-03` — Program owner
Entry conditions: The user has entered through company SSO with roles.
Exit conditions: The user opens an allowed workflow or leaves the workspace.
Main actions: Open permitted assessment, review, curation, or oversight work.
Key elements: Role-relevant workflow access, Outstanding work indicators
Related features: `FEAT-01` — Company SSO Role Access
Related journeys: `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock, `JRN-02` — Program owner initiates a bench assessment wave, `JRN-04` — Mentor reviews and releases a scorecard, `JRN-05` — Candidate reviews released scorecard and evidence, `JRN-06` — Question-bank Curator maintains assessment material, `JRN-07` — Program owner monitors assessment operations
Source: system_proposed

### SCR-02 — Candidate Profile
Purpose: Prepare and review candidate context for interview planning.
Primary actor: `PERSONA-03` — Program owner
Entry conditions: The candidate is in the internal program.
Exit conditions: Candidate context is confirmed for planning or the user leaves without changes.
Main actions: Review resume-based claims, Review role context, Review Skill Depth Matrix self-ratings
Key elements: Candidate Profile, Resume-based claims, Skill Depth Matrix self-ratings
Related features: `FEAT-02` — Candidate Profile Preparation
Source: system_proposed

### SCR-03 — Question Bank Workspace
Purpose: Maintain calibrated assessment material.
Primary actor: `PERSONA-05` — Question-bank Curator
Entry conditions: The curator has access to curation work.
Exit conditions: Assessment material is saved or the curator leaves the workspace.
Main actions: Maintain questions, Maintain probe ladders, Maintain answer guidance, Maintain mapping tags
Key elements: Question Bank, Calibration status, Mapping tags
Related features: `FEAT-03` — Question Bank Curation
Related journeys: `JRN-06` — Question-bank Curator maintains assessment material
Source: system_proposed

### SCR-04 — Coverage Review Queue
Purpose: Review uncovered-skill material requiring curator action.
Primary actor: `PERSONA-05` — Question-bank Curator
Entry conditions: UNCALIBRATED questions or coverage gaps exist.
Exit conditions: The curator records a review decision or leaves the item pending.
Main actions: Review UNCALIBRATED questions, Calibrate material, Decline material, Review coverage gaps
Key elements: UNCALIBRATED marker, Related Client JD skill, Curator decision
Related features: `FEAT-03` — Question Bank Curation
Related journeys: `JRN-06` — Question-bank Curator maintains assessment material
Source: system_proposed

### SCR-05 — Client JD Intake
Purpose: Capture the client requirement and select candidates for a pre-client mock.
Primary actor: `PERSONA-04` — Staffing/Sales coordinator
Entry conditions: A client technical-interview need exists.
Exit conditions: A Client JD Input is submitted for mapping or the coordinator cancels intake.
Main actions: Submit client document, text, or email, Select shortlisted candidates
Key elements: Client JD Input, Candidate selection
Related features: `FEAT-04` — Client JD Intake and Skill Mapping
Related journeys: `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock
Source: system_proposed

### SCR-06 — Skill Mapping Review
Purpose: Review the client-JD skill assessment and question-bank coverage.
Primary actor: `PERSONA-04` — Staffing/Sales coordinator
Entry conditions: A Client JD Input has been submitted.
Exit conditions: The organizer proceeds to plan composition or returns to clarify the Client JD Input.
Main actions: Review required skills, Review coverage gaps, Proceed with planning
Key elements: Skill Mapping and Coverage Report, Coverage gaps, UNCALIBRATED material
Related features: `FEAT-04` — Client JD Intake and Skill Mapping
Related journeys: `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock
Source: system_proposed

### SCR-07 — Interview Plan Review
Purpose: Confirm the composition of a targeted or bench assessment interview.
Primary actor: `PERSONA-04` — Staffing/Sales coordinator
Entry conditions: Candidate context and applicable planning inputs are available.
Exit conditions: The Interview Plan is prepared, revised, or abandoned.
Main actions: Review interview focus, Confirm weighting, Review selected assessment material, Prepare plan
Key elements: Interview Plan, Candidate context, Assessment coverage
Related features: `FEAT-05` — JD-Targeted Interview Planning, `FEAT-06` — Bench Assessment Wave Planning
Related journeys: `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock, `JRN-02` — Program owner initiates a bench assessment wave
Source: system_proposed

### SCR-08 — Assessment Wave Setup
Purpose: Create and organize an individual or cohort bench assessment.
Primary actor: `PERSONA-03` — Program owner
Entry conditions: Candidates and a selected stack and band are available.
Exit conditions: The Assessment Wave is planned or the owner cancels setup.
Main actions: Select participants, Select stack and band, Choose individual or cohort mode, Choose weekly-mock mode
Key elements: Assessment Wave, Participant list, Stack, Band, Weekly-mock mode
Related features: `FEAT-06` — Bench Assessment Wave Planning
Related journeys: `JRN-02` — Program owner initiates a bench assessment wave
Source: system_proposed

### SCR-09 — Interview Scheduling
Purpose: Schedule an interview and obtain the manual invitation link.
Primary actor: `PERSONA-04` — Staffing/Sales coordinator
Entry conditions: An Interview Plan is Prepared.
Exit conditions: The Interview Session is scheduled, rescheduled, or cancelled.
Main actions: Choose appointment, Schedule session, Obtain session link, Cancel or reschedule
Key elements: Interview Session appointment, Scheduled-session link, Session status
Related features: `FEAT-07` — Interview Scheduling and Manual Invitation
Related journeys: `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock, `JRN-02` — Program owner initiates a bench assessment wave
Source: system_proposed

### SCR-10 — Candidate Pre-flight
Purpose: Confirm readiness and orient the candidate before a live interview.
Primary actor: `PERSONA-01` — Candidate (bench engineer)
Entry conditions: The Candidate opens a valid scheduled-session link.
Exit conditions: The candidate starts the interview, enters audio-only fallback, or reports an unresolved issue.
Main actions: Complete readiness checks, Complete practice question, Request question repeat, Enable captions
Key elements: Readiness checks, Unscored practice question, Interview-format explanation, Audio-only fallback
Related features: `FEAT-08` — Candidate Pre-flight and Practice
Related journeys: `JRN-03` — Candidate completes a technical mock interview
Source: system_proposed

### SCR-11 — Live Interview
Purpose: Conduct the candidate’s plan-led technical mock.
Primary actor: `PERSONA-01` — Candidate (bench engineer)
Entry conditions: The Interview Session is Scheduled and pre-flight is complete.
Exit conditions: The session is completed, abandoned, or cancelled.
Main actions: Participate in technical interview, Use shared code-editor pane, Request question repeat
Key elements: AI interviewer, Technical questions and probes, Shared code-editor pane, Interview progress
Related features: `FEAT-09` — Live Technical Interview
Related journeys: `JRN-03` — Candidate completes a technical mock interview
Source: system_proposed

### SCR-12 — Scorecard Review
Purpose: Enable mentor evidence review and sign-off decision-making.
Primary actor: `PERSONA-02` — Mentor / Reviewer
Entry conditions: A Draft Scorecard is Pending Review.
Exit conditions: The scorecard is signed off or returned for revision.
Main actions: Review assessment evidence, Review integrity flags, Sign off, Return for revision
Key elements: Draft Scorecard, Question-and-answer evidence, Rubric rationale, Integrity flags, Mentor sign-off
Related features: `FEAT-10` — Auditable Scorecard Drafting, `FEAT-11` — Mentor Scorecard Review and Release
Related journeys: `JRN-04` — Mentor reviews and releases a scorecard
Source: system_proposed

### SCR-13 — Client-Readiness Report
Purpose: Provide the coordinator with the approved JD-specific readiness outcome.
Primary actor: `PERSONA-04` — Staffing/Sales coordinator
Entry conditions: A client-JD mock scorecard has been signed off.
Exit conditions: The coordinator uses the report for client preparation or leaves it for later review.
Main actions: Review readiness guidance, Review JD-specific gaps, Review targeted refresh plan
Key elements: Go / go-with-coaching / not-ready guidance, JD-specific gaps, Refresh plan
Related features: `FEAT-11` — Mentor Scorecard Review and Release
Related journeys: `JRN-04` — Mentor reviews and releases a scorecard
Source: system_proposed

### SCR-14 — Candidate Scorecard
Purpose: Provide the candidate’s released outcome, improvement guidance, and evidence access.
Primary actor: `PERSONA-01` — Candidate (bench engineer)
Entry conditions: The Candidate has a released scorecard.
Exit conditions: The candidate has reviewed feedback or leaves the scorecard.
Main actions: Review scorecard, Review improvement plan, Replay own evidence-marked recording
Key elements: Released scorecard, Improvement plan, Evidence markers, Recording replay
Related features: `FEAT-12` — Candidate Scorecard and Evidence Access
Related journeys: `JRN-05` — Candidate reviews released scorecard and evidence
Source: system_proposed

### SCR-15 — Program Dashboard
Purpose: Give the Program owner operational visibility and tracker export access.
Primary actor: `PERSONA-03` — Program owner
Entry conditions: Program assessment activity exists.
Exit conditions: The owner opens a related item, exports tracker data, or leaves the dashboard.
Main actions: Review sessions, Review scores, Review integrity flags, Review reviewer workload, Export tracker data
Key elements: Assessment activity, Integrity exceptions, Reviewer workload, Tracker export
Related features: `FEAT-13` — Program Oversight
Related journeys: `JRN-02` — Program owner initiates a bench assessment wave, `JRN-07` — Program owner monitors assessment operations
Source: system_proposed

## 9. Features

### FEAT-01 — Company SSO Role Access [Priority: P0]
**Purpose:** Establish controlled internal participation in v1 workflows.
**Description:** Provide role-based business access for internal users.
**Business value:** Ensures the right people can perform assessment work and view the information needed for their responsibilities.
**Business behaviour:** An internal user enters through company SSO and is presented with the workflow capabilities appropriate to their role.
**Alternate flow:** A user with multiple approved business roles works in the role context selected for the task.
**Exception flow:** A person without an approved role cannot enter a business workflow and is directed to the organization’s access-provisioning process.
**Feature Access**
- Primary actor: `PERSONA-03` — Program owner
- Allowed roles: `PERSONA-01` — Candidate (bench engineer), `PERSONA-02` — Mentor / Reviewer, `PERSONA-03` — Program owner, `PERSONA-04` — Staffing/Sales coordinator, `PERSONA-05` — Question-bank Curator
- Visible to: `PERSONA-01` — Candidate (bench engineer), `PERSONA-02` — Mentor / Reviewer, `PERSONA-03` — Program owner, `PERSONA-04` — Staffing/Sales coordinator, `PERSONA-05` — Question-bank Curator
- Business preconditions: The person is an internal user provisioned through company SSO.
- Business restrictions: External candidates are outside v1 scope.
- Business result: The user can enter the business workflows allowed for their role.
**Used by:**
- `FEAT-03` — Question Bank Curation
**Related journeys:** `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock, `JRN-02` — Program owner initiates a bench assessment wave, `JRN-03` — Candidate completes a technical mock interview, `JRN-04` — Mentor reviews and releases a scorecard
**Related screens:** `SCR-01` — Business Workspace
Requirements:
- **REQ-0001**: The platform shall provide internal users access through company SSO with roles. | Source: stated_in_idea
- **REQ-0002**: The platform shall present each role only the business capabilities and information relevant to its workflow. | Source: stated_in_idea

### FEAT-02 — Candidate Profile Preparation [Priority: P0]
**Purpose:** Give each interview relevant candidate context.
**Description:** Maintain candidate context for targeted mock interviews and bench assessments.
**Business value:** Makes interviews more diagnostic and grounded in the candidate’s stated experience.
**Business behaviour:** The authorized organizer prepares or confirms candidate information before an interview plan is composed; the plan uses that context for assessment selection and probes.
**Alternate flow:** The organizer uses existing candidate information when it is already available.
**Exception flow:** If essential candidate context is unavailable, the organizer cannot create a candidate-tailored plan and resolves the missing information before continuing.
**Feature Access**
- Primary actor: `PERSONA-03` — Program owner
- Allowed roles: `PERSONA-03` — Program owner, `PERSONA-04` — Staffing/Sales coordinator
- Visible to: `PERSONA-03` — Program owner, `PERSONA-04` — Staffing/Sales coordinator, `PERSONA-01` — Candidate (bench engineer)
- Business preconditions: The candidate is within the internal Interview-Readiness Program.
- Business restrictions: Candidate Profile information cannot be used to create behavioral or culture-fit interviews.
- Business result: The Candidate Profile is available for interview planning.
**Used by:**
- `FEAT-04` — Client JD Intake and Skill Mapping
- `FEAT-05` — JD-Targeted Interview Planning
- `FEAT-06` — Bench Assessment Wave Planning
**Related journeys:** `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock, `JRN-02` — Program owner initiates a bench assessment wave
**Related entities:** `ENT-01` — Candidate Profile, `ENT-05` — Interview Plan
**Related screens:** `SCR-02` — Candidate Profile
Requirements:
- **REQ-0003**: The platform shall maintain each Candidate Profile with resume-based claims, role context, and Skill Depth Matrix self-ratings. | Source: stated_in_idea
- **REQ-0004**: The platform shall use Candidate Profile claims as targets for project-anchored interview probes. | Source: stated_in_idea

### FEAT-03 — Question Bank Curation [Priority: P0]
**Purpose:** Keep assessment material current, calibrated, and reusable.
**Description:** Maintain calibrated questions and their assessment guidance.
**Business value:** Allows interview content to evolve without engineering work while protecting assessment quality.
**Business behaviour:** The curator reviews, updates, and maintains assessment material; reviewed calibrated material becomes available to eligible interview plans.
**Alternate flow:** The curator reviews a queued UNCALIBRATED question and either calibrates it for future use or declines it.
**Exception flow:** If required assessment coverage remains unavailable, the plan retains the coverage gap for business follow-up.
**Feature Access**
- Primary actor: `PERSONA-05` — Question-bank Curator
- Allowed roles: `PERSONA-05` — Question-bank Curator
- Visible to: `PERSONA-05` — Question-bank Curator, `PERSONA-03` — Program owner
- Business preconditions: The curator has access through Company SSO Role Access.
- Business restrictions: Uncalibrated material must not be represented as calibrated.
- Business result: Approved assessment material and coverage information are available for planning.
**Dependencies — uses:**
- `FEAT-01` — Company SSO Role Access
**Used by:**
- `FEAT-04` — Client JD Intake and Skill Mapping
- `FEAT-05` — JD-Targeted Interview Planning
- `FEAT-06` — Bench Assessment Wave Planning
**Business rules:** `RULE-0002`
**Related journeys:** `JRN-06` — Question-bank Curator maintains assessment material, `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock
**Related entities:** `ENT-04` — Question Bank, `ENT-03` — Skill Mapping and Coverage Report
**Related screens:** `SCR-03` — Question Bank Workspace, `SCR-04` — Coverage Review Queue
Requirements:
- **REQ-0005**: The platform shall allow a Question-bank Curator to maintain calibrated questions, probe ladders, answer guidance, wrong-answer traps, and mapping tags. | Source: stated_in_idea
- **REQ-0006**: The platform shall queue UNCALIBRATED questions for Question-bank Curator review. | Source: stated_in_idea

### FEAT-04 — Client JD Intake and Skill Mapping [Priority: P0]
**Purpose:** Turn a client requirement into an assessment-ready brief.
**Description:** Capture a client’s technical requirements and assess their coverage in the question bank.
**Business value:** Enables timely, targeted pre-client preparation and makes question-bank gaps visible.
**Business behaviour:** The coordinator submits a client requirement and reviews the resulting Skill Mapping and Coverage Report before creating a targeted interview plan.
**Alternate flow:** Where coverage is incomplete, the coordinator continues with the visible gap and the appropriate UNCALIBRATED material.
**Exception flow:** If the Client JD Input is insufficient to identify an interview focus, the coordinator must obtain a clearer requirement before planning.
**Feature Access**
- Primary actor: `PERSONA-04` — Staffing/Sales coordinator
- Allowed roles: `PERSONA-04` — Staffing/Sales coordinator, `PERSONA-03` — Program owner
- Visible to: `PERSONA-04` — Staffing/Sales coordinator, `PERSONA-03` — Program owner, `PERSONA-05` — Question-bank Curator
- Business preconditions: A Client JD Input and one or more shortlisted candidates are available.
- Business restrictions: This capability is only for internal pre-client mocks; it does not manage external recruitment.
- Business result: A Skill Mapping and Coverage Report is available for plan composition.
**Dependencies — uses:**
- `FEAT-02` — Candidate Profile Preparation
- `FEAT-03` — Question Bank Curation
**Used by:**
- `FEAT-05` — JD-Targeted Interview Planning
**Business rules:** `RULE-0002`
**Related journeys:** `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock
**Related entities:** `ENT-02` — Client JD Input, `ENT-03` — Skill Mapping and Coverage Report, `ENT-04` — Question Bank, `ENT-01` — Candidate Profile
**Related screens:** `SCR-05` — Client JD Intake, `SCR-06` — Skill Mapping Review
Requirements:
- **REQ-0007**: The platform shall allow a Staffing/Sales coordinator to submit a Client JD Input in document, text, or client-email form. | Source: stated_in_idea
- **REQ-0008**: The platform shall identify required skills, nice-to-haves, seniority signals, domain context, and stated interview format from a Client JD Input. | Source: stated_in_idea
- **REQ-0009**: The platform shall map identified Client JD skills to Skill Depth Matrix items and rubric dimensions. | Source: stated_in_idea
- **REQ-0010**: The platform shall identify Client JD skills without calibrated Question Bank coverage. | Source: stated_in_idea
- **REQ-0011**: The platform shall mark generated questions for uncovered Client JD skills as UNCALIBRATED. | Source: stated_in_idea

### FEAT-05 — JD-Targeted Interview Planning [Priority: P0]
**Purpose:** Create a focused pre-client technical mock.
**Description:** Create a client-JD-weighted technical interview plan.
**Business value:** Concentrates interview time on the skills most relevant to the prospective client role.
**Business behaviour:** After reviewing mapping coverage, the coordinator creates the plan for selected candidates; the plan is then ready to be scheduled.
**Alternate flow:** The organizer revises candidate selection or plan focus before scheduling.
**Exception flow:** If no usable plan can be composed, scheduling is blocked until coverage or candidate context is resolved.
**Feature Access**
- Primary actor: `PERSONA-04` — Staffing/Sales coordinator
- Allowed roles: `PERSONA-04` — Staffing/Sales coordinator, `PERSONA-03` — Program owner
- Visible to: `PERSONA-04` — Staffing/Sales coordinator, `PERSONA-03` — Program owner, `PERSONA-02` — Mentor / Reviewer
- Business preconditions: Client JD Intake and Skill Mapping has produced a Skill Mapping and Coverage Report.; Candidate Profile Preparation has made the candidate context available.
- Business restrictions: The plan cannot be used for a behavioral or culture-fit interview.
- Business result: An Interview Plan is Prepared.
**Dependencies — uses:**
- `FEAT-04` — Client JD Intake and Skill Mapping
- `FEAT-02` — Candidate Profile Preparation
- `FEAT-03` — Question Bank Curation
**Used by:**
- `FEAT-07` — Interview Scheduling and Manual Invitation
- `FEAT-09` — Live Technical Interview
**Related journeys:** `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock
**Related entities:** `ENT-05` — Interview Plan, `ENT-02` — Client JD Input, `ENT-01` — Candidate Profile, `ENT-04` — Question Bank
**Related screens:** `SCR-07` — Interview Plan Review
Requirements:
- **REQ-0012**: The platform shall create a 60–75 minute Interview Plan weighted to the Client JD Input. | Source: stated_in_idea
- **REQ-0013**: The platform shall select Interview Plan questions from the Question Bank using Candidate Profile context and the Skill Mapping and Coverage Report. | Source: stated_in_idea
- **REQ-0014**: The platform shall include project-anchored probes in a JD-targeted Interview Plan. | Source: stated_in_idea

### FEAT-06 — Bench Assessment Wave Planning [Priority: P0]
**Purpose:** Operate calibrated bench assessments at program scale.
**Description:** Plan individual or cohort primary-skill assessments by stack and band.
**Business value:** Creates a repeatable baseline for readiness decisions and intensive weekly practice.
**Business behaviour:** The Program owner selects participants, stack, and band, creates an Assessment Wave, confirms generated plans, and schedules the resulting sessions.
**Alternate flow:** The Program owner runs an individual assessment rather than a cohort wave.
**Exception flow:** If required matrix coverage cannot be composed, the wave remains planned until the gap is resolved.
**Feature Access**
- Primary actor: `PERSONA-03` — Program owner
- Allowed roles: `PERSONA-03` — Program owner
- Visible to: `PERSONA-03` — Program owner, `PERSONA-02` — Mentor / Reviewer
- Business preconditions: Candidate Profiles and relevant Skill Depth Matrix context are available.
- Business restrictions: The feature does not replace the existing certification gate.
- Business result: An Assessment Wave and its Interview Plans are ready for scheduling.
**Dependencies — uses:**
- `FEAT-02` — Candidate Profile Preparation
- `FEAT-03` — Question Bank Curation
**Used by:**
- `FEAT-07` — Interview Scheduling and Manual Invitation
- `FEAT-09` — Live Technical Interview
**Related journeys:** `JRN-02` — Program owner initiates a bench assessment wave
**Related entities:** `ENT-09` — Assessment Wave, `ENT-05` — Interview Plan, `ENT-01` — Candidate Profile, `ENT-04` — Question Bank
**Related screens:** `SCR-08` — Assessment Wave Setup, `SCR-07` — Interview Plan Review
Requirements:
- **REQ-0015**: The platform shall allow a Program owner to create an individual or cohort Assessment Wave for a selected stack and band. | Source: stated_in_idea
- **REQ-0016**: The platform shall create a bench-assessment Interview Plan from Skill Depth Matrix self-ratings and band expectations. | Source: stated_in_idea
- **REQ-0017**: The platform shall require coverage of every Skill Depth Matrix item self-rated 3–4 and expected coverage across all six dimensions in a bench-assessment Interview Plan. | Source: stated_in_idea
- **REQ-0018**: The platform shall support a 40-minute weekly-mock mode with question rotation that prevents a Candidate from seeing the same question twice. | Source: stated_in_idea

### FEAT-07 — Interview Scheduling and Manual Invitation [Priority: P0]
**Purpose:** Move a prepared assessment into an agreed candidate appointment.
**Description:** Schedule a prepared plan and support manual delivery of the candidate’s session link.
**Business value:** Supports the confirmed v1 operating model while preserving coordinator control of candidate communication.
**Business behaviour:** The organizer chooses an appointment for a prepared plan, obtains the session link, and manually sends it to the candidate outside the platform.
**Alternate flow:** The Program owner schedules a session created through an Assessment Wave.
**Exception flow:** If the candidate cannot attend, the organizer reschedules or cancels before the session begins.
**Feature Access**
- Primary actor: `PERSONA-04` — Staffing/Sales coordinator
- Allowed roles: `PERSONA-04` — Staffing/Sales coordinator, `PERSONA-03` — Program owner
- Visible to: `PERSONA-04` — Staffing/Sales coordinator, `PERSONA-03` — Program owner, `PERSONA-01` — Candidate (bench engineer)
- Business preconditions: An Interview Plan is Prepared.; The Candidate is selected.
- Business restrictions: The platform does not send candidate invitations in v1.
- Business result: The Interview Session is Scheduled and the coordinator has its link.
**Dependencies — uses:**
- `FEAT-05` — JD-Targeted Interview Planning
- `FEAT-06` — Bench Assessment Wave Planning
**Used by:**
- `FEAT-08` — Candidate Pre-flight and Practice
**Related journeys:** `JRN-02` — Program owner initiates a bench assessment wave
**Related entities:** `ENT-05` — Interview Plan, `ENT-06` — Interview Session, `ENT-09` — Assessment Wave
**Related screens:** `SCR-09` — Interview Scheduling
Requirements:
- **REQ-0019**: The platform shall allow an authorized organizer to schedule an Interview Session from a Prepared Interview Plan. | Source: stated_in_idea
- **REQ-0020**: The platform shall provide the scheduled-session link to the Staffing/Sales coordinator for manual delivery to the Candidate. | Source: stated_in_idea

### FEAT-08 — Candidate Pre-flight and Practice [Priority: P0]
**Purpose:** Reduce anxiety and identify conditions that could impair a session.
**Description:** Prepare the candidate for a fair and reliable interview start.
**Business value:** Improves candidate experience and avoids preventable failed assessments.
**Business behaviour:** The candidate opens their scheduled session, completes readiness checks and the unscored practice, acknowledges the interview format, and proceeds to the live interview.
**Alternate flow:** A candidate with degraded bandwidth continues in audio-only mode.
**Exception flow:** If the candidate cannot complete the required pre-flight, the session does not start and is rescheduled or cancelled by the organizer.
**Feature Access**
- Primary actor: `PERSONA-01` — Candidate (bench engineer)
- Allowed roles: `PERSONA-01` — Candidate (bench engineer)
- Visible to: `PERSONA-01` — Candidate (bench engineer)
- Business preconditions: The Candidate has received a valid scheduled-session link.
- Business restrictions: The practice question must not influence any assessment result.
- Business result: The candidate is ready to begin an Interview Session or an issue is identified for resolution.
**Dependencies — uses:**
- `FEAT-07` — Interview Scheduling and Manual Invitation
**Used by:**
- `FEAT-09` — Live Technical Interview
**Related journeys:** `JRN-03` — Candidate completes a technical mock interview
**Related entities:** `ENT-06` — Interview Session
**Related screens:** `SCR-10` — Candidate Pre-flight
Requirements:
- **REQ-0021**: The platform shall guide a Candidate through microphone, camera, network, and browser pre-flight checks. | Source: stated_in_idea
- **REQ-0022**: The platform shall provide a two-minute practice question that is never scored. | Source: stated_in_idea
- **REQ-0023**: The platform shall explain that deeper probing is part of the interview format. | Source: stated_in_idea
- **REQ-0024**: The platform shall provide captions, question repeat on request, and an audio-only fallback for degraded bandwidth. | Source: stated_in_idea

### FEAT-09 — Live Technical Interview [Priority: P0]
**Purpose:** Run consistent technical assessment sessions without requiring a mentor to conduct every mock.
**Description:** Conduct a realistic AI-led technical mock with auditable interview evidence.
**Business value:** Increases scalable interview capacity and creates evidence for defensible review.
**Business behaviour:** After pre-flight, the candidate participates in a plan-led technical conversation with adaptive deeper probing; the session concludes with evidence available for assessment.
**Alternate flow:** A Mentor / Reviewer may observe the session live without taking over the interview.
**Exception flow:** If the session cannot continue, it becomes Abandoned and the organizer determines whether to reschedule.
**Feature Access**
- Primary actor: `PERSONA-01` — Candidate (bench engineer)
- Allowed roles: `PERSONA-01` — Candidate (bench engineer), `PERSONA-02` — Mentor / Reviewer
- Visible to: `PERSONA-01` — Candidate (bench engineer), `PERSONA-02` — Mentor / Reviewer
- Business preconditions: The Interview Session is Scheduled.; Candidate Pre-flight and Practice is complete.
- Business restrictions: The interview must not simulate behavioral, HR, or culture-fit interviewing.
- Business result: The Interview Session is Completed or Abandoned, with available assessment evidence where captured.
**Dependencies — uses:**
- `FEAT-08` — Candidate Pre-flight and Practice
- `FEAT-05` — JD-Targeted Interview Planning
- `FEAT-06` — Bench Assessment Wave Planning
**Used by:**
- `FEAT-10` — Auditable Scorecard Drafting
**Related journeys:** `JRN-03` — Candidate completes a technical mock interview
**Related entities:** `ENT-06` — Interview Session, `ENT-05` — Interview Plan, `ENT-01` — Candidate Profile
**Related screens:** `SCR-11` — Live Interview
Requirements:
- **REQ-0025**: The platform shall conduct a 45–75 minute live technical mock interview using an animated AI interviewer with candidate audio and video. | Source: stated_in_idea
- **REQ-0026**: The platform shall provide a shared code-editor pane during the Interview Session. | Source: stated_in_idea
- **REQ-0027**: The platform shall maintain a professional, firm, respectful interviewer tone and avoid sarcasm. | Source: stated_in_idea
- **REQ-0028**: The platform shall record and transcribe every Interview Session. | Source: stated_in_idea
- **REQ-0029**: The platform shall capture what was asked, what was answered, topic depth reached, and integrity-related signals for each Interview Session. | Source: stated_in_idea

### FEAT-10 — Auditable Scorecard Drafting [Priority: P0]
**Purpose:** Turn interview evidence into a reviewable assessment recommendation.
**Description:** Prepare an evidence-based assessment recommendation after an interview.
**Business value:** Reduces mentor review effort while preserving auditable reasoning.
**Business behaviour:** After a completed session, the Draft Scorecard is prepared and placed in the mentor-review workflow with its assessment evidence.
**Alternate flow:** The same drafting capability applies to either a client-JD mock or a bench assessment and produces the relevant outcome form.
**Exception flow:** If evidence is insufficient to prepare a reliable recommendation, the scorecard is returned for business follow-up rather than released.
**Feature Access**
- Primary actor: `PERSONA-02` — Mentor / Reviewer
- Allowed roles: `PERSONA-02` — Mentor / Reviewer
- Visible to: `PERSONA-02` — Mentor / Reviewer, `PERSONA-03` — Program owner, `PERSONA-04` — Staffing/Sales coordinator
- Business preconditions: The Interview Session is Completed.
- Business restrictions: A Draft Scorecard is not candidate-visible before mentor sign-off.
- Business result: A Draft Scorecard is Pending Review.
**Dependencies — uses:**
- `FEAT-09` — Live Technical Interview
**Used by:**
- `FEAT-11` — Mentor Scorecard Review and Release
**Related journeys:** `JRN-03` — Candidate completes a technical mock interview, `JRN-04` — Mentor reviews and releases a scorecard
**Related entities:** `ENT-07` — Draft Scorecard, `ENT-06` — Interview Session, `ENT-08` — Client-Readiness Report
**Related screens:** `SCR-12` — Scorecard Review
Requirements:
- **REQ-0030**: The platform shall prepare a Draft Scorecard from the completed Interview Session evidence. | Source: stated_in_idea
- **REQ-0031**: The platform shall show the question, answer evidence, applied rubric rationale, and resulting score for each Draft Scorecard. | Source: stated_in_idea
- **REQ-0032**: The platform shall produce per-dimension rubric scores and a Tier 1, Tier 2, or Tier 3 recommendation for a bench assessment. | Source: stated_in_idea
- **REQ-0033**: The platform shall produce go, go-with-coaching, or not-ready guidance, JD-specific gaps, and a targeted refresh plan for a client-JD mock. | Source: stated_in_idea

### FEAT-11 — Mentor Scorecard Review and Release [Priority: P0]
**Purpose:** Keep a qualified human accountable for candidate-facing assessment outcomes.
**Description:** Enable human review, correction, sign-off, and controlled release of assessment results.
**Business value:** Protects fairness, trust, and program calibration while shortening assessment turnaround.
**Business behaviour:** The mentor reviews flagged moments and the scorecard evidence, returns it when changes are needed or signs it off; signed-off results are released to the appropriate recipients.
**Alternate flow:** For a client-JD mock, the signed-off outcome also provides the coordinator’s Client-Readiness Report.
**Exception flow:** Unresolved integrity concerns or inadequate evidence prevent release and require follow-up or revision.
**Feature Access**
- Primary actor: `PERSONA-02` — Mentor / Reviewer
- Allowed roles: `PERSONA-02` — Mentor / Reviewer
- Visible to: `PERSONA-02` — Mentor / Reviewer, `PERSONA-01` — Candidate (bench engineer), `PERSONA-04` — Staffing/Sales coordinator, `PERSONA-03` — Program owner
- Business preconditions: Auditable Scorecard Drafting has produced a Pending Review Draft Scorecard.
- Business restrictions: Only a Mentor / Reviewer may sign off a scorecard.; A signed-off scorecard cannot bypass unresolved integrity concerns.
- Business result: The Draft Scorecard is Released or returned for revision.; A client-JD mock has a Client-Readiness Report after release.
**Dependencies — uses:**
- `FEAT-10` — Auditable Scorecard Drafting
**Used by:**
- `FEAT-12` — Candidate Scorecard and Evidence Access
- `FEAT-13` — Program Oversight
**Business rules:** `RULE-0001`, `RULE-0003`, `RULE-0004`
**Related journeys:** `JRN-04` — Mentor reviews and releases a scorecard
**Related entities:** `ENT-07` — Draft Scorecard, `ENT-08` — Client-Readiness Report, `ENT-06` — Interview Session
**Related screens:** `SCR-12` — Scorecard Review, `SCR-13` — Client-Readiness Report
Requirements:
- **REQ-0034**: The platform shall hold each Draft Scorecard for Mentor / Reviewer review before release. | Source: stated_in_idea
- **REQ-0035**: The platform shall allow a Mentor / Reviewer to sign off or return a Draft Scorecard for revision. | Source: stated_in_idea
- **REQ-0036**: The platform shall record the Mentor / Reviewer sign-off on each released scorecard. | Source: stated_in_idea
- **REQ-0037**: The platform shall prevent release of a go verdict while integrity flags remain unresolved. | Source: stated_in_idea
- **REQ-0038**: The platform shall release a signed-off scorecard to its Candidate. | Source: stated_in_idea
- **REQ-0039**: The platform shall provide the Staffing/Sales coordinator with a Client-Readiness Report after sign-off of a client-JD mock. | Source: stated_in_idea

### FEAT-12 — Candidate Scorecard and Evidence Access [Priority: P0]
**Purpose:** Provide candidates with actionable, transparent feedback.
**Description:** Give candidates transparent access to their released assessment outcome and their own evidence.
**Business value:** Builds trust in the assessment and helps candidates improve for future interviews.
**Business behaviour:** After release, the candidate opens their scorecard, reviews identified gaps and improvement guidance, and may replay their own evidence-marked session.
**Alternate flow:** The candidate returns later to review the released result and evidence again during the retention period.
**Exception flow:** If no released scorecard exists, the candidate is informed that results are still under review.
**Feature Access**
- Primary actor: `PERSONA-01` — Candidate (bench engineer)
- Allowed roles: `PERSONA-01` — Candidate (bench engineer)
- Visible to: `PERSONA-01` — Candidate (bench engineer)
- Business preconditions: Mentor Scorecard Review and Release has released the scorecard.
- Business restrictions: The Candidate may access only their own released result and evidence.
- Business result: The Candidate has access to feedback and evidence for improvement.
**Dependencies — uses:**
- `FEAT-11` — Mentor Scorecard Review and Release
**Business rules:** `RULE-0001`, `RULE-0005`
**Related journeys:** `JRN-05` — Candidate reviews released scorecard and evidence
**Related entities:** `ENT-01` — Candidate Profile, `ENT-07` — Draft Scorecard, `ENT-06` — Interview Session
**Related screens:** `SCR-14` — Candidate Scorecard
Requirements:
- **REQ-0040**: The platform shall allow a Candidate to view their released scorecard and improvement plan. | Source: stated_in_idea
- **REQ-0041**: The platform shall allow a Candidate to replay their own Interview Session recording with evidence markers after scorecard release. | Source: stated_in_idea

### FEAT-13 — Program Oversight [Priority: P2]
**Purpose:** Support operational control and use of assessment outcomes in the broader program.
**Description:** Provide operational oversight of assessment activity and program outputs.
**Business value:** Gives program leadership a consolidated view of scale, exceptions, and follow-up needs.
**Business behaviour:** The Program owner reviews program activity, identifies exceptions or workload issues, and exports results for the existing readiness process.
**Alternate flow:** The owner narrows oversight to a particular cohort or assessment wave.
**Exception flow:** If an export cannot be completed, the owner retains access to the in-product oversight information and resolves the issue before relying on the external tracker.
**Feature Access**
- Primary actor: `PERSONA-03` — Program owner
- Allowed roles: `PERSONA-03` — Program owner
- Visible to: `PERSONA-03` — Program owner
- Business preconditions: Relevant sessions or scorecards exist.
- Business restrictions: The feature does not provide multi-tenant administration or billing.
- Business result: The Program owner has current operational visibility or exported tracker data.
**Dependencies — uses:**
- `FEAT-11` — Mentor Scorecard Review and Release
**Related journeys:** `JRN-07` — Program owner monitors assessment operations
**Related entities:** `ENT-09` — Assessment Wave, `ENT-06` — Interview Session, `ENT-07` — Draft Scorecard
**Related screens:** `SCR-15` — Program Dashboard
Requirements:
- **REQ-0042**: The platform shall allow a Program owner to monitor Interview Sessions, scores, integrity flags, and Mentor / Reviewer workload. | Source: stated_in_idea
- **REQ-0043**: The platform shall allow a Program owner to export tracker data for the existing readiness program. | Source: stated_in_idea

## 10. Validations / Business Rules

### RULE-0001
A scorecard is a recommendation and must not be released until a Mentor / Reviewer has reviewed and signed it off.
Reason: Human accountability and calibration are required before candidate-facing results are used.
Trigger: When a Draft Scorecard is ready for review.
Exception: None in v1.
Edge case: A scorecard with unresolved integrity flags remains unreleased even after other review activity.
Related requirements: `REQ-0034`, `REQ-0035`, `REQ-0038`
Related features: `FEAT-11` — Mentor Scorecard Review and Release, `FEAT-12` — Candidate Scorecard and Evidence Access
Related entities: `ENT-07` — Draft Scorecard, `ENT-06` — Interview Session
Source: stated_in_idea

### RULE-0002
Questions created for a JD skill that lacks calibrated Question Bank coverage must be marked UNCALIBRATED and submitted for curator review.
Reason: The business must distinguish unvalidated assessment material from calibrated material.
Trigger: When Client JD Mapping identifies a required skill without Question Bank coverage.
Exception: None in v1.
Edge case: The missing skill remains visible in the coverage report even if no question is generated.
Related requirements: `REQ-0010`, `REQ-0011`, `REQ-0006`
Related features: `FEAT-04` — Client JD Intake and Skill Mapping, `FEAT-03` — Question Bank Curation
Related entities: `ENT-03` — Skill Mapping and Coverage Report, `ENT-04` — Question Bank
Source: stated_in_idea

### RULE-0003
The platform must not present an AI-generated verdict as a substitute for human evaluation.
Reason: The platform has not replaced the program's human calibration bar.
Trigger: When interview outcomes are reviewed, released, or used in the program.
Exception: None in v1.
Edge case: A signed-off result remains a mentor-approved recommendation rather than an autonomous AI decision.
Related requirements: `REQ-0034`, `REQ-0036`
Related features: `FEAT-11` — Mentor Scorecard Review and Release
Related entities: `ENT-07` — Draft Scorecard
Source: stated_in_idea

### RULE-0004
A certification-gate mock supported by the platform still requires distinct humans to review and sign distinct interview sessions.
Reason: The platform does not replace the existing certification gate.
Trigger: When platform sessions are used in the certification-gate process.
Exception: None in v1.
Edge case: Whether a mentor-signed AI session counts as one required interviewer remains a program-policy decision.
Related requirements: `REQ-0036`
Related features: `FEAT-11` — Mentor Scorecard Review and Release
Related entities: `ENT-06` — Interview Session, `ENT-07` — Draft Scorecard
Source: stated_in_idea

### RULE-0005
A Candidate may access only their own released scorecard and recording evidence.
Reason: Candidates have a right to view their own assessment information while score visibility remains role-bound.
Trigger: When a Candidate opens scorecard or recording evidence.
Exception: None in v1.
Edge case: Unreleased scorecards are not available to the Candidate.
Related requirements: `REQ-0038`, `REQ-0041`
Related features: `FEAT-12` — Candidate Scorecard and Evidence Access
Related entities: `ENT-01` — Candidate Profile, `ENT-07` — Draft Scorecard, `ENT-06` — Interview Session
Source: stated_in_idea

## 11. Terminology / Glossary

- **Client-JD mock**: A pre-client technical mock interview tailored to a specific client job description. (previously called: UC1, pre-client mock)
- **Bench assessment**: A primary-skill technical assessment for a bench engineer calibrated to the existing Skill Depth Matrix and band expectations. (previously called: UC2, primary-skill assessment)
- **Skill Depth Matrix**: The existing program framework of technical items and band expectations used to calibrate bench assessments.
- **Interview Plan**: The business composition that determines interview purpose, weighting, selected material, and candidate context.
- **Draft Scorecard**: An AI-prepared assessment recommendation awaiting or undergoing mentor review. (previously called: final scorecard)
- **UNCALIBRATED**: The required marker for generated questions addressing a Client JD skill without calibrated Question Bank coverage.
- **Client-Readiness Report**: The client-JD-specific readiness outcome containing go, go-with-coaching, or not-ready guidance, gaps, and a refresh plan.
- **Integrity flag**: An assessment signal requiring appropriate human consideration before a result is released.

## 12. Out of Scope

- Hiring or applicant-tracking functionality. (source: stated_in_idea)
- External candidates. (source: stated_in_idea)
- Multi-tenant administration. (source: stated_in_idea)
- Billing. (source: stated_in_idea)
- White-labeling. (source: stated_in_idea)
- Behavioral, HR, or culture-fit interview simulation. (source: stated_in_idea)
- Replacing the existing certification gate. (source: stated_in_idea)
