# Business Requirements Document (BRD)

Project: interview_app

Version: v1

---

# 1. Business Background

The internal Interview-Readiness Program lacks enough senior mentors to run consistent, timely technical mock interviews at scale; evaluations vary by mentor and are insufficiently auditable, while client-JD-driven preparation must happen quickly.

---

# 2. Business Objectives

Enable a single organization to conduct realistic, evidence-based technical mock interviews and calibrated bench assessments, while retaining mentor accountability for every released result.

---

# 3. Stakeholders

- Candidate (bench engineer)
- Mentor / Reviewer
- Program owner
- Staffing/Sales coordinator
- Question-bank Curator
- Interview-Readiness Program leadership

---

# 4. Business Requirements

## Company SSO Role Access

- **REQ-0001** — The platform shall provide internal users access through company SSO with roles.
- **REQ-0002** — The platform shall present each role only the business capabilities and information relevant to its workflow.
## Candidate Profile Preparation

- **REQ-0003** — The platform shall maintain each Candidate Profile with resume-based claims, role context, and Skill Depth Matrix self-ratings.
- **REQ-0004** — The platform shall use Candidate Profile claims as targets for project-anchored interview probes.
## Question Bank Curation

- **REQ-0005** — The platform shall allow a Question-bank Curator to maintain calibrated questions, probe ladders, answer guidance, wrong-answer traps, and mapping tags.
- **REQ-0006** — The platform shall queue UNCALIBRATED questions for Question-bank Curator review.
## Client JD Intake and Skill Mapping

- **REQ-0007** — The platform shall allow a Staffing/Sales coordinator to submit a Client JD Input in document, text, or client-email form.
- **REQ-0008** — The platform shall identify required skills, nice-to-haves, seniority signals, domain context, and stated interview format from a Client JD Input.
- **REQ-0009** — The platform shall map identified Client JD skills to Skill Depth Matrix items and rubric dimensions.
- **REQ-0010** — The platform shall identify Client JD skills without calibrated Question Bank coverage.
- **REQ-0011** — The platform shall mark generated questions for uncovered Client JD skills as UNCALIBRATED.
## JD-Targeted Interview Planning

- **REQ-0012** — The platform shall create a 60–75 minute Interview Plan weighted to the Client JD Input.
- **REQ-0013** — The platform shall select Interview Plan questions from the Question Bank using Candidate Profile context and the Skill Mapping and Coverage Report.
- **REQ-0014** — The platform shall include project-anchored probes in a JD-targeted Interview Plan.
## Bench Assessment Wave Planning

- **REQ-0015** — The platform shall allow a Program owner to create an individual or cohort Assessment Wave for a selected stack and band.
- **REQ-0016** — The platform shall create a bench-assessment Interview Plan from Skill Depth Matrix self-ratings and band expectations.
- **REQ-0017** — The platform shall require coverage of every Skill Depth Matrix item self-rated 3–4 and expected coverage across all six dimensions in a bench-assessment Interview Plan.
- **REQ-0018** — The platform shall support a 40-minute weekly-mock mode with question rotation that prevents a Candidate from seeing the same question twice.
## Interview Scheduling and Manual Invitation

- **REQ-0019** — The platform shall allow an authorized organizer to schedule an Interview Session from a Prepared Interview Plan.
- **REQ-0020** — The platform shall provide the scheduled-session link to the Staffing/Sales coordinator for manual delivery to the Candidate.
## Candidate Pre-flight and Practice

- **REQ-0021** — The platform shall guide a Candidate through microphone, camera, network, and browser pre-flight checks.
- **REQ-0022** — The platform shall provide a two-minute practice question that is never scored.
- **REQ-0023** — The platform shall explain that deeper probing is part of the interview format.
- **REQ-0024** — The platform shall provide captions, question repeat on request, and an audio-only fallback for degraded bandwidth.
## Live Technical Interview

- **REQ-0025** — The platform shall conduct a 45–75 minute live technical mock interview using an animated AI interviewer with candidate audio and video.
- **REQ-0026** — The platform shall provide a shared code-editor pane during the Interview Session.
- **REQ-0027** — The platform shall maintain a professional, firm, respectful interviewer tone and avoid sarcasm.
- **REQ-0028** — The platform shall record and transcribe every Interview Session.
- **REQ-0029** — The platform shall capture what was asked, what was answered, topic depth reached, and integrity-related signals for each Interview Session.
## Auditable Scorecard Drafting

