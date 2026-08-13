# Candidate Scorecard and Evidence Access — Module Specification (MOD-12-SPEC)

**Module:** `MOD-12` | **Capability:** `CAP-04` — Assessment Review and Program Insight

## Overview

Gives candidates transparent access to their own released feedback and evidence.

## Business Purpose

Provides actionable and transparent feedback while protecting assessment confidentiality.

## Scope

Allows a Candidate to access their own released scorecard, improvement plan, and evidence-marked recording.

## Business Actors

- `PERSONA-01` — Candidate (bench engineer)

## Business Workflow

After a scorecard is released, the Candidate opens their own outcome, reviews the improvement guidance, and may replay their own evidence-marked Interview Session recording.

## Business Scenarios

### Happy Path

The Candidate views their released scorecard and may replay their own evidence-marked session.

### Alternate Flows

- The Candidate reviews the scorecard without opening the recording.

### Exception Flows

- A Candidate cannot access an unreleased outcome or another candidate’s scorecard or recording evidence.

## Business Rules

- `RULE-0005` — A Candidate may access only their own released scorecard and recording evidence.

## Dependencies

- `MOD-11` — Requires a signed-off released scorecard before candidate access is permitted.

**Consumes:**
- `ENT-06` — Interview Session
- `ENT-07` — Draft Scorecard

**Uses:**
- `JRN-05` — Candidate reviews released scorecard and evidence

**Owns (implements):**
- `FEAT-12` — Candidate Scorecard and Evidence Access

**Uses (features owned by other modules):**
- `FEAT-11` — Mentor Scorecard Review and Release (Mentor Scorecard Review and Release)

## Business State Lifecycle

Unavailable → Released to candidate

- **Unavailable** — The outcome has not been released to the Candidate.
- **Released to candidate** — The Candidate may access their own scorecard and permitted evidence.

## Acceptance Criteria

- A Candidate can view their own released scorecard and improvement plan.
- A Candidate can replay only their own evidence-marked Interview Session after scorecard release.

## Features

### Candidate Scorecard and Evidence Access

Provides released feedback, improvement guidance, and personal evidence access.

- **REQ-0040** — The platform shall allow a Candidate to view their released scorecard and improvement plan.
- **REQ-0041** — The platform shall allow a Candidate to replay their own Interview Session recording with evidence markers after scorecard release.

## Requirements traceability

| REQ ID | Requirement |
| --- | --- |
| `REQ-0040` | The platform shall allow a Candidate to view their released scorecard and improvement plan. |
| `REQ-0041` | The platform shall allow a Candidate to replay their own Interview Session recording with evidence markers after scorecard release. |
