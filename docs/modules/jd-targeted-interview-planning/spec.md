# JD-Targeted Interview Planning — Module Specification (MOD-05-SPEC)

**Module:** `MOD-05` | **Capability:** `CAP-02` — Assessment Content and Planning

## Overview

Composes focused pre-client technical mock plans from client requirements and candidate context.

## Business Purpose

Ensures a pre-client technical mock assesses the client-relevant skills and the candidate’s stated experience.

## Scope

Creates Client JD-targeted Interview Plans from the Client JD Input, Skill Mapping and Coverage Report, Question Bank, and Candidate Profile context.

## Out of Scope

- Behavioral, HR, or culture-fit interview simulation.

## Business Actors

- `PERSONA-04` — Staffing/Sales coordinator

## Business Workflow

After mapping coverage is available, the coordinator creates a targeted plan for a selected candidate. The plan is weighted to the Client JD Input, selects suitable material, includes project-anchored probes, and becomes ready for scheduling.

## Business Scenarios

### Happy Path

A selected candidate receives a prepared Client JD-targeted Interview Plan ready to schedule.

### Alternate Flows

- The plan includes UNCALIBRATED material where a required Client JD skill lacks calibrated coverage.

### Exception Flows

- Planning cannot be completed when the required Client JD mapping or candidate context is unavailable.

## Dependencies

- `MOD-04` — Uses the Client JD Input and Skill Mapping and Coverage Report as the basis for targeted composition.
- `MOD-02` — Uses Candidate Profile context for material selection and project-anchored probes.
- `MOD-03` — Uses maintained Question Bank material when composing the plan.

**Consumes:**
- `ENT-01` — Candidate Profile
- `ENT-02` — Client JD Input
- `ENT-03` — Skill Mapping and Coverage Report
- `ENT-04` — Question Bank

**Produces:**
- `ENT-05` — Interview Plan

**Uses:**
- `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock

**Owns (implements):**
- `FEAT-05` — JD-Targeted Interview Planning

**Uses (features owned by other modules):**
- `FEAT-04` — Client JD Intake and Skill Mapping (Client JD Intake and Skill Mapping)
- `FEAT-02` — Candidate Profile Preparation (Candidate Profile Preparation)
- `FEAT-03` — Question Bank Curation (Question Bank Curation)

## Business State Lifecycle

In preparation → Prepared

- **In preparation** — The targeted composition is being assembled from available assessment context.
- **Prepared** — The Interview Plan is ready to be scheduled.

## Acceptance Criteria

- A Client JD-targeted Interview Plan satisfies the duration and weighting addressed by REQ-0012.
- Plan selection uses the sources addressed by REQ-0013.
- The prepared plan includes the probes addressed by REQ-0014.

## Features

### JD-Targeted Interview Planning

Creates a Client JD-weighted interview plan for selected candidates.

- **REQ-0012** — The platform shall create a 60–75 minute Interview Plan weighted to the Client JD Input.
- **REQ-0013** — The platform shall select Interview Plan questions from the Question Bank using Candidate Profile context and the Skill Mapping and Coverage Report.
- **REQ-0014** — The platform shall include project-anchored probes in a JD-targeted Interview Plan.

## Requirements traceability

| REQ ID | Requirement |
| --- | --- |
| `REQ-0012` | The platform shall create a 60–75 minute Interview Plan weighted to the Client JD Input. |
| `REQ-0013` | The platform shall select Interview Plan questions from the Question Bank using Candidate Profile context and the Skill Mapping and Coverage Report. |
| `REQ-0014` | The platform shall include project-anchored probes in a JD-targeted Interview Plan. |
