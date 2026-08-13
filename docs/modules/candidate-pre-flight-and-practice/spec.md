# Candidate Pre-flight and Practice — Module Specification (MOD-08-SPEC)

**Module:** `MOD-08` | **Capability:** `CAP-01` — Access and Candidate Readiness

## Overview

Prepares and orients the candidate before the assessed technical interview.

## Business Purpose

Reduces avoidable session impairment and candidate anxiety while setting clear expectations for the technical mock.

## Scope

Guides a Candidate through readiness checks, an unscored practice question, interview-format orientation, and available accessibility variations before the live interview.

## Business Actors

- `PERSONA-01` — Candidate (bench engineer)

## Business Workflow

The Candidate opens a scheduled session, completes readiness checks and the unscored practice, receives the interview-format explanation, uses any needed accessibility variation, and proceeds to the live interview.

## Business Scenarios

### Happy Path

The Candidate completes pre-flight and practice and proceeds to the live technical interview.

### Alternate Flows

- The Candidate uses captions, requests a repeated question, or continues in audio-only mode for degraded bandwidth.

### Exception Flows

- The Candidate cannot proceed normally when required readiness conditions remain unresolved.

## Dependencies

- `MOD-07` — Requires a Scheduled Interview Session for the candidate to enter pre-flight.

**Consumes:**
- `ENT-06` — Interview Session

**Produces:**
- `ENT-06` — Interview Session

**Uses:**
- `JRN-03` — Candidate completes a technical mock interview

**Owns (implements):**
- `FEAT-08` — Candidate Pre-flight and Practice

**Uses (features owned by other modules):**
- `FEAT-07` — Interview Scheduling and Manual Invitation (Interview Scheduling and Manual Invitation)

## Business State Lifecycle

Awaiting pre-flight → Ready for interview

- **Awaiting pre-flight** — The scheduled session is awaiting candidate readiness and orientation.
- **Ready for interview** — The candidate has completed the pre-interview preparation flow.

## Acceptance Criteria

- The Candidate is guided through the checks addressed by REQ-0021.
- The practice question is available and remains unscored.
- The Candidate receives the format explanation and accessibility options addressed by REQ-0023 and REQ-0024.

## Features

### Candidate Pre-flight and Practice

Checks candidate readiness, provides unscored practice, and explains the interview format.

- **REQ-0021** — The platform shall guide a Candidate through microphone, camera, network, and browser pre-flight checks.
- **REQ-0022** — The platform shall provide a two-minute practice question that is never scored.
- **REQ-0023** — The platform shall explain that deeper probing is part of the interview format.
- **REQ-0024** — The platform shall provide captions, question repeat on request, and an audio-only fallback for degraded bandwidth.

## Requirements traceability

| REQ ID | Requirement |
| --- | --- |
| `REQ-0021` | The platform shall guide a Candidate through microphone, camera, network, and browser pre-flight checks. |
| `REQ-0022` | The platform shall provide a two-minute practice question that is never scored. |
| `REQ-0023` | The platform shall explain that deeper probing is part of the interview format. |
| `REQ-0024` | The platform shall provide captions, question repeat on request, and an audio-only fallback for degraded bandwidth. |
