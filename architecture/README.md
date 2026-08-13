# Technical Architecture — interview_app

v1 · **Greenfield**

## Summary

This greenfield architecture is a modular monolith with a React web client and a NestJS Backend API. The web client communicates with the Backend API over HTTPS; the Backend API communicates synchronously with PostgreSQL through a database protocol, with Keycloak through OIDC/OAuth, and with Amazon S3 through an object API. The Backend API serves the assessment workflows and uses the selected application tooling, including Livekit for live-session audio/video evidence capture, Socket.IO for realtime updates, Multer for uploads, AWS SDK for S3, an append-only application audit log, TypeORM and TypeORM Migration, OpenAPI / Swagger, Passport, Zod, OpenTelemetry, and exponential backoff with jitter. The web client uses React with Context API, Formik, React Router, TanStack Query, Tailwind CSS, Vitest, and shadcn/ui. REST / JSON, OpenID Connect, Role-based access control, and Server-side session are the selected policies. All selected choice versions are unspecified.

## Module mapping

- `MOD-01` — Controlled internal entry to role-relevant business workflows.
- `MOD-02` — Maintains the candidate context used to tailor technical assessment planning.
- `MOD-03` — Maintains calibrated assessment material and reviews material awaiting curation.
- `MOD-04` — Turns a client requirement into a mapped coverage assessment for a pre-client mock.
- `MOD-05` — Composes focused pre-client technical mock plans from client requirements and candidate context.
- `MOD-06` — Organises calibrated individual and cohort bench assessments.
- `MOD-07` — Turns a prepared plan into a candidate appointment and manual invitation.
- `MOD-08` — Prepares and orients the candidate before the assessed technical interview.
- `MOD-09` — Conducts a consistent technical mock and preserves complete assessment evidence.
- `MOD-10` — Prepares an evidence-based assessment recommendation for human review.
- `MOD-11` — Keeps human reviewers accountable for released assessment outcomes.
- `MOD-12` — Gives candidates transparent access to their own released feedback and evidence.
- `MOD-13` — Provides operational visibility and readiness-program export capability.

## Constraints

_None recorded._

## Assumptions

_None recorded._

## Unknowns

- Recording retention, purge, encryption, and consent implementation requirements are not specified in the finalized module requirements.
- The candidate identity and session approach beyond internal company SSO is not specified.
- The choice of avatar delivery approach and its latency profile remains unspecified.
- Whether in-editor code execution is in scope is unresolved.
- All selected technology and policy version specifications are unknown.
- Livekit and TypeORM Migration are custom, unverified choices in the supplied blueprint.

## Diagram

![Architecture diagram](diagram.svg)

## Stack

See [stack.md](stack.md) for the exact finalized choices and traceability.

## Provenance

- Analysis run: `509d1289-f5dc-45a4-9bfe-c6da167b7cfb`
- Selection set: `6f4acabf-0419-404e-ae65-a7a5cadbd366` v3
- Catalog: `architecture-choice-catalog-v1` / `13c61660a0aa37dfc0813fbe9fc1ba64e6fc893c2093740c8f7fd08389e82ee4`
