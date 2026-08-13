# Product Requirements Document (PRD)

**Project:** interview_app
**Version:** v1
**Status:** Finalized
**Author:** AntiClock (Maker) — human-approved

---

# 1. Executive Summary

The internal Interview-Readiness Program lacks enough senior mentors to run consistent, timely technical mock interviews at scale; evaluations vary by mentor and are insufficiently auditable, while client-JD-driven preparation must happen quickly.

Enable a single organization to conduct realistic, evidence-based technical mock interviews and calibrated bench assessments, while retaining mentor accountability for every released result.

---

# 2. Business Goals & Success Metrics

Within 60 days of launch, 100% of pre-client mocks run through the platform; by day 90, at least 80% of weekly program mocks run through it. Reduce mentor time per assessed candidate to 15 minutes or less and produce JD-to-readiness reports within 48 hours. Achieve candidate fairness ratings of at least 4/5, abandonment below 5%, and no released go verdict with unresolved integrity flags. Track whether candidates rated go clear client interviews at least twice the historical rate.

---

# 3. Target Users

- **Candidate (bench engineer)** (PERSONA-01) — Complete a fair, realistic technical mock interview., Understand strengths, gaps, and an improvement plan from a released scorecard., Review their own recorded evidence after results are released.
- **Mentor / Reviewer** (PERSONA-02) — Review assessment evidence efficiently., Apply human judgment and sign off trustworthy scorecards., Identify results requiring revision or integrity follow-up.
- **Program owner** (PERSONA-03) — Run individual and cohort assessment waves., Monitor sessions, outcomes, integrity flags, and reviewer workload., Use assessment results in the existing readiness program.
- **Staffing/Sales coordinator** (PERSONA-04) — Create a targeted pre-client mock from a client JD., Select shortlisted candidates and arrange their sessions., Receive readiness reports in time for client preparation.
- **Question-bank Curator** (PERSONA-05) — Maintain calibrated assessment material and answer guidance., Keep JD-mapping coverage current., Review material created for uncovered skills.

---

# 4. Product Scope

## Included

- Company SSO Role Access
- Candidate Profile Preparation
- Question Bank Curation
- Client JD Intake and Skill Mapping
- JD-Targeted Interview Planning
- Bench Assessment Wave Planning
- Interview Scheduling and Manual Invitation
- Candidate Pre-flight and Practice
- Live Technical Interview
- Auditable Scorecard Drafting
- Mentor Scorecard Review and Release
- Candidate Scorecard and Evidence Access
- Program Oversight

## Excluded

- Hiring or applicant-tracking functionality.
- External candidates.
- Multi-tenant administration.
- Billing.
- White-labeling.
- Behavioral, HR, or culture-fit interview simulation.
- Replacing the existing certification gate.

---

# 6. User Journeys

- **JRN-01** (PERSONA-04) — Staffing/Sales coordinator prepares a client-JD mock: Submit the Client JD Input and select the shortlisted candidate or candidates. → Review the Skill Mapping and Coverage Report. → Decide whether coverage gaps or UNCALIBRATED material permit planning to continue. → Create and confirm a JD-targeted Interview Plan. → Schedule the Interview Session. → Obtain the scheduled-session link. → Manually send the session link to each selected Candidate. → _A Scheduled Interview Session exists and the coordinator has manually sent its link to the Candidate._
- **JRN-02** (PERSONA-03) — Program owner initiates a bench assessment wave: Select an individual candidate or cohort. → Select the target stack and band. → Choose standard assessment or weekly-mock mode. → Create the Assessment Wave. → Review the resulting bench-assessment Interview Plans. → Schedule the resulting Interview Sessions. → Monitor progress and follow up on unresolved sessions or exceptions. → _An Assessment Wave with scheduled bench-assessment sessions is underway._
- **JRN-03** (PERSONA-01) — Candidate completes a technical mock interview: Open the session link. → Complete microphone, camera, network, and browser checks. → Complete the unscored practice question. → Review the interview-format explanation. → Start the live technical interview. → Participate in questions, deeper probes, and any shared-editor discussion. → Complete the interview or report an issue that prevents continuation. → _The Interview Session is Completed with assessment evidence, or is Abandoned for business follow-up._
- **JRN-04** (PERSONA-02) — Mentor reviews and releases a scorecard: Open the Draft Scorecard and its assessment evidence. → Review questions, answers, rubric rationale, scores, and flagged moments. → Review integrity flags. → Decide whether the draft requires revision. → Sign off an acceptable scorecard. → Release the signed-off scorecard to the Candidate. → For a client-JD mock, make the Client-Readiness Report available to the Staffing/Sales coordinator. → _A signed-off scorecard is released to the Candidate, with the applicable program or client-readiness outcome available._
- **JRN-05** (PERSONA-01) — Candidate reviews released scorecard and evidence: Open the released scorecard. → Review assessment outcomes and improvement guidance. → Open evidence-marked recording replay if desired. → Use the feedback to prepare for subsequent program activity or a client interview. → _The Candidate has transparent access to their own released feedback and evidence._
- **JRN-06** (PERSONA-05) — Question-bank Curator maintains assessment material: Open the Question Bank Workspace or Coverage Review Queue. → Review existing assessment material or a queued UNCALIBRATED item. → Update or add questions, probe ladders, answer guidance, and mapping tags as appropriate. → Record the curation decision. → Make calibrated material available for future eligible plans. → _Question Bank coverage and calibration status are updated for future planning._
- **JRN-07** (PERSONA-03) — Program owner monitors assessment operations: Open the Program Dashboard. → Review Interview Sessions, scores, integrity flags, and reviewer workload. → Identify exceptions requiring operational follow-up. → Export tracker data for the existing readiness program when needed. → _The Program owner has operational oversight and, where needed, tracker data for the existing readiness program._