- **REQ-0030** — The platform shall prepare a Draft Scorecard from the completed Interview Session evidence.
- **REQ-0031** — The platform shall show the question, answer evidence, applied rubric rationale, and resulting score for each Draft Scorecard.
- **REQ-0032** — The platform shall produce per-dimension rubric scores and a Tier 1, Tier 2, or Tier 3 recommendation for a bench assessment.
- **REQ-0033** — The platform shall produce go, go-with-coaching, or not-ready guidance, JD-specific gaps, and a targeted refresh plan for a client-JD mock.
## Mentor Scorecard Review and Release

- **REQ-0034** — The platform shall hold each Draft Scorecard for Mentor / Reviewer review before release.
- **REQ-0035** — The platform shall allow a Mentor / Reviewer to sign off or return a Draft Scorecard for revision.
- **REQ-0036** — The platform shall record the Mentor / Reviewer sign-off on each released scorecard.
- **REQ-0037** — The platform shall prevent release of a go verdict while integrity flags remain unresolved.
- **REQ-0038** — The platform shall release a signed-off scorecard to its Candidate.
- **REQ-0039** — The platform shall provide the Staffing/Sales coordinator with a Client-Readiness Report after sign-off of a client-JD mock.
## Candidate Scorecard and Evidence Access

- **REQ-0040** — The platform shall allow a Candidate to view their released scorecard and improvement plan.
- **REQ-0041** — The platform shall allow a Candidate to replay their own Interview Session recording with evidence markers after scorecard release.
## Program Oversight

- **REQ-0042** — The platform shall allow a Program owner to monitor Interview Sessions, scores, integrity flags, and Mentor / Reviewer workload.
- **REQ-0043** — The platform shall allow a Program owner to export tracker data for the existing readiness program.

---

# 5. Business Rules

- **RULE-0001** — A scorecard is a recommendation and must not be released until a Mentor / Reviewer has reviewed and signed it off. _(when: When a Draft Scorecard is ready for review.)_ _(except: None in v1.)_
- **RULE-0002** — Questions created for a JD skill that lacks calibrated Question Bank coverage must be marked UNCALIBRATED and submitted for curator review. _(when: When Client JD Mapping identifies a required skill without Question Bank coverage.)_ _(except: None in v1.)_
- **RULE-0003** — The platform must not present an AI-generated verdict as a substitute for human evaluation. _(when: When interview outcomes are reviewed, released, or used in the program.)_ _(except: None in v1.)_
- **RULE-0004** — A certification-gate mock supported by the platform still requires distinct humans to review and sign distinct interview sessions. _(when: When platform sessions are used in the certification-gate process.)_ _(except: None in v1.)_
- **RULE-0005** — A Candidate may access only their own released scorecard and recording evidence. _(when: When a Candidate opens scorecard or recording evidence.)_ _(except: None in v1.)_

---

# 6. Assumptions

- **ASM-01** — The existing Readiness Tracker can accept the program outputs required for bench assessments. _(risk if wrong: Bench-assessment results may require a manual interim process or a revised scope decision.)_
- **ASM-02** — The organization will define whether a mentor-signed AI session counts toward the required-interviewer policy for certification-gate mocks. _(risk if wrong: Platform results could be used inconsistently in certification decisions.)_
- **ASM-03** — The v1 editor's code-execution capability remains undecided. _(risk if wrong: Interview design and candidate expectations could diverge from the delivered capability.)_
- **ASM-04** — Speech recognition will be sufficiently robust for Hindi and Tamil accents after validation with internal engineers. _(risk if wrong: Candidates may receive an unfair experience or incomplete assessment evidence.)_

---

# 7. Constraints

- **CON-01** (organizational) — v1 is for internal use by a single organization.
- **CON-02** (organizational) — The Staffing/Sales coordinator manually sends each scheduled-session link to the candidate in v1.
- **CON-03** (organizational) — User access and provisioning in v1 use company SSO with roles.
- **CON-04** (timeline) — A client-JD readiness report is targeted within 24–48 hours after the client JD arrives.
- **CON-05** (timeline) — A candidate scorecard is targeted within 24 hours after mentor sign-off.
- **CON-06** (regulatory) — The platform must support the candidate's right to view their own assessment data and retain recordings for 12 months before purge, with configurable retention.

---

# 8. Success Criteria

Within 60 days of launch, 100% of pre-client mocks run through the platform; by day 90, at least 80% of weekly program mocks run through it. Reduce mentor time per assessed candidate to 15 minutes or less and produce JD-to-readiness reports within 48 hours. Achieve candidate fairness ratings of at least 4/5, abandonment below 5%, and no released go verdict with unresolved integrity flags. Track whether candidates rated go clear client interviews at least twice the historical rate.

---

