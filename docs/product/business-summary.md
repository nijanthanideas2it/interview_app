# interview_app — Business Summary
*Source: INTERVIEW-APP-BRD-01 | Status: pending*

## Business Problem

The internal Interview-Readiness Program lacks enough senior mentors to run consistent, timely technical mock interviews at scale; evaluations vary by mentor and are insufficiently auditable, while client-JD-driven preparation must happen quickly.

## Business Objective

Enable a single organization to conduct realistic, evidence-based technical mock interviews and calibrated bench assessments, while retaining mentor accountability for every released result.

## Success Metrics

Within 60 days of launch, 100% of pre-client mocks run through the platform; by day 90, at least 80% of weekly program mocks run through it. Reduce mentor time per assessed candidate to 15 minutes or less and produce JD-to-readiness reports within 48 hours. Achieve candidate fairness ratings of at least 4/5, abandonment below 5%, and no released go verdict with unresolved integrity flags. Track whether candidates rated go clear client interviews at least twice the historical rate.

## Stakeholders

- Candidate (bench engineer)
- Mentor / Reviewer
- Program owner
- Staffing/Sales coordinator
- Question-bank Curator
- Interview-Readiness Program leadership

## Assumptions

- The existing Readiness Tracker can accept the program outputs required for bench assessments. _(risk if wrong: Bench-assessment results may require a manual interim process or a revised scope decision.)_
- The organization will define whether a mentor-signed AI session counts toward the required-interviewer policy for certification-gate mocks. _(risk if wrong: Platform results could be used inconsistently in certification decisions.)_
- The v1 editor's code-execution capability remains undecided. _(risk if wrong: Interview design and candidate expectations could diverge from the delivered capability.)_
- Speech recognition will be sufficiently robust for Hindi and Tamil accents after validation with internal engineers. _(risk if wrong: Candidates may receive an unfair experience or incomplete assessment evidence.)_

## Constraints

- v1 is for internal use by a single organization. (organizational)
- The Staffing/Sales coordinator manually sends each scheduled-session link to the candidate in v1. (organizational)
- User access and provisioning in v1 use company SSO with roles. (organizational)
- A client-JD readiness report is targeted within 24–48 hours after the client JD arrives. (timeline)
- A candidate scorecard is targeted within 24 hours after mentor sign-off. (timeline)
- The platform must support the candidate's right to view their own assessment data and retain recordings for 12 months before purge, with configurable retention. (regulatory)

## High-Level Business Scope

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

## Out of Scope

- Hiring or applicant-tracking functionality.
- External candidates.
- Multi-tenant administration.
- Billing.
- White-labeling.
- Behavioral, HR, or culture-fit interview simulation.
- Replacing the existing certification gate.