---

# 7. Features & Requirements

## Company SSO Role Access (FEAT-01 · P0)

Provide role-based business access for internal users.

- **REQ-0001** — The platform shall provide internal users access through company SSO with roles.
- **REQ-0002** — The platform shall present each role only the business capabilities and information relevant to its workflow.

## Candidate Profile Preparation (FEAT-02 · P0)

Maintain candidate context for targeted mock interviews and bench assessments.

- **REQ-0003** — The platform shall maintain each Candidate Profile with resume-based claims, role context, and Skill Depth Matrix self-ratings.
- **REQ-0004** — The platform shall use Candidate Profile claims as targets for project-anchored interview probes.

## Question Bank Curation (FEAT-03 · P0)

Maintain calibrated questions and their assessment guidance.

- **REQ-0005** — The platform shall allow a Question-bank Curator to maintain calibrated questions, probe ladders, answer guidance, wrong-answer traps, and mapping tags.
- **REQ-0006** — The platform shall queue UNCALIBRATED questions for Question-bank Curator review.

## Client JD Intake and Skill Mapping (FEAT-04 · P0)

Capture a client’s technical requirements and assess their coverage in the question bank.

- **REQ-0007** — The platform shall allow a Staffing/Sales coordinator to submit a Client JD Input in document, text, or client-email form.
- **REQ-0008** — The platform shall identify required skills, nice-to-haves, seniority signals, domain context, and stated interview format from a Client JD Input.
- **REQ-0009** — The platform shall map identified Client JD skills to Skill Depth Matrix items and rubric dimensions.
- **REQ-0010** — The platform shall identify Client JD skills without calibrated Question Bank coverage.
- **REQ-0011** — The platform shall mark generated questions for uncovered Client JD skills as UNCALIBRATED.

## JD-Targeted Interview Planning (FEAT-05 · P0)

Create a client-JD-weighted technical interview plan.

- **REQ-0012** — The platform shall create a 60–75 minute Interview Plan weighted to the Client JD Input.
- **REQ-0013** — The platform shall select Interview Plan questions from the Question Bank using Candidate Profile context and the Skill Mapping and Coverage Report.
- **REQ-0014** — The platform shall include project-anchored probes in a JD-targeted Interview Plan.

## Bench Assessment Wave Planning (FEAT-06 · P0)

Plan individual or cohort primary-skill assessments by stack and band.

- **REQ-0015** — The platform shall allow a Program owner to create an individual or cohort Assessment Wave for a selected stack and band.
- **REQ-0016** — The platform shall create a bench-assessment Interview Plan from Skill Depth Matrix self-ratings and band expectations.
- **REQ-0017** — The platform shall require coverage of every Skill Depth Matrix item self-rated 3–4 and expected coverage across all six dimensions in a bench-assessment Interview Plan.
- **REQ-0018** — The platform shall support a 40-minute weekly-mock mode with question rotation that prevents a Candidate from seeing the same question twice.

