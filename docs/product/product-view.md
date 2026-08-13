# interview_app — Product View
*Source: INTERVIEW-APP-BRD-01*

## Personas

### Candidate (bench engineer)
Goals: Complete a fair, realistic technical mock interview., Understand strengths, gaps, and an improvement plan from a released scorecard., Review their own recorded evidence after results are released.
Pain points: Mock quality and standards can vary across human interviewers., It is difficult to know precisely what to improve before a client interview., Technical or bandwidth problems can increase interview anxiety.

### Mentor / Reviewer
Goals: Review assessment evidence efficiently., Apply human judgment and sign off trustworthy scorecards., Identify results requiring revision or integrity follow-up.
Pain points: Conducting full mocks consumes substantial senior delivery time., Inconsistent evidence makes scores hard to defend., AI recommendations require calibration against the human bar.

### Program owner
Goals: Run individual and cohort assessment waves., Monitor sessions, outcomes, integrity flags, and reviewer workload., Use assessment results in the existing readiness program.
Pain points: Assessment operations do not scale through manual mentoring alone., Program visibility is fragmented., Calibration and integrity exceptions need active oversight.

### Staffing/Sales coordinator
Goals: Create a targeted pre-client mock from a client JD., Select shortlisted candidates and arrange their sessions., Receive readiness reports in time for client preparation.
Pain points: Client interview requirements can arrive with little notice., Manual mentor scheduling cannot reliably support parallel mocks., Session links must be sent manually in v1.

### Question-bank Curator
Goals: Maintain calibrated assessment material and answer guidance., Keep JD-mapping coverage current., Review material created for uncovered skills.
Pain points: Question-bank gaps can undermine targeted interview plans., Uncalibrated material must be distinguishable from approved content., Updates must reach future interviews without engineering work.

## Core Data Entities

- **Candidate Profile** — The program record that represents a candidate's resume-based claims, role context, and Skill Depth Matrix self-ratings for interview preparation.
- **Client JD Input** — A client job description, technical-requirements document, text, or client email used to define a pre-client mock.
- **Skill Mapping and Coverage Report** — The business assessment of a Client JD Input against required skills, seniority, domain context, and available calibrated assessment coverage.
- **Question Bank** — The maintained collection of calibrated technical questions, probe ladders, answer guidance, wrong-answer traps, and mapping tags used to compose interviews.
- **Interview Plan** — The approved composition of a technical interview, including its purpose-specific weighting, selected assessment material, and candidate context.
  Stages: Prepared → Scheduled → Completed → Cancelled
- **Interview Session** — A scheduled or completed AI-conducted technical mock containing the candidate's interview participation, assessment evidence, and integrity-related signals.
  Stages: Scheduled → In Progress → Completed → Abandoned → Cancelled
- **Draft Scorecard** — The evidence-based assessment recommendation prepared after an Interview Session and subject to mentor review before release.
  Stages: Draft → Pending Review → Returned for Revision → Signed Off → Released
- **Client-Readiness Report** — The client-JD-specific outcome summarizing readiness, gaps, and a targeted refresh plan for selected candidates.
- **Assessment Wave** — An individual or cohort arrangement for a primary-skill bench assessment at a selected stack and band.
  Stages: Planned → Scheduled → In Progress → Completed → Cancelled

## User Journeys

