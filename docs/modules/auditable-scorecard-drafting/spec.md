# Auditable Scorecard Drafting — Module Specification (MOD-10-SPEC)

**Module:** `MOD-10` | **Capability:** `CAP-04` — Assessment Review and Program Insight

## Overview

Prepares an evidence-based assessment recommendation for human review.

## Business Purpose

Gives the Mentor / Reviewer a transparent, evidence-based recommendation on which to make a human decision.

## Scope

Prepares a Draft Scorecard from completed session evidence, including the applicable bench or Client JD assessment outcome.

## Business Actors

- `PERSONA-02` — Mentor / Reviewer

## Business Workflow

After an Interview Session is completed, its evidence is assessed into a Draft Scorecard. The draft presents its evidence and rationale, produces the outcome appropriate to the interview purpose, and enters mentor review.

## Business Scenarios

### Happy Path

A completed session produces a Draft Scorecard that is ready for mentor review.

### Alternate Flows

- The draft produces the applicable bench recommendation or Client JD readiness guidance.

### Exception Flows

- A Draft Scorecard cannot be prepared when the completed session lacks the evidence needed for assessment.

## Business Rules

- `RULE-0003` — The platform must not present an AI-generated verdict as a substitute for human evaluation.

## Dependencies

- `MOD-09` — Uses completed Interview Session evidence as the basis for the Draft Scorecard.
- `MOD-05` — Uses the targeted plan purpose to produce the applicable Client JD outcome.
- `MOD-06` — Uses the bench-assessment plan purpose to produce the applicable program recommendation.

**Consumes:**
- `ENT-05` — Interview Plan
- `ENT-06` — Interview Session

**Produces:**
- `ENT-07` — Draft Scorecard

**Uses:**
- `JRN-04` — Mentor reviews and releases a scorecard

**Owns (implements):**
- `FEAT-10` — Auditable Scorecard Drafting

**Uses (features owned by other modules):**
- `FEAT-09` — Live Technical Interview (Live Technical Interview)

## Business State Lifecycle

In preparation → Ready for review → Returned for revision

- **In preparation** — Completed session evidence is being assessed into a draft.
- **Ready for review** — The Draft Scorecard is available for Mentor / Reviewer consideration.
- **Returned for revision** — The draft requires further preparation following mentor review.

## Acceptance Criteria

- A completed Interview Session can produce the Draft Scorecard addressed by REQ-0030.
- A draft makes the assessment evidence and rationale addressed by REQ-0031 available to the reviewer.
- The draft produces the applicable bench and Client JD outcomes addressed by REQ-0032 and REQ-0033.

## Features

### Auditable Scorecard Drafting

Turns completed interview evidence into a transparent draft assessment recommendation.

- **REQ-0030** — The platform shall prepare a Draft Scorecard from the completed Interview Session evidence.
- **REQ-0031** — The platform shall show the question, answer evidence, applied rubric rationale, and resulting score for each Draft Scorecard.
- **REQ-0032** — The platform shall produce per-dimension rubric scores and a Tier 1, Tier 2, or Tier 3 recommendation for a bench assessment.
- **REQ-0033** — The platform shall produce go, go-with-coaching, or not-ready guidance, JD-specific gaps, and a targeted refresh plan for a client-JD mock.

## Requirements traceability

| REQ ID | Requirement |
| --- | --- |
| `REQ-0030` | The platform shall prepare a Draft Scorecard from the completed Interview Session evidence. |
| `REQ-0031` | The platform shall show the question, answer evidence, applied rubric rationale, and resulting score for each Draft Scorecard. |
| `REQ-0032` | The platform shall produce per-dimension rubric scores and a Tier 1, Tier 2, or Tier 3 recommendation for a bench assessment. |
| `REQ-0033` | The platform shall produce go, go-with-coaching, or not-ready guidance, JD-specific gaps, and a targeted refresh plan for a client-JD mock. |
