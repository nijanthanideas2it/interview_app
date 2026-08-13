# Question Bank Curation — Module Specification (MOD-03-SPEC)

**Module:** `MOD-03` | **Capability:** `CAP-02` — Assessment Content and Planning

## Overview

Maintains calibrated assessment material and reviews material awaiting curation.

## Business Purpose

Keeps technical assessment material current, calibrated, and reusable across interview plans.

## Scope

Maintains the Question Bank and provides curator review of questions awaiting calibration.

## Business Actors

- `PERSONA-05` — Question-bank Curator

## Business Workflow

The Question-bank Curator maintains assessment material. Questions awaiting review are considered by the curator, and calibrated material becomes available for eligible planning.

## Business Scenarios

### Happy Path

The curator maintains calibrated assessment material and makes it available for future plans.

### Alternate Flows

- The curator reviews an UNCALIBRATED question and updates its availability for future use.

### Exception Flows

- Material awaiting curator review is not treated as calibrated assessment material.

## Business Rules

- `RULE-0002` — Questions created for a JD skill that lacks calibrated Question Bank coverage must be marked UNCALIBRATED and submitted for curator review.

## Dependencies

- `MOD-04` — Receives questions identified for curator review when Client JD coverage is absent.

**Consumes:**
- `ENT-03` — Skill Mapping and Coverage Report
- `ENT-04` — Question Bank

**Produces:**
- `ENT-04` — Question Bank

**Uses:**
- `JRN-06` — Question-bank Curator maintains assessment material

**Owns (implements):**
- `FEAT-03` — Question Bank Curation

**Uses (features owned by other modules):**
- `FEAT-01` — Company SSO Role Access (Company SSO Role Access)

## Business State Lifecycle

Calibrated → Awaiting curator review

- **Calibrated** — Assessment material is maintained for eligible use in interview plans.
- **Awaiting curator review** — UNCALIBRATED material requires curator consideration before its calibration status changes.

## Acceptance Criteria

- A Question-bank Curator can maintain the assessment material addressed by REQ-0005.
- Questions queued under REQ-0006 are available for curator review.

## Features

### Question Bank Curation

Keeps reusable technical assessment material calibrated and available.

- **REQ-0005** — The platform shall allow a Question-bank Curator to maintain calibrated questions, probe ladders, answer guidance, wrong-answer traps, and mapping tags.
- **REQ-0006** — The platform shall queue UNCALIBRATED questions for Question-bank Curator review.

## Requirements traceability

| REQ ID | Requirement |
| --- | --- |
| `REQ-0005` | The platform shall allow a Question-bank Curator to maintain calibrated questions, probe ladders, answer guidance, wrong-answer traps, and mapping tags. |
| `REQ-0006` | The platform shall queue UNCALIBRATED questions for Question-bank Curator review. |
