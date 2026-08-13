# Company SSO Role Access — Module Specification (MOD-01-SPEC)

**Module:** `MOD-01` | **Capability:** `CAP-01` — Access and Candidate Readiness

## Overview

Controlled internal entry to role-relevant business workflows.

## Business Purpose

Protects assessment information and ensures each internal role can perform its assigned work.

## Scope

Provides controlled internal access and presents each business actor with the workflows and information relevant to their role.

## Out of Scope

- External candidates.

## Business Actors

- `PERSONA-02` — Mentor / Reviewer
- `PERSONA-03` — Program owner
- `PERSONA-04` — Staffing/Sales coordinator
- `PERSONA-05` — Question-bank Curator

## Business Workflow

An internal user enters the platform, is recognised in their business role, and proceeds to the role-relevant workflow.

## Business Scenarios

### Happy Path

An internal user enters and accesses the business workflow appropriate to their role.

### Alternate Flows

- A user performs more than one authorised business role and accesses the relevant workflow for the active role.

### Exception Flows

- A user without an authorised internal role cannot proceed to assessment information or workflows.

## Dependencies

**Owns (implements):**
- `FEAT-01` — Company SSO Role Access

## Business State Lifecycle

Unauthorised → Role-authorised

- **Unauthorised** — The user has not been recognised for an internal business role.
- **Role-authorised** — The user may use the business capabilities relevant to their role.

## Acceptance Criteria

- An authorised internal user can access the business capabilities relevant to their role.
- A user is not shown assessment information outside their role-relevant workflow.

## Features

### Company SSO Role Access

Controls internal participation and role-relevant access.

- **REQ-0001** — The platform shall provide internal users access through company SSO with roles.
- **REQ-0002** — The platform shall present each role only the business capabilities and information relevant to its workflow.

## Requirements traceability

| REQ ID | Requirement |
| --- | --- |
| `REQ-0001` | The platform shall provide internal users access through company SSO with roles. |
| `REQ-0002` | The platform shall present each role only the business capabilities and information relevant to its workflow. |