### Staffing/Sales coordinator: Staffing/Sales coordinator prepares a client-JD mock
Starts from: The coordinator has access through Company SSO Role Access.; A client technical-interview need and shortlisted candidate are available.
1. Submit the Client JD Input and select the shortlisted candidate or candidates.
2. Review the Skill Mapping and Coverage Report.
3. Decide whether coverage gaps or UNCALIBRATED material permit planning to continue.
4. Create and confirm a JD-targeted Interview Plan.
5. Schedule the Interview Session.
6. Obtain the scheduled-session link.
7. Manually send the session link to each selected Candidate.
◆ Is the Client JD Input sufficiently clear to identify technical requirements? — Yes → Create the Skill Mapping and Coverage Report. | No → Obtain clearer client requirements before planning.
◆ Does calibrated Question Bank coverage exist for the required skills? — Yes → Compose the plan from calibrated material. | No → Show coverage gaps, mark generated questions UNCALIBRATED, and queue them for curator review.
◆ Is the Interview Plan usable for the selected Candidate? — Yes → Schedule the session. | No → Revise candidate context, coverage, or plan focus.
→ A Scheduled Interview Session exists and the coordinator has manually sent its link to the Candidate.
  ↩ If A coverage gap exists but the coordinator chooses to proceed.: The plan retains the visible gap and uses any generated material marked UNCALIBRATED.
  ↩ If More than one candidate is selected.: The coordinator creates and schedules an appropriate session for each selected candidate.
  ⚠ If The client requirement remains insufficient.: No plan is scheduled until the coordinator obtains clarification.
  ⚠ If The candidate becomes unavailable before the session.: The coordinator reschedules or cancels the Interview Session.

### Program owner: Program owner initiates a bench assessment wave
Starts from: The Program owner has access through Company SSO Role Access.; Candidate Profiles and the relevant Skill Depth Matrix context are available.
1. Select an individual candidate or cohort.
2. Select the target stack and band.
3. Choose standard assessment or weekly-mock mode.
4. Create the Assessment Wave.
5. Review the resulting bench-assessment Interview Plans.
6. Schedule the resulting Interview Sessions.
7. Monitor progress and follow up on unresolved sessions or exceptions.
◆ Is this an individual assessment or cohort wave? — Yes → If cohort, create sessions for the selected participant group. | No → Create a single-candidate assessment.
◆ Is weekly-mock mode required? — Yes → Use the 40-minute rotated-question mode. | No → Use the standard bench-assessment plan.
◆ Can the plan cover the required matrix items and dimensions? — Yes → Confirm and schedule the plan. | No → Keep the wave planned until the coverage issue is resolved.
→ An Assessment Wave with scheduled bench-assessment sessions is underway.
  ↩ If A candidate needs a shorter intensive weekly mock.: The owner uses weekly-mock mode with rotated questions.
  ⚠ If A required coverage gap cannot be resolved.: The affected session is not scheduled.

### Candidate (bench engineer): Candidate completes a technical mock interview
Starts from: The Candidate has received a manually sent valid session link.; The Interview Session is Scheduled.
1. Open the session link.
2. Complete microphone, camera, network, and browser checks.
3. Complete the unscored practice question.
4. Review the interview-format explanation.
5. Start the live technical interview.
6. Participate in questions, deeper probes, and any shared-editor discussion.
7. Complete the interview or report an issue that prevents continuation.
◆ Does the Candidate pass pre-flight readiness? — Yes → Start the live interview. | No → Use the available fallback or arrange rescheduling.
◆ Is bandwidth sufficiently stable for the standard interview experience? — Yes → Continue with the standard session experience. | No → Continue in audio-only fallback where possible.
◆ Can the Candidate continue the session? — Yes → Complete the planned interview. | No → Mark the session Abandoned and refer it for organizer follow-up.
→ The Interview Session is Completed with assessment evidence, or is Abandoned for business follow-up.
  ↩ If The Candidate requests accessibility support.: The Candidate uses captions or requests a question repeat.
  ↩ If Bandwidth is degraded but participation remains possible.: The Candidate continues in audio-only fallback.
  ⚠ If Pre-flight cannot be completed.: The session does not start and is rescheduled or cancelled.
  ⚠ If The session cannot continue.: The session becomes Abandoned and no result is released until appropriate follow-up.

