# interview_app — Functional Specification
*Source: INTERVIEW-APP-BRD-01*

## Features

### FEAT-01 — Company SSO Role Access [P0]
**Purpose:** Establish controlled internal participation in v1 workflows.
**Description:** Provide role-based business access for internal users.
**Business value:** Ensures the right people can perform assessment work and view the information needed for their responsibilities.
**Normal business flow:** An internal user enters through company SSO and is presented with the workflow capabilities appropriate to their role.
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
**Requirement traceability:**
- **REQ-0001**: The platform shall provide internal users access through company SSO with roles.
- **REQ-0002**: The platform shall present each role only the business capabilities and information relevant to its workflow.

### FEAT-02 — Candidate Profile Preparation [P0]
**Purpose:** Give each interview relevant candidate context.
**Description:** Maintain candidate context for targeted mock interviews and bench assessments.
**Business value:** Makes interviews more diagnostic and grounded in the candidate’s stated experience.
**Normal business flow:** The authorized organizer prepares or confirms candidate information before an interview plan is composed; the plan uses that context for assessment selection and probes.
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
**Requirement traceability:**
- **REQ-0003**: The platform shall maintain each Candidate Profile with resume-based claims, role context, and Skill Depth Matrix self-ratings.
- **REQ-0004**: The platform shall use Candidate Profile claims as targets for project-anchored interview probes.

### FEAT-03 — Question Bank Curation [P0]
**Purpose:** Keep assessment material current, calibrated, and reusable.
**Description:** Maintain calibrated questions and their assessment guidance.
**Business value:** Allows interview content to evolve without engineering work while protecting assessment quality.
**Normal business flow:** The curator reviews, updates, and maintains assessment material; reviewed calibrated material becomes available to eligible interview plans.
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
**Business rules:**
- `RULE-0002` — Questions created for a JD skill that lacks calibrated Question Bank coverage must be marked UNCALIBRATED and submitted for curator review.
**Requirement traceability:**
- **REQ-0005**: The platform shall allow a Question-bank Curator to maintain calibrated questions, probe ladders, answer guidance, wrong-answer traps, and mapping tags.
- **REQ-0006**: The platform shall queue UNCALIBRATED questions for Question-bank Curator review.

### FEAT-04 — Client JD Intake and Skill Mapping [P0]
**Purpose:** Turn a client requirement into an assessment-ready brief.
**Description:** Capture a client’s technical requirements and assess their coverage in the question bank.
**Business value:** Enables timely, targeted pre-client preparation and makes question-bank gaps visible.
**Normal business flow:** The coordinator submits a client requirement and reviews the resulting Skill Mapping and Coverage Report before creating a targeted interview plan.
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
**Business rules:**
- `RULE-0002` — Questions created for a JD skill that lacks calibrated Question Bank coverage must be marked UNCALIBRATED and submitted for curator review.
**Requirement traceability:**
- **REQ-0007**: The platform shall allow a Staffing/Sales coordinator to submit a Client JD Input in document, text, or client-email form.
- **REQ-0008**: The platform shall identify required skills, nice-to-haves, seniority signals, domain context, and stated interview format from a Client JD Input.
- **REQ-0009**: The platform shall map identified Client JD skills to Skill Depth Matrix items and rubric dimensions.
- **REQ-0010**: The platform shall identify Client JD skills without calibrated Question Bank coverage.
- **REQ-0011**: The platform shall mark generated questions for uncovered Client JD skills as UNCALIBRATED.

### FEAT-05 — JD-Targeted Interview Planning [P0]
**Purpose:** Create a focused pre-client technical mock.
**Description:** Create a client-JD-weighted technical interview plan.
**Business value:** Concentrates interview time on the skills most relevant to the prospective client role.
**Normal business flow:** After reviewing mapping coverage, the coordinator creates the plan for selected candidates; the plan is then ready to be scheduled.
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
**Requirement traceability:**
- **REQ-0012**: The platform shall create a 60–75 minute Interview Plan weighted to the Client JD Input.
- **REQ-0013**: The platform shall select Interview Plan questions from the Question Bank using Candidate Profile context and the Skill Mapping and Coverage Report.
- **REQ-0014**: The platform shall include project-anchored probes in a JD-targeted Interview Plan.

