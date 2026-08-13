# Client JD Intake and Skill Mapping — Module Specification (MOD-04-SPEC)

**Module:** `MOD-04` | **Capability:** `CAP-02` — Assessment Content and Planning

## Overview

Turns a client requirement into a mapped coverage assessment for a pre-client mock.

## Business Purpose

Provides an assessment-ready basis for a targeted pre-client mock and identifies material needing curator attention.

## Scope

Captures a Client JD Input, identifies its assessment-relevant context, maps it to the existing assessment framework, and identifies coverage gaps.

## Out of Scope

- Hiring or applicant-tracking functionality.

## Business Actors

- `PERSONA-04` — Staffing/Sales coordinator
- `PERSONA-05` — Question-bank Curator

## Business Workflow

The Staffing/Sales coordinator submits a Client JD Input. The module prepares the Skill Mapping and Coverage Report, identifies uncovered skills, marks generated uncovered-skill questions UNCALIBRATED, and makes the outcome available for planning and curation.

## Business Scenarios

### Happy Path

A Client JD Input produces a Skill Mapping and Coverage Report with calibrated coverage available for targeted planning.

### Alternate Flows

- Uncovered skills result in UNCALIBRATED questions being made available for curator review.

### Exception Flows

- A Client JD Input that cannot provide the needed assessment context cannot proceed as a targeted planning basis.

## Business Rules

- `RULE-0002` — Questions created for a JD skill that lacks calibrated Question Bank coverage must be marked UNCALIBRATED and submitted for curator review.

## Dependencies

- `MOD-03` — Uses maintained Question Bank coverage and sends UNCALIBRATED material for curator review.
- `MOD-02` — Uses candidate context when the resulting targeted plan is prepared.

**Consumes:**
- `ENT-01` — Candidate Profile
- `ENT-02` — Client JD Input
- `ENT-04` — Question Bank

**Produces:**
- `ENT-03` — Skill Mapping and Coverage Report
- `ENT-04` — Question Bank

**Uses:**
- `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock
- `JRN-06` — Question-bank Curator maintains assessment material

**Owns (implements):**
- `FEAT-04` — Client JD Intake and Skill Mapping

**Uses (features owned by other modules):**
- `FEAT-02` — Candidate Profile Preparation (Candidate Profile Preparation)
- `FEAT-03` — Question Bank Curation (Question Bank Curation)

## Business State Lifecycle

Submitted → Mapped → Coverage gap identified

- **Submitted** — A Client JD Input is available for assessment mapping.
- **Mapped** — The Client JD Input has an assessment mapping and coverage outcome.
- **Coverage gap identified** — One or more required skills lack calibrated Question Bank coverage.

## Acceptance Criteria

- A coordinator can submit each Client JD Input form addressed by REQ-0007.
- The resulting mapping identifies the information and coverage outcomes addressed by REQ-0008 through REQ-0010.
- Questions generated for uncovered skills are marked and handled as required by REQ-0011.

## Features

### Client JD Intake and Skill Mapping

Captures a client requirement and prepares its assessment mapping and coverage view.

- **REQ-0007** — The platform shall allow a Staffing/Sales coordinator to submit a Client JD Input in document, text, or client-email form.
- **REQ-0008** — The platform shall identify required skills, nice-to-haves, seniority signals, domain context, and stated interview format from a Client JD Input.
- **REQ-0009** — The platform shall map identified Client JD skills to Skill Depth Matrix items and rubric dimensions.
- **REQ-0010** — The platform shall identify Client JD skills without calibrated Question Bank coverage.
- **REQ-0011** — The platform shall mark generated questions for uncovered Client JD skills as UNCALIBRATED.

## Requirements traceability

| REQ ID | Requirement |
| --- | --- |
| `REQ-0007` | The platform shall allow a Staffing/Sales coordinator to submit a Client JD Input in document, text, or client-email form. |
| `REQ-0008` | The platform shall identify required skills, nice-to-haves, seniority signals, domain context, and stated interview format from a Client JD Input. |
| `REQ-0009` | The platform shall map identified Client JD skills to Skill Depth Matrix items and rubric dimensions. |
| `REQ-0010` | The platform shall identify Client JD skills without calibrated Question Bank coverage. |
| `REQ-0011` | The platform shall mark generated questions for uncovered Client JD skills as UNCALIBRATED. |