### Mentor / Reviewer: Mentor reviews and releases a scorecard
Starts from: An Interview Session is Completed.; A Draft Scorecard is Pending Review.
1. Open the Draft Scorecard and its assessment evidence.
2. Review questions, answers, rubric rationale, scores, and flagged moments.
3. Review integrity flags.
4. Decide whether the draft requires revision.
5. Sign off an acceptable scorecard.
6. Release the signed-off scorecard to the Candidate.
7. For a client-JD mock, make the Client-Readiness Report available to the Staffing/Sales coordinator.
◆ Is the evidence sufficient and the recommendation appropriate? — Yes → Proceed to integrity review and sign-off. | No → Return the Draft Scorecard for revision.
◆ Are integrity flags unresolved for a go verdict? — Yes → Do not release the go verdict; require follow-up. | No → Sign off and release the scorecard.
◆ Is this a client-JD mock? — Yes → Provide the Client-Readiness Report to the coordinator after sign-off. | No → Complete the bench-assessment release workflow.
→ A signed-off scorecard is released to the Candidate, with the applicable program or client-readiness outcome available.
  ↩ If The scorecard needs correction.: The mentor returns it for revision and reviews the revised draft.
  ⚠ If Integrity concerns remain unresolved.: The result is held from release pending appropriate business follow-up.

### Candidate (bench engineer): Candidate reviews released scorecard and evidence
Starts from: A signed-off scorecard has been released to the Candidate.
1. Open the released scorecard.
2. Review assessment outcomes and improvement guidance.
3. Open evidence-marked recording replay if desired.
4. Use the feedback to prepare for subsequent program activity or a client interview.
◆ Does the Candidate want to review interview evidence? — Yes → Replay their own evidence-marked recording. | No → Use the scorecard and improvement plan without replay.
→ The Candidate has transparent access to their own released feedback and evidence.
  ⚠ If The scorecard has not yet been released.: The Candidate is informed that mentor review is still in progress.

### Question-bank Curator: Question-bank Curator maintains assessment material
Starts from: The curator has access through Company SSO Role Access.
1. Open the Question Bank Workspace or Coverage Review Queue.
2. Review existing assessment material or a queued UNCALIBRATED item.
3. Update or add questions, probe ladders, answer guidance, and mapping tags as appropriate.
4. Record the curation decision.
5. Make calibrated material available for future eligible plans.
◆ Is the queued material suitable for calibration? — Yes → Calibrate and maintain it in the Question Bank. | No → Decline it while retaining the related coverage gap for follow-up.
→ Question Bank coverage and calibration status are updated for future planning.
  ⚠ If The curator cannot establish suitable coverage for a needed skill.: The gap remains visible to planning stakeholders.

### Program owner: Program owner monitors assessment operations
Starts from: Program assessment activity exists.; The Program owner has access through Company SSO Role Access.
1. Open the Program Dashboard.
2. Review Interview Sessions, scores, integrity flags, and reviewer workload.
3. Identify exceptions requiring operational follow-up.
4. Export tracker data for the existing readiness program when needed.
◆ Are unresolved integrity or operational exceptions present? — Yes → Follow up through the responsible business workflow before relying on affected outcomes. | No → Continue routine program monitoring.
◆ Is tracker data needed outside the platform? — Yes → Export the available tracker data. | No → Continue monitoring in the dashboard.
→ The Program owner has operational oversight and, where needed, tracker data for the existing readiness program.
  ⚠ If Tracker export cannot be completed.: The Program owner uses the available dashboard information and resolves the export issue before relying on an external tracker.

## Screen Flow

- Business Workspace → Client JD Intake → Skill Mapping Review → Interview Plan Review → Interview Scheduling
  ◆ at Client JD Intake: Client requirements are insufficiently clear. → Return to the coordinator to obtain clarification; do not create a plan.
  ◆ at Skill Mapping Review: Calibrated Question Bank coverage is incomplete. → Show the gap, mark generated material UNCALIBRATED, and queue curator review.
  ◆ at Interview Plan Review: The plan is not usable for the selected Candidate. → Return to candidate context, coverage, or plan focus.
  ◆ at Interview Scheduling: The session is scheduled. → Provide the link for the coordinator to send manually.
  ✕ Cancel: Cancelling before the interview starts marks the Interview Plan or Interview Session Cancelled; no interview evidence or scorecard is created.