### FEAT-06 — Bench Assessment Wave Planning [P0]
**Purpose:** Operate calibrated bench assessments at program scale.
**Description:** Plan individual or cohort primary-skill assessments by stack and band.
**Business value:** Creates a repeatable baseline for readiness decisions and intensive weekly practice.
**Normal business flow:** The Program owner selects participants, stack, and band, creates an Assessment Wave, confirms generated plans, and schedules the resulting sessions.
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
**Requirement traceability:**
- **REQ-0015**: The platform shall allow a Program owner to create an individual or cohort Assessment Wave for a selected stack and band.
- **REQ-0016**: The platform shall create a bench-assessment Interview Plan from Skill Depth Matrix self-ratings and band expectations.
- **REQ-0017**: The platform shall require coverage of every Skill Depth Matrix item self-rated 3–4 and expected coverage across all six dimensions in a bench-assessment Interview Plan.
- **REQ-0018**: The platform shall support a 40-minute weekly-mock mode with question rotation that prevents a Candidate from seeing the same question twice.

### FEAT-07 — Interview Scheduling and Manual Invitation [P0]
**Purpose:** Move a prepared assessment into an agreed candidate appointment.
**Description:** Schedule a prepared plan and support manual delivery of the candidate’s session link.
**Business value:** Supports the confirmed v1 operating model while preserving coordinator control of candidate communication.
**Normal business flow:** The organizer chooses an appointment for a prepared plan, obtains the session link, and manually sends it to the candidate outside the platform.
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
**Requirement traceability:**
- **REQ-0019**: The platform shall allow an authorized organizer to schedule an Interview Session from a Prepared Interview Plan.
- **REQ-0020**: The platform shall provide the scheduled-session link to the Staffing/Sales coordinator for manual delivery to the Candidate.

### FEAT-08 — Candidate Pre-flight and Practice [P0]
**Purpose:** Reduce anxiety and identify conditions that could impair a session.
**Description:** Prepare the candidate for a fair and reliable interview start.
**Business value:** Improves candidate experience and avoids preventable failed assessments.
**Normal business flow:** The candidate opens their scheduled session, completes readiness checks and the unscored practice, acknowledges the interview format, and proceeds to the live interview.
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
**Requirement traceability:**
- **REQ-0021**: The platform shall guide a Candidate through microphone, camera, network, and browser pre-flight checks.
- **REQ-0022**: The platform shall provide a two-minute practice question that is never scored.
- **REQ-0023**: The platform shall explain that deeper probing is part of the interview format.
- **REQ-0024**: The platform shall provide captions, question repeat on request, and an audio-only fallback for degraded bandwidth.

### FEAT-09 — Live Technical Interview [P0]
**Purpose:** Run consistent technical assessment sessions without requiring a mentor to conduct every mock.
**Description:** Conduct a realistic AI-led technical mock with auditable interview evidence.
**Business value:** Increases scalable interview capacity and creates evidence for defensible review.
**Normal business flow:** After pre-flight, the candidate participates in a plan-led technical conversation with adaptive deeper probing; the session concludes with evidence available for assessment.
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
**Requirement traceability:**
- **REQ-0025**: The platform shall conduct a 45–75 minute live technical mock interview using an animated AI interviewer with candidate audio and video.
- **REQ-0026**: The platform shall provide a shared code-editor pane during the Interview Session.
- **REQ-0027**: The platform shall maintain a professional, firm, respectful interviewer tone and avoid sarcasm.
- **REQ-0028**: The platform shall record and transcribe every Interview Session.
- **REQ-0029**: The platform shall capture what was asked, what was answered, topic depth reached, and integrity-related signals for each Interview Session.

