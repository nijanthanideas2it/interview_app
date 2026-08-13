# Live Technical Interview — Module Specification (MOD-09-SPEC)

**Module:** `MOD-09` | **Capability:** `CAP-03` — Interview Delivery

## Overview

Conducts a consistent technical mock and preserves complete assessment evidence.

## Business Purpose

Provides a consistent technical assessment session without requiring a mentor to conduct every mock.

## Scope

Conducts the live plan-led technical mock, supports the shared code-editor activity, and captures the complete assessment evidence.

## Out of Scope

- Behavioral, HR, or culture-fit interview simulation.

## Business Actors

- `PERSONA-01` — Candidate (bench engineer)

## Business Workflow

After pre-flight, the Candidate participates in the live technical interview. The interviewer follows the Interview Plan, probes technical depth respectfully, records the session and its transcript, captures assessment and integrity evidence, and concludes the session for scorecard drafting.

## Business Scenarios

### Happy Path

The Candidate completes a live technical mock and the completed session contains assessment evidence.

### Alternate Flows

- The session continues with the available audio-only fallback or uses a repeated question as recorded during pre-flight and interview participation.

### Exception Flows

- A session ended before completion is Abandoned for business follow-up.

## Dependencies

- `MOD-08` — Requires a candidate who has completed the pre-interview readiness and orientation flow.
- `MOD-05` — Uses the prepared targeted Interview Plan when the session is a client-JD mock.
- `MOD-06` — Uses the prepared bench-assessment Interview Plan when the session belongs to an Assessment Wave.

**Consumes:**
- `ENT-05` — Interview Plan
- `ENT-06` — Interview Session

**Produces:**
- `ENT-06` — Interview Session

**Uses:**
- `JRN-03` — Candidate completes a technical mock interview

**Owns (implements):**
- `FEAT-09` — Live Technical Interview

**Uses (features owned by other modules):**
- `FEAT-08` — Candidate Pre-flight and Practice (Candidate Pre-flight and Practice)
- `FEAT-05` — JD-Targeted Interview Planning (JD-Targeted Interview Planning)
- `FEAT-06` — Bench Assessment Wave Planning (Bench Assessment Wave Planning)

## Business State Lifecycle

In progress → Completed → Abandoned

- **In progress** — The Candidate is participating in the technical mock.
- **Completed** — The session has concluded with evidence available for assessment.
- **Abandoned** — The session did not complete and needs business follow-up.

## Acceptance Criteria

- A completed Interview Session delivers the live technical mock addressed by REQ-0025.
- The session provides the activity and interviewer conduct addressed by REQ-0026 and REQ-0027.
- Every session preserves the recording, transcript, and evidence addressed by REQ-0028 and REQ-0029.

## Features

### Live Technical Interview

Runs the plan-led live technical mock and captures its evidence.

- **REQ-0025** — The platform shall conduct a 45–75 minute live technical mock interview using an animated AI interviewer with candidate audio and video.
- **REQ-0026** — The platform shall provide a shared code-editor pane during the Interview Session.
- **REQ-0027** — The platform shall maintain a professional, firm, respectful interviewer tone and avoid sarcasm.
- **REQ-0028** — The platform shall record and transcribe every Interview Session.
- **REQ-0029** — The platform shall capture what was asked, what was answered, topic depth reached, and integrity-related signals for each Interview Session.

## Requirements traceability

| REQ ID | Requirement |
| --- | --- |
| `REQ-0025` | The platform shall conduct a 45–75 minute live technical mock interview using an animated AI interviewer with candidate audio and video. |
| `REQ-0026` | The platform shall provide a shared code-editor pane during the Interview Session. |
| `REQ-0027` | The platform shall maintain a professional, firm, respectful interviewer tone and avoid sarcasm. |
| `REQ-0028` | The platform shall record and transcribe every Interview Session. |
| `REQ-0029` | The platform shall capture what was asked, what was answered, topic depth reached, and integrity-related signals for each Interview Session. |
