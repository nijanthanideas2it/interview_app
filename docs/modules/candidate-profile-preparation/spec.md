# Candidate Profile Preparation — Module Specification (MOD-02-SPEC)

**Module:** `MOD-02` | **Capability:** `CAP-01` — Access and Candidate Readiness

## Overview

Maintains the candidate context used to tailor technical assessment planning.

## Business Purpose

Enables plans and probes to reflect the candidate’s stated experience and capability context.

## Scope

Maintains Candidate Profile information and makes its assessment-relevant context available for interview planning.

## Business Actors

- `PERSONA-01` — Candidate (bench engineer)
- `PERSONA-03` — Program owner
- `PERSONA-04` — Staffing/Sales coordinator

## Business Workflow

An authorised organiser prepares or confirms the Candidate Profile. Planning modules use the available context to select assessment material and define project-anchored probes.

## Business Scenarios

### Happy Path

A Candidate Profile is prepared and used when an interview plan is composed.

### Alternate Flows

- An existing Candidate Profile is updated before a subsequent plan is prepared.

### Exception Flows

- A plan cannot use missing candidate context where that context is required for its purpose.

## Dependencies

**Consumes:**
- `ENT-01` — Candidate Profile

**Produces:**
- `ENT-01` — Candidate Profile

**Uses:**
- `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock
- `JRN-02` — Program owner initiates a bench assessment wave

**Owns (implements):**
- `FEAT-02` — Candidate Profile Preparation

## Business State Lifecycle

Prepared → Updated

- **Prepared** — The Candidate Profile contains context available for assessment planning.
- **Updated** — The Candidate Profile has been revised for future planning.

## Acceptance Criteria

- A Candidate Profile is available with the context required by REQ-0003.
- Interview planning can use Candidate Profile context for project-anchored probes.

## Features

### Candidate Profile Preparation

Prepares candidate context for assessment selection and probing.

- **REQ-0003** — The platform shall maintain each Candidate Profile with resume-based claims, role context, and Skill Depth Matrix self-ratings.
- **REQ-0004** — The platform shall use Candidate Profile claims as targets for project-anchored interview probes.

## Requirements traceability

| REQ ID | Requirement |
| --- | --- |
| `REQ-0003` | The platform shall maintain each Candidate Profile with resume-based claims, role context, and Skill Depth Matrix self-ratings. |
| `REQ-0004` | The platform shall use Candidate Profile claims as targets for project-anchored interview probes. |