### FEAT-10 — Auditable Scorecard Drafting [P0]
**Purpose:** Turn interview evidence into a reviewable assessment recommendation.
**Description:** Prepare an evidence-based assessment recommendation after an interview.
**Business value:** Reduces mentor review effort while preserving auditable reasoning.
**Normal business flow:** After a completed session, the Draft Scorecard is prepared and placed in the mentor-review workflow with its assessment evidence.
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
**Requirement traceability:**
- **REQ-0030**: The platform shall prepare a Draft Scorecard from the completed Interview Session evidence.
- **REQ-0031**: The platform shall show the question, answer evidence, applied rubric rationale, and resulting score for each Draft Scorecard.
- **REQ-0032**: The platform shall produce per-dimension rubric scores and a Tier 1, Tier 2, or Tier 3 recommendation for a bench assessment.
- **REQ-0033**: The platform shall produce go, go-with-coaching, or not-ready guidance, JD-specific gaps, and a targeted refresh plan for a client-JD mock.

### FEAT-11 — Mentor Scorecard Review and Release [P0]
**Purpose:** Keep a qualified human accountable for candidate-facing assessment outcomes.
**Description:** Enable human review, correction, sign-off, and controlled release of assessment results.
**Business value:** Protects fairness, trust, and program calibration while shortening assessment turnaround.
**Normal business flow:** The mentor reviews flagged moments and the scorecard evidence, returns it when changes are needed or signs it off; signed-off results are released to the appropriate recipients.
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
**Business rules:**
- `RULE-0001` — A scorecard is a recommendation and must not be released until a Mentor / Reviewer has reviewed and signed it off.
- `RULE-0003` — The platform must not present an AI-generated verdict as a substitute for human evaluation.
- `RULE-0004` — A certification-gate mock supported by the platform still requires distinct humans to review and sign distinct interview sessions.
**Requirement traceability:**
- **REQ-0034**: The platform shall hold each Draft Scorecard for Mentor / Reviewer review before release.
- **REQ-0035**: The platform shall allow a Mentor / Reviewer to sign off or return a Draft Scorecard for revision.
- **REQ-0036**: The platform shall record the Mentor / Reviewer sign-off on each released scorecard.
- **REQ-0037**: The platform shall prevent release of a go verdict while integrity flags remain unresolved.
- **REQ-0038**: The platform shall release a signed-off scorecard to its Candidate.
- **REQ-0039**: The platform shall provide the Staffing/Sales coordinator with a Client-Readiness Report after sign-off of a client-JD mock.

### FEAT-12 — Candidate Scorecard and Evidence Access [P0]
**Purpose:** Provide candidates with actionable, transparent feedback.
**Description:** Give candidates transparent access to their released assessment outcome and their own evidence.
**Business value:** Builds trust in the assessment and helps candidates improve for future interviews.
**Normal business flow:** After release, the candidate opens their scorecard, reviews identified gaps and improvement guidance, and may replay their own evidence-marked session.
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
**Business rules:**
- `RULE-0001` — A scorecard is a recommendation and must not be released until a Mentor / Reviewer has reviewed and signed it off.
- `RULE-0005` — A Candidate may access only their own released scorecard and recording evidence.
**Requirement traceability:**
- **REQ-0040**: The platform shall allow a Candidate to view their released scorecard and improvement plan.
- **REQ-0041**: The platform shall allow a Candidate to replay their own Interview Session recording with evidence markers after scorecard release.

### FEAT-13 — Program Oversight [P2]
**Purpose:** Support operational control and use of assessment outcomes in the broader program.
**Description:** Provide operational oversight of assessment activity and program outputs.
**Business value:** Gives program leadership a consolidated view of scale, exceptions, and follow-up needs.
**Normal business flow:** The Program owner reviews program activity, identifies exceptions or workload issues, and exports results for the existing readiness process.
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
**Requirement traceability:**
- **REQ-0042**: The platform shall allow a Program owner to monitor Interview Sessions, scores, integrity flags, and Mentor / Reviewer workload.
- **REQ-0043**: The platform shall allow a Program owner to export tracker data for the existing readiness program.

## Validations / Business Rules