## Interview Scheduling and Manual Invitation (FEAT-07 · P0)

Schedule a prepared plan and support manual delivery of the candidate’s session link.

- **REQ-0019** — The platform shall allow an authorized organizer to schedule an Interview Session from a Prepared Interview Plan.
- **REQ-0020** — The platform shall provide the scheduled-session link to the Staffing/Sales coordinator for manual delivery to the Candidate.

## Candidate Pre-flight and Practice (FEAT-08 · P0)

Prepare the candidate for a fair and reliable interview start.

- **REQ-0021** — The platform shall guide a Candidate through microphone, camera, network, and browser pre-flight checks.
- **REQ-0022** — The platform shall provide a two-minute practice question that is never scored.
- **REQ-0023** — The platform shall explain that deeper probing is part of the interview format.
- **REQ-0024** — The platform shall provide captions, question repeat on request, and an audio-only fallback for degraded bandwidth.

## Live Technical Interview (FEAT-09 · P0)

Conduct a realistic AI-led technical mock with auditable interview evidence.

- **REQ-0025** — The platform shall conduct a 45–75 minute live technical mock interview using an animated AI interviewer with candidate audio and video.
- **REQ-0026** — The platform shall provide a shared code-editor pane during the Interview Session.
- **REQ-0027** — The platform shall maintain a professional, firm, respectful interviewer tone and avoid sarcasm.
- **REQ-0028** — The platform shall record and transcribe every Interview Session.
- **REQ-0029** — The platform shall capture what was asked, what was answered, topic depth reached, and integrity-related signals for each Interview Session.

## Auditable Scorecard Drafting (FEAT-10 · P0)

Prepare an evidence-based assessment recommendation after an interview.

- **REQ-0030** — The platform shall prepare a Draft Scorecard from the completed Interview Session evidence.
- **REQ-0031** — The platform shall show the question, answer evidence, applied rubric rationale, and resulting score for each Draft Scorecard.
- **REQ-0032** — The platform shall produce per-dimension rubric scores and a Tier 1, Tier 2, or Tier 3 recommendation for a bench assessment.
- **REQ-0033** — The platform shall produce go, go-with-coaching, or not-ready guidance, JD-specific gaps, and a targeted refresh plan for a client-JD mock.

## Mentor Scorecard Review and Release (FEAT-11 · P0)

Enable human review, correction, sign-off, and controlled release of assessment results.

- **REQ-0034** — The platform shall hold each Draft Scorecard for Mentor / Reviewer review before release.
- **REQ-0035** — The platform shall allow a Mentor / Reviewer to sign off or return a Draft Scorecard for revision.
- **REQ-0036** — The platform shall record the Mentor / Reviewer sign-off on each released scorecard.
- **REQ-0037** — The platform shall prevent release of a go verdict while integrity flags remain unresolved.
- **REQ-0038** — The platform shall release a signed-off scorecard to its Candidate.
- **REQ-0039** — The platform shall provide the Staffing/Sales coordinator with a Client-Readiness Report after sign-off of a client-JD mock.

## Candidate Scorecard and Evidence Access (FEAT-12 · P0)

Give candidates transparent access to their released assessment outcome and their own evidence.

- **REQ-0040** — The platform shall allow a Candidate to view their released scorecard and improvement plan.
- **REQ-0041** — The platform shall allow a Candidate to replay their own Interview Session recording with evidence markers after scorecard release.

## Program Oversight (FEAT-13 · P2)

Provide operational oversight of assessment activity and program outputs.

- **REQ-0042** — The platform shall allow a Program owner to monitor Interview Sessions, scores, integrity flags, and Mentor / Reviewer workload.
- **REQ-0043** — The platform shall allow a Program owner to export tracker data for the existing readiness program.

---

# 8. Business Rules

- **RULE-0001** — A scorecard is a recommendation and must not be released until a Mentor / Reviewer has reviewed and signed it off.
- **RULE-0002** — Questions created for a JD skill that lacks calibrated Question Bank coverage must be marked UNCALIBRATED and submitted for curator review.
- **RULE-0003** — The platform must not present an AI-generated verdict as a substitute for human evaluation.
- **RULE-0004** — A certification-gate mock supported by the platform still requires distinct humans to review and sign distinct interview sessions.
- **RULE-0005** — A Candidate may access only their own released scorecard and recording evidence.

---