- Business Workspace → Assessment Wave Setup → Interview Plan Review → Interview Scheduling → Program Dashboard
  ◆ at Assessment Wave Setup: Cohort mode is selected. → Create plans and sessions for the selected participant group.
  ◆ at Assessment Wave Setup: Weekly-mock mode is selected. → Use the 40-minute rotated-question plan.
  ◆ at Interview Plan Review: Required matrix coverage is unavailable. → Keep the affected plan or wave planned pending resolution.
  ◆ at Program Dashboard: A scheduled session has an exception. → Follow up through the responsible assessment workflow.
  ✕ Cancel: Cancelling a planned or unstarted wave marks it Cancelled; completed or active sessions are handled individually.
- Candidate Pre-flight → Live Interview
  ◆ at Candidate Pre-flight: Readiness checks pass. → Enter the Live Interview.
  ◆ at Candidate Pre-flight: Bandwidth is degraded but participation remains possible. → Continue using audio-only fallback.
  ◆ at Candidate Pre-flight: Pre-flight cannot be completed. → Do not start the session; arrange rescheduling or cancellation.
  ◆ at Live Interview: The Candidate completes the planned interview. → Mark the Interview Session Completed and prepare assessment evidence.
  ◆ at Live Interview: The Candidate cannot continue. → Mark the Interview Session Abandoned for organizer follow-up.
  ✕ Cancel: Leaving after the interview has started results in an Abandoned Interview Session unless the session can be resumed.
- Business Workspace → Scorecard Review → Client-Readiness Report
  ◆ at Scorecard Review: Evidence or recommendation requires correction. → Return the Draft Scorecard for revision.
  ◆ at Scorecard Review: A go verdict has unresolved integrity flags. → Hold release pending business follow-up.
  ◆ at Scorecard Review: The scorecard is signed off for a client-JD mock. → Release the candidate scorecard and provide the Client-Readiness Report to the coordinator.
  ◆ at Scorecard Review: The scorecard is signed off for a bench assessment. → Release the candidate scorecard and complete the program outcome workflow.
  ✕ Cancel: Leaving review without a sign-off leaves the Draft Scorecard Pending Review; no result is released.
- Business Workspace → Candidate Scorecard
  ◆ at Candidate Scorecard: The Candidate chooses evidence review. → Replay the Candidate’s own evidence-marked recording.
  ◆ at Candidate Scorecard: No released scorecard exists. → Inform the Candidate that results remain under review.
  ✕ Cancel: Leaving the scorecard does not change its released status; the Candidate may return during the retention period.
- Business Workspace → Question Bank Workspace → Coverage Review Queue
  ◆ at Coverage Review Queue: Queued material is suitable for calibration. → Maintain it as calibrated Question Bank material.
  ◆ at Coverage Review Queue: Queued material is unsuitable for calibration. → Decline it and retain the coverage gap for follow-up.
  ✕ Cancel: Leaving without recording a decision leaves the material in its current curation state.
- Business Workspace → Program Dashboard
  ◆ at Program Dashboard: Unresolved integrity or operational exceptions are present. → Follow up through the responsible workflow.
  ◆ at Program Dashboard: Tracker data is required. → Export available tracker data.
  ◆ at Program Dashboard: Tracker export cannot be completed. → Use dashboard information and resolve the export issue before relying on external tracker data.
  ✕ Cancel: Leaving the dashboard does not change assessment records or outstanding exceptions.

## Screens

### Business Workspace
Provide each internal role an entry point to its permitted business workflows.
Who: Program owner
Arrives when: The user has entered through company SSO with roles.
Can do: Open permitted assessment, review, curation, or oversight work.
Leaves when: The user opens an allowed workflow or leaves the workspace.
Contains: Role-relevant workflow access, Outstanding work indicators