### RULE-0001
A scorecard is a recommendation and must not be released until a Mentor / Reviewer has reviewed and signed it off.
**Reason:** Human accountability and calibration are required before candidate-facing results are used.
**Trigger:** When a Draft Scorecard is ready for review.
**Exception:** None in v1.
**Edge case:** A scorecard with unresolved integrity flags remains unreleased even after other review activity.
Related requirements: `REQ-0034`, `REQ-0035`, `REQ-0038`
Related features: `FEAT-11` — Mentor Scorecard Review and Release, `FEAT-12` — Candidate Scorecard and Evidence Access
Related entities: `ENT-07` — Draft Scorecard, `ENT-06` — Interview Session

### RULE-0002
Questions created for a JD skill that lacks calibrated Question Bank coverage must be marked UNCALIBRATED and submitted for curator review.
**Reason:** The business must distinguish unvalidated assessment material from calibrated material.
**Trigger:** When Client JD Mapping identifies a required skill without Question Bank coverage.
**Exception:** None in v1.
**Edge case:** The missing skill remains visible in the coverage report even if no question is generated.
Related requirements: `REQ-0010`, `REQ-0011`, `REQ-0006`
Related features: `FEAT-04` — Client JD Intake and Skill Mapping, `FEAT-03` — Question Bank Curation
Related entities: `ENT-03` — Skill Mapping and Coverage Report, `ENT-04` — Question Bank

### RULE-0003
The platform must not present an AI-generated verdict as a substitute for human evaluation.
**Reason:** The platform has not replaced the program's human calibration bar.
**Trigger:** When interview outcomes are reviewed, released, or used in the program.
**Exception:** None in v1.
**Edge case:** A signed-off result remains a mentor-approved recommendation rather than an autonomous AI decision.
Related requirements: `REQ-0034`, `REQ-0036`
Related features: `FEAT-11` — Mentor Scorecard Review and Release
Related entities: `ENT-07` — Draft Scorecard

### RULE-0004
A certification-gate mock supported by the platform still requires distinct humans to review and sign distinct interview sessions.
**Reason:** The platform does not replace the existing certification gate.
**Trigger:** When platform sessions are used in the certification-gate process.
**Exception:** None in v1.
**Edge case:** Whether a mentor-signed AI session counts as one required interviewer remains a program-policy decision.
Related requirements: `REQ-0036`
Related features: `FEAT-11` — Mentor Scorecard Review and Release
Related entities: `ENT-06` — Interview Session, `ENT-07` — Draft Scorecard

### RULE-0005
A Candidate may access only their own released scorecard and recording evidence.
**Reason:** Candidates have a right to view their own assessment information while score visibility remains role-bound.
**Trigger:** When a Candidate opens scorecard or recording evidence.
**Exception:** None in v1.
**Edge case:** Unreleased scorecards are not available to the Candidate.
Related requirements: `REQ-0038`, `REQ-0041`
Related features: `FEAT-12` — Candidate Scorecard and Evidence Access
Related entities: `ENT-01` — Candidate Profile, `ENT-07` — Draft Scorecard, `ENT-06` — Interview Session

## Data Entities

### ENT-01 — Candidate Profile
The program record that represents a candidate's resume-based claims, role context, and Skill Depth Matrix self-ratings for interview preparation.
Business owner: Program owner
Related: Interview Plan — provides candidate context for, Interview Session — is assessed through, Draft Scorecard — receives
Used by features: `FEAT-02` — Candidate Profile Preparation, `FEAT-04` — Client JD Intake and Skill Mapping, `FEAT-05` — JD-Targeted Interview Planning, `FEAT-06` — Bench Assessment Wave Planning, `FEAT-09` — Live Technical Interview, `FEAT-12` — Candidate Scorecard and Evidence Access
Created by journey: `JRN-02` — Program owner initiates a bench assessment wave
Updated by journeys: `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock, `JRN-02` — Program owner initiates a bench assessment wave

### ENT-02 — Client JD Input
A client job description, technical-requirements document, text, or client email used to define a pre-client mock.
Business owner: Staffing/Sales coordinator
Related: Skill Mapping and Coverage Report — is assessed by, Interview Plan — drives
Used by features: `FEAT-04` — Client JD Intake and Skill Mapping, `FEAT-05` — JD-Targeted Interview Planning
Created by journey: `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock

