# Bench Assessment Wave Planning — Module Specification (MOD-06-SPEC)

**Module:** `MOD-06` | **Capability:** `CAP-02` — Assessment Content and Planning

## Overview

Organises calibrated individual and cohort bench assessments.

## Business Purpose

Allows the program to operate consistent technical bench assessments at individual and cohort scale.

## Scope

Creates individual or cohort Assessment Waves and prepares bench-assessment Interview Plans calibrated to the existing program framework.

## Out of Scope

- Replacing the existing certification gate.

## Business Actors

- `PERSONA-03` — Program owner

## Business Workflow

The Program owner selects the assessment participants, stack, and band, creates an Assessment Wave, confirms the generated plans, and passes prepared plans to scheduling. Weekly-mock plans apply the required rotation.

## Business Scenarios

### Happy Path

An Assessment Wave with prepared bench-assessment plans is ready for scheduling.

### Alternate Flows

- A weekly mock is prepared with the applicable question rotation.

### Exception Flows

- A bench-assessment plan cannot be prepared until the required matrix and dimension coverage is satisfied.

## Business Rules

- `RULE-0004` — A certification-gate mock supported by the platform still requires distinct humans to review and sign distinct interview sessions.

## Dependencies

- `MOD-02` — Uses Candidate Profile self-ratings for bench-assessment planning.
- `MOD-03` — Uses maintained assessment material to compose calibrated plans.
- `MOD-07` — Passes prepared plans for candidate appointments.

**Consumes:**
- `ENT-01` — Candidate Profile
- `ENT-04` — Question Bank
- `ENT-09` — Assessment Wave

**Produces:**
- `ENT-05` — Interview Plan
- `ENT-09` — Assessment Wave

**Uses:**
- `JRN-02` — Program owner initiates a bench assessment wave

**Owns (implements):**
- `FEAT-06` — Bench Assessment Wave Planning

**Uses (features owned by other modules):**
- `FEAT-02` — Candidate Profile Preparation (Candidate Profile Preparation)
- `FEAT-03` — Question Bank Curation (Question Bank Curation)

## Business State Lifecycle

Created → Planned → Underway

- **Created** — The Assessment Wave has selected participants, stack, and band.
- **Planned** — The wave has prepared assessment plans.
- **Underway** — The wave’s scheduled bench-assessment sessions are in progress.

## Acceptance Criteria

- A Program owner can create an individual or cohort Assessment Wave as addressed by REQ-0015.
- Bench-assessment plans use the context addressed by REQ-0016 and satisfy the coverage addressed by REQ-0017.
- Weekly-mock plans apply the duration and rotation addressed by REQ-0018.

## Features

### Bench Assessment Wave Planning

Creates Assessment Waves and their bench-assessment plans.

- **REQ-0015** — The platform shall allow a Program owner to create an individual or cohort Assessment Wave for a selected stack and band.
- **REQ-0016** — The platform shall create a bench-assessment Interview Plan from Skill Depth Matrix self-ratings and band expectations.
- **REQ-0017** — The platform shall require coverage of every Skill Depth Matrix item self-rated 3–4 and expected coverage across all six dimensions in a bench-assessment Interview Plan.
- **REQ-0018** — The platform shall support a 40-minute weekly-mock mode with question rotation that prevents a Candidate from seeing the same question twice.

## Requirements traceability

| REQ ID | Requirement |
| --- | --- |
| `REQ-0015` | The platform shall allow a Program owner to create an individual or cohort Assessment Wave for a selected stack and band. |
| `REQ-0016` | The platform shall create a bench-assessment Interview Plan from Skill Depth Matrix self-ratings and band expectations. |
| `REQ-0017` | The platform shall require coverage of every Skill Depth Matrix item self-rated 3–4 and expected coverage across all six dimensions in a bench-assessment Interview Plan. |
| `REQ-0018` | The platform shall support a 40-minute weekly-mock mode with question rotation that prevents a Candidate from seeing the same question twice. |