### Candidate Profile
Prepare and review candidate context for interview planning.
Who: Program owner
Arrives when: The candidate is in the internal program.
Can do: Review resume-based claims, Review role context, Review Skill Depth Matrix self-ratings
Leaves when: Candidate context is confirmed for planning or the user leaves without changes.
Contains: Candidate Profile, Resume-based claims, Skill Depth Matrix self-ratings

### Question Bank Workspace
Maintain calibrated assessment material.
Who: Question-bank Curator
Arrives when: The curator has access to curation work.
Can do: Maintain questions, Maintain probe ladders, Maintain answer guidance, Maintain mapping tags
Leaves when: Assessment material is saved or the curator leaves the workspace.
Contains: Question Bank, Calibration status, Mapping tags

### Coverage Review Queue
Review uncovered-skill material requiring curator action.
Who: Question-bank Curator
Arrives when: UNCALIBRATED questions or coverage gaps exist.
Can do: Review UNCALIBRATED questions, Calibrate material, Decline material, Review coverage gaps
Leaves when: The curator records a review decision or leaves the item pending.
Contains: UNCALIBRATED marker, Related Client JD skill, Curator decision

### Client JD Intake
Capture the client requirement and select candidates for a pre-client mock.
Who: Staffing/Sales coordinator
Arrives when: A client technical-interview need exists.
Can do: Submit client document, text, or email, Select shortlisted candidates
Leaves when: A Client JD Input is submitted for mapping or the coordinator cancels intake.
Contains: Client JD Input, Candidate selection

### Skill Mapping Review
Review the client-JD skill assessment and question-bank coverage.
Who: Staffing/Sales coordinator
Arrives when: A Client JD Input has been submitted.
Can do: Review required skills, Review coverage gaps, Proceed with planning
Leaves when: The organizer proceeds to plan composition or returns to clarify the Client JD Input.
Contains: Skill Mapping and Coverage Report, Coverage gaps, UNCALIBRATED material

### Interview Plan Review
Confirm the composition of a targeted or bench assessment interview.
Who: Staffing/Sales coordinator
Arrives when: Candidate context and applicable planning inputs are available.
Can do: Review interview focus, Confirm weighting, Review selected assessment material, Prepare plan
Leaves when: The Interview Plan is prepared, revised, or abandoned.
Contains: Interview Plan, Candidate context, Assessment coverage

### Assessment Wave Setup
Create and organize an individual or cohort bench assessment.
Who: Program owner
Arrives when: Candidates and a selected stack and band are available.
Can do: Select participants, Select stack and band, Choose individual or cohort mode, Choose weekly-mock mode
Leaves when: The Assessment Wave is planned or the owner cancels setup.
Contains: Assessment Wave, Participant list, Stack, Band, Weekly-mock mode

### Interview Scheduling
Schedule an interview and obtain the manual invitation link.
Who: Staffing/Sales coordinator
Arrives when: An Interview Plan is Prepared.
Can do: Choose appointment, Schedule session, Obtain session link, Cancel or reschedule
Leaves when: The Interview Session is scheduled, rescheduled, or cancelled.
Contains: Interview Session appointment, Scheduled-session link, Session status

### Candidate Pre-flight
Confirm readiness and orient the candidate before a live interview.
Who: Candidate (bench engineer)
Arrives when: The Candidate opens a valid scheduled-session link.
Can do: Complete readiness checks, Complete practice question, Request question repeat, Enable captions
Leaves when: The candidate starts the interview, enters audio-only fallback, or reports an unresolved issue.
Contains: Readiness checks, Unscored practice question, Interview-format explanation, Audio-only fallback

### Live Interview
Conduct the candidate’s plan-led technical mock.
Who: Candidate (bench engineer)
Arrives when: The Interview Session is Scheduled and pre-flight is complete.
Can do: Participate in technical interview, Use shared code-editor pane, Request question repeat
Leaves when: The session is completed, abandoned, or cancelled.
Contains: AI interviewer, Technical questions and probes, Shared code-editor pane, Interview progress