### ENT-03 — Skill Mapping and Coverage Report
The business assessment of a Client JD Input against required skills, seniority, domain context, and available calibrated assessment coverage.
Business owner: Question-bank Curator
Related: Client JD Input — interprets, Question Bank — measures coverage against, Interview Plan — informs
Used by features: `FEAT-03` — Question Bank Curation, `FEAT-04` — Client JD Intake and Skill Mapping
Created by journey: `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock
Updated by journeys: `JRN-06` — Question-bank Curator maintains assessment material

### ENT-04 — Question Bank
The maintained collection of calibrated technical questions, probe ladders, answer guidance, wrong-answer traps, and mapping tags used to compose interviews.
Business owner: Question-bank Curator
Related: Interview Plan — supplies questions to, Skill Mapping and Coverage Report — provides coverage for
Used by features: `FEAT-03` — Question Bank Curation, `FEAT-04` — Client JD Intake and Skill Mapping, `FEAT-05` — JD-Targeted Interview Planning, `FEAT-06` — Bench Assessment Wave Planning
Created by journey: `JRN-06` — Question-bank Curator maintains assessment material
Updated by journeys: `JRN-06` — Question-bank Curator maintains assessment material

### ENT-05 — Interview Plan
The approved composition of a technical interview, including its purpose-specific weighting, selected assessment material, and candidate context.
Business owner: Program owner
Related: Candidate Profile — is tailored to, Client JD Input — may be weighted by, Question Bank — draws from, Interview Session — governs
States: Prepared, Scheduled, Completed, Cancelled
Transitions:
  - Prepared → Scheduled | trigger: A coordinator or program owner schedules an interview session. | condition: A candidate and a valid interview plan are selected.
  - Scheduled → Completed | trigger: The candidate completes the interview session. | condition: The session reaches completion.
  - Prepared → Cancelled | trigger: The organizer cancels the planned session. | condition: No interview session has started.
  - Scheduled → Cancelled | trigger: The organizer cancels the scheduled session. | condition: The interview session has not started.
Used by features: `FEAT-02` — Candidate Profile Preparation, `FEAT-05` — JD-Targeted Interview Planning, `FEAT-06` — Bench Assessment Wave Planning, `FEAT-07` — Interview Scheduling and Manual Invitation, `FEAT-09` — Live Technical Interview
Created by journey: `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock
Updated by journeys: `JRN-02` — Program owner initiates a bench assessment wave

### ENT-06 — Interview Session
A scheduled or completed AI-conducted technical mock containing the candidate's interview participation, assessment evidence, and integrity-related signals.
Business owner: Program owner
Related: Interview Plan — is conducted from, Draft Scorecard — produces, Candidate Profile — assesses
States: Scheduled, In Progress, Completed, Abandoned, Cancelled
Transitions:
  - Scheduled → In Progress | trigger: The candidate starts the session after pre-flight. | condition: The scheduled session is available.
  - In Progress → Completed | trigger: The interview concludes. | condition: The planned interview is completed.
  - In Progress → Abandoned | trigger: The candidate cannot continue or leaves the session. | condition: The session cannot be resumed.
  - Scheduled → Cancelled | trigger: The organizer cancels the session. | condition: The session has not started.
Used by features: `FEAT-07` — Interview Scheduling and Manual Invitation, `FEAT-08` — Candidate Pre-flight and Practice, `FEAT-09` — Live Technical Interview, `FEAT-10` — Auditable Scorecard Drafting, `FEAT-11` — Mentor Scorecard Review and Release, `FEAT-12` — Candidate Scorecard and Evidence Access, `FEAT-13` — Program Oversight
Updated by journeys: `JRN-03` — Candidate completes a technical mock interview, `JRN-02` — Program owner initiates a bench assessment wave

