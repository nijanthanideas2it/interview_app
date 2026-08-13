# Mentor Scorecard Review and Release — Module Specification (MOD-11-SPEC)

**Module:** `MOD-11` | **Capability:** `CAP-04` — Assessment Review and Program Insight

## Overview

Keeps human reviewers accountable for released assessment outcomes.

## Business Purpose

Ensures that candidate-facing assessment outcomes remain accountable to qualified human evaluation.

## Scope

Holds Draft Scorecards for Mentor / Reviewer review, records the review decision, prevents impermissible release, and releases signed-off outcomes to the appropriate recipients.

## Out of Scope

- Replacing the existing certification gate.

## Business Actors

- `PERSONA-01` — Candidate (bench engineer)
- `PERSONA-02` — Mentor / Reviewer
- `PERSONA-04` — Staffing/Sales coordinator

## Business Workflow

A Mentor / Reviewer reviews a Draft Scorecard and its evidence. The reviewer returns it for revision or signs it off. After the required conditions are satisfied, the signed-off scorecard is released to the Candidate and, for a client-JD mock, the Client-Readiness Report is provided to the Staffing/Sales coordinator.

## Business Scenarios

### Happy Path

A Mentor / Reviewer signs off a Draft Scorecard and the approved outcome is released to its intended recipients.

### Alternate Flows

- The Mentor / Reviewer returns the Draft Scorecard for revision before a later sign-off.

### Exception Flows

- A go verdict is not released while integrity flags remain unresolved.
- A draft without Mentor / Reviewer sign-off is not released.

## Business Rules

- `RULE-0001` — A scorecard is a recommendation and must not be released until a Mentor / Reviewer has reviewed and signed it off.
- `RULE-0003` — The platform must not present an AI-generated verdict as a substitute for human evaluation.
- `RULE-0004` — A certification-gate mock supported by the platform still requires distinct humans to review and sign distinct interview sessions.

## Dependencies

- `MOD-10` — Requires a Draft Scorecard and its assessment evidence for review.
- `MOD-12` — Makes the signed-off scorecard available for the candidate-access workflow.

**Consumes:**
- `ENT-06` — Interview Session
- `ENT-07` — Draft Scorecard

**Produces:**
- `ENT-07` — Draft Scorecard
- `ENT-08` — Client-Readiness Report

**Uses:**
- `JRN-04` — Mentor reviews and releases a scorecard

**Owns (implements):**
- `FEAT-11` — Mentor Scorecard Review and Release

**Uses (features owned by other modules):**
- `FEAT-10` — Auditable Scorecard Drafting (Auditable Scorecard Drafting)

## Business State Lifecycle

Awaiting review → Returned for revision → Signed off → Released → Blocked

- **Awaiting review** — The Draft Scorecard is held for Mentor / Reviewer consideration.
- **Returned for revision** — The reviewer requires changes before sign-off.
- **Signed off** — A Mentor / Reviewer has approved the assessment recommendation.
- **Released** — The signed-off outcome is available to its intended recipient.
- **Blocked** — Release is prevented until unresolved integrity flags are addressed.

## Acceptance Criteria

- A Draft Scorecard is held for human review before release.
- A Mentor / Reviewer can sign off or return a draft, and sign-off is recorded.
- A go verdict with unresolved integrity flags is not released.
- A signed-off scorecard and applicable Client-Readiness Report are provided as addressed by REQ-0038 and REQ-0039.

## Features

### Mentor Scorecard Review and Release

Supports human review, sign-off, return for revision, and controlled release.

- **REQ-0034** — The platform shall hold each Draft Scorecard for Mentor / Reviewer review before release.
- **REQ-0035** — The platform shall allow a Mentor / Reviewer to sign off or return a Draft Scorecard for revision.
- **REQ-0036** — The platform shall record the Mentor / Reviewer sign-off on each released scorecard.
- **REQ-0037** — The platform shall prevent release of a go verdict while integrity flags remain unresolved.
- **REQ-0038** — The platform shall release a signed-off scorecard to its Candidate.
- **REQ-0039** — The platform shall provide the Staffing/Sales coordinator with a Client-Readiness Report after sign-off of a client-JD mock.

## Requirements traceability

| REQ ID | Requirement |
| --- | --- |
| `REQ-0034` | The platform shall hold each Draft Scorecard for Mentor / Reviewer review before release. |
| `REQ-0035` | The platform shall allow a Mentor / Reviewer to sign off or return a Draft Scorecard for revision. |
| `REQ-0036` | The platform shall record the Mentor / Reviewer sign-off on each released scorecard. |
| `REQ-0037` | The platform shall prevent release of a go verdict while integrity flags remain unresolved. |
| `REQ-0038` | The platform shall release a signed-off scorecard to its Candidate. |
| `REQ-0039` | The platform shall provide the Staffing/Sales coordinator with a Client-Readiness Report after sign-off of a client-JD mock. |