### Scorecard Review
Enable mentor evidence review and sign-off decision-making.
Who: Mentor / Reviewer
Arrives when: A Draft Scorecard is Pending Review.
Can do: Review assessment evidence, Review integrity flags, Sign off, Return for revision
Leaves when: The scorecard is signed off or returned for revision.
Contains: Draft Scorecard, Question-and-answer evidence, Rubric rationale, Integrity flags, Mentor sign-off

### Client-Readiness Report
Provide the coordinator with the approved JD-specific readiness outcome.
Who: Staffing/Sales coordinator
Arrives when: A client-JD mock scorecard has been signed off.
Can do: Review readiness guidance, Review JD-specific gaps, Review targeted refresh plan
Leaves when: The coordinator uses the report for client preparation or leaves it for later review.
Contains: Go / go-with-coaching / not-ready guidance, JD-specific gaps, Refresh plan

### Candidate Scorecard
Provide the candidate’s released outcome, improvement guidance, and evidence access.
Who: Candidate (bench engineer)
Arrives when: The Candidate has a released scorecard.
Can do: Review scorecard, Review improvement plan, Replay own evidence-marked recording
Leaves when: The candidate has reviewed feedback or leaves the scorecard.
Contains: Released scorecard, Improvement plan, Evidence markers, Recording replay

### Program Dashboard
Give the Program owner operational visibility and tracker export access.
Who: Program owner
Arrives when: Program assessment activity exists.
Can do: Review sessions, Review scores, Review integrity flags, Review reviewer workload, Export tracker data
Leaves when: The owner opens a related item, exports tracker data, or leaves the dashboard.
Contains: Assessment activity, Integrity exceptions, Reviewer workload, Tracker export

## Features (by area, not by requirement ID)

- **Company SSO Role Access** [P0] — Provide role-based business access for internal users.
  Why: Establish controlled internal participation in v1 workflows.
- **Candidate Profile Preparation** [P0] — Maintain candidate context for targeted mock interviews and bench assessments.
  Why: Give each interview relevant candidate context.
- **Question Bank Curation** [P0] — Maintain calibrated questions and their assessment guidance.
  Why: Keep assessment material current, calibrated, and reusable.
- **Client JD Intake and Skill Mapping** [P0] — Capture a client’s technical requirements and assess their coverage in the question bank.
  Why: Turn a client requirement into an assessment-ready brief.
- **JD-Targeted Interview Planning** [P0] — Create a client-JD-weighted technical interview plan.
  Why: Create a focused pre-client technical mock.
- **Bench Assessment Wave Planning** [P0] — Plan individual or cohort primary-skill assessments by stack and band.
  Why: Operate calibrated bench assessments at program scale.
- **Interview Scheduling and Manual Invitation** [P0] — Schedule a prepared plan and support manual delivery of the candidate’s session link.
  Why: Move a prepared assessment into an agreed candidate appointment.
- **Candidate Pre-flight and Practice** [P0] — Prepare the candidate for a fair and reliable interview start.
  Why: Reduce anxiety and identify conditions that could impair a session.
- **Live Technical Interview** [P0] — Conduct a realistic AI-led technical mock with auditable interview evidence.
  Why: Run consistent technical assessment sessions without requiring a mentor to conduct every mock.
- **Auditable Scorecard Drafting** [P0] — Prepare an evidence-based assessment recommendation after an interview.
  Why: Turn interview evidence into a reviewable assessment recommendation.
- **Mentor Scorecard Review and Release** [P0] — Enable human review, correction, sign-off, and controlled release of assessment results.
  Why: Keep a qualified human accountable for candidate-facing assessment outcomes.
- **Candidate Scorecard and Evidence Access** [P0] — Give candidates transparent access to their released assessment outcome and their own evidence.
  Why: Provide candidates with actionable, transparent feedback.
- **Program Oversight** [P2] — Provide operational oversight of assessment activity and program outputs.
  Why: Support operational control and use of assessment outcomes in the broader program.