### ENT-07 — Draft Scorecard
The evidence-based assessment recommendation prepared after an Interview Session and subject to mentor review before release.
Business owner: Mentor / Reviewer
Related: Interview Session — assesses, Candidate Profile — is issued to, Client-Readiness Report — contributes to
States: Draft, Pending Review, Returned for Revision, Signed Off, Released
Transitions:
  - Draft → Pending Review | trigger: The completed Interview Session is assessed. | condition: Interview evidence is available.
  - Pending Review → Returned for Revision | trigger: A Mentor / Reviewer requests revision. | condition: The evidence or recommendation requires correction.
  - Returned for Revision → Pending Review | trigger: The revised scorecard is prepared. | condition: Requested revision is complete.
  - Pending Review → Signed Off | trigger: A Mentor / Reviewer signs off. | condition: No unresolved issue prevents approval.
  - Signed Off → Released | trigger: The approved result is made available to the Candidate. | condition: The scorecard is signed off.
Used by features: `FEAT-10` — Auditable Scorecard Drafting, `FEAT-11` — Mentor Scorecard Review and Release, `FEAT-12` — Candidate Scorecard and Evidence Access, `FEAT-13` — Program Oversight
Created by journey: `JRN-03` — Candidate completes a technical mock interview
Updated by journeys: `JRN-04` — Mentor reviews and releases a scorecard

### ENT-08 — Client-Readiness Report
The client-JD-specific outcome summarizing readiness, gaps, and a targeted refresh plan for selected candidates.
Business owner: Staffing/Sales coordinator
Related: Client JD Input — is specific to, Draft Scorecard — summarizes
Used by features: `FEAT-10` — Auditable Scorecard Drafting, `FEAT-11` — Mentor Scorecard Review and Release
Created by journey: `JRN-04` — Mentor reviews and releases a scorecard
Updated by journeys: `JRN-04` — Mentor reviews and releases a scorecard

### ENT-09 — Assessment Wave
An individual or cohort arrangement for a primary-skill bench assessment at a selected stack and band.
Business owner: Program owner
Related: Candidate Profile — includes, Interview Plan — creates, Interview Session — schedules
States: Planned, Scheduled, In Progress, Completed, Cancelled
Transitions:
  - Planned → Scheduled | trigger: The Program owner confirms the assessment wave. | condition: Candidates, stack, and band are selected.
  - Scheduled → In Progress | trigger: The first scheduled session starts. | condition: At least one candidate starts.
  - In Progress → Completed | trigger: All intended sessions are resolved. | condition: No outstanding scheduled session remains.
  - Planned → Cancelled | trigger: The Program owner cancels the wave. | condition: No session has started.
Used by features: `FEAT-06` — Bench Assessment Wave Planning, `FEAT-07` — Interview Scheduling and Manual Invitation, `FEAT-13` — Program Oversight
Created by journey: `JRN-02` — Program owner initiates a bench assessment wave
Updated by journeys: `JRN-02` — Program owner initiates a bench assessment wave

## Glossary (canonical terms — use exactly as defined)

- **Client-JD mock**: A pre-client technical mock interview tailored to a specific client job description.
- **Bench assessment**: A primary-skill technical assessment for a bench engineer calibrated to the existing Skill Depth Matrix and band expectations.
- **Skill Depth Matrix**: The existing program framework of technical items and band expectations used to calibrate bench assessments.
- **Interview Plan**: The business composition that determines interview purpose, weighting, selected material, and candidate context.
- **Draft Scorecard**: An AI-prepared assessment recommendation awaiting or undergoing mentor review.
- **UNCALIBRATED**: The required marker for generated questions addressing a Client JD skill without calibrated Question Bank coverage.
- **Client-Readiness Report**: The client-JD-specific readiness outcome containing go, go-with-coaching, or not-ready guidance, gaps, and a refresh plan.
- **Integrity flag**: An assessment signal requiring appropriate human consideration before a result is released.

