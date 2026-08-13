# Interview Scheduling and Manual Invitation — Module Specification (MOD-07-SPEC)

**Module:** `MOD-07` | **Capability:** `CAP-02` — Assessment Content and Planning

## Overview

Turns a prepared plan into a candidate appointment and manual invitation.

## Business Purpose

Moves prepared assessment work into an agreed candidate appointment while retaining the established manual invitation process.

## Scope

Schedules an Interview Session from a Prepared Interview Plan and provides its link for coordinator-led manual delivery.

## Out of Scope

- Platform-managed candidate invitations or notification delivery. _(new — routes to change management)_

## Business Actors

- `PERSONA-03` — Program owner
- `PERSONA-04` — Staffing/Sales coordinator

## Business Workflow

An authorised organiser selects an appointment for a Prepared Interview Plan. The module creates the scheduled Interview Session and provides its link to the Staffing/Sales coordinator for manual delivery to the Candidate.

## Business Scenarios

### Happy Path

A Prepared Interview Plan becomes a Scheduled Interview Session and the coordinator receives its link.

### Alternate Flows

- A planned session is scheduled for an individual candidate or as part of an Assessment Wave.

### Exception Flows

- A session cannot be scheduled from an Interview Plan that is not prepared.

## Dependencies

- `MOD-05` — Schedules prepared Client JD-targeted Interview Plans.
- `MOD-06` — Schedules prepared bench-assessment Interview Plans from Assessment Waves.

**Consumes:**
- `ENT-05` — Interview Plan
- `ENT-09` — Assessment Wave

**Produces:**
- `ENT-06` — Interview Session

**Uses:**
- `JRN-01` — Staffing/Sales coordinator prepares a client-JD mock
- `JRN-02` — Program owner initiates a bench assessment wave

**Owns (implements):**
- `FEAT-07` — Interview Scheduling and Manual Invitation

**Uses (features owned by other modules):**
- `FEAT-05` — JD-Targeted Interview Planning (JD-Targeted Interview Planning)
- `FEAT-06` — Bench Assessment Wave Planning (Bench Assessment Wave Planning)

## Business State Lifecycle

Prepared for scheduling → Scheduled

- **Prepared for scheduling** — The Interview Plan is eligible for an appointment.
- **Scheduled** — An Interview Session appointment and link exist for the plan.

## Acceptance Criteria

- An authorised organiser can schedule an Interview Session only from a Prepared Interview Plan.
- The Staffing/Sales coordinator receives the scheduled-session link for manual candidate delivery.

## Features

### Interview Scheduling and Manual Invitation

Schedules a prepared assessment and supplies the coordinator with its invitation link.

- **REQ-0019** — The platform shall allow an authorized organizer to schedule an Interview Session from a Prepared Interview Plan.
- **REQ-0020** — The platform shall provide the scheduled-session link to the Staffing/Sales coordinator for manual delivery to the Candidate.

## Requirements traceability

| REQ ID | Requirement |
| --- | --- |
| `REQ-0019` | The platform shall allow an authorized organizer to schedule an Interview Session from a Prepared Interview Plan. |
| `REQ-0020` | The platform shall provide the scheduled-session link to the Staffing/Sales coordinator for manual delivery to the Candidate. |