# 9. Data Entities

- **Candidate Profile** (ENT-01) (owned by Program owner) — The program record that represents a candidate's resume-based claims, role context, and Skill Depth Matrix self-ratings for interview preparation.
- **Client JD Input** (ENT-02) (owned by Staffing/Sales coordinator) — A client job description, technical-requirements document, text, or client email used to define a pre-client mock.
- **Skill Mapping and Coverage Report** (ENT-03) (owned by Question-bank Curator) — The business assessment of a Client JD Input against required skills, seniority, domain context, and available calibrated assessment coverage.
- **Question Bank** (ENT-04) (owned by Question-bank Curator) — The maintained collection of calibrated technical questions, probe ladders, answer guidance, wrong-answer traps, and mapping tags used to compose interviews.
- **Interview Plan** (ENT-05) (owned by Program owner) — The approved composition of a technical interview, including its purpose-specific weighting, selected assessment material, and candidate context. — lifecycle: Prepared → Scheduled → Completed → Cancelled
- **Interview Session** (ENT-06) (owned by Program owner) — A scheduled or completed AI-conducted technical mock containing the candidate's interview participation, assessment evidence, and integrity-related signals. — lifecycle: Scheduled → In Progress → Completed → Abandoned → Cancelled
- **Draft Scorecard** (ENT-07) (owned by Mentor / Reviewer) — The evidence-based assessment recommendation prepared after an Interview Session and subject to mentor review before release. — lifecycle: Draft → Pending Review → Returned for Revision → Signed Off → Released
- **Client-Readiness Report** (ENT-08) (owned by Staffing/Sales coordinator) — The client-JD-specific outcome summarizing readiness, gaps, and a targeted refresh plan for selected candidates.
- **Assessment Wave** (ENT-09) (owned by Program owner) — An individual or cohort arrangement for a primary-skill bench assessment at a selected stack and band. — lifecycle: Planned → Scheduled → In Progress → Completed → Cancelled

---

# 10. Screens

- **Business Workspace** (SCR-01) — Provide each internal role an entry point to its permitted business workflows.
- **Candidate Profile** (SCR-02) — Prepare and review candidate context for interview planning.
- **Question Bank Workspace** (SCR-03) — Maintain calibrated assessment material.
- **Coverage Review Queue** (SCR-04) — Review uncovered-skill material requiring curator action.
- **Client JD Intake** (SCR-05) — Capture the client requirement and select candidates for a pre-client mock.
- **Skill Mapping Review** (SCR-06) — Review the client-JD skill assessment and question-bank coverage.
- **Interview Plan Review** (SCR-07) — Confirm the composition of a targeted or bench assessment interview.
- **Assessment Wave Setup** (SCR-08) — Create and organize an individual or cohort bench assessment.
- **Interview Scheduling** (SCR-09) — Schedule an interview and obtain the manual invitation link.
- **Candidate Pre-flight** (SCR-10) — Confirm readiness and orient the candidate before a live interview.
- **Live Interview** (SCR-11) — Conduct the candidate’s plan-led technical mock.
- **Scorecard Review** (SCR-12) — Enable mentor evidence review and sign-off decision-making.
- **Client-Readiness Report** (SCR-13) — Provide the coordinator with the approved JD-specific readiness outcome.
- **Candidate Scorecard** (SCR-14) — Provide the candidate’s released outcome, improvement guidance, and evidence access.
- **Program Dashboard** (SCR-15) — Give the Program owner operational visibility and tracker export access.

---

# 11. Glossary

- **Client-JD mock** — A pre-client technical mock interview tailored to a specific client job description.
- **Bench assessment** — A primary-skill technical assessment for a bench engineer calibrated to the existing Skill Depth Matrix and band expectations.
- **Skill Depth Matrix** — The existing program framework of technical items and band expectations used to calibrate bench assessments.
- **Interview Plan** — The business composition that determines interview purpose, weighting, selected material, and candidate context.
- **Draft Scorecard** — An AI-prepared assessment recommendation awaiting or undergoing mentor review.
- **UNCALIBRATED** — The required marker for generated questions addressing a Client JD skill without calibrated Question Bank coverage.
- **Client-Readiness Report** — The client-JD-specific readiness outcome containing go, go-with-coaching, or not-ready guidance, gaps, and a refresh plan.
- **Integrity flag** — An assessment signal requiring appropriate human consideration before a result is released.

