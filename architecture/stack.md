# Architecture Stack — interview_app

Finalized architecture v1.

## Foundation stack

### Backend API — NestJS

Structured Node.js API runtime.

#### Feature tools

- **Append-only application audit log** — Immutable actor/action audit records.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 3 modules · 3 features · 5 requirements</summary>

- **Modules:** `MOD-09` · `MOD-10` · `MOD-11`
- **Features:** `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release`
- **Requirements:** `REQ-0029` · `REQ-0030` · `REQ-0031` · `REQ-0036` · `REQ-0037`

</details>

- **Multer** — Node.js multipart upload parsing.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 1 module · 1 feature · 1 requirement</summary>

- **Modules:** `MOD-04`
- **Features:** `MOD-04:client-jd-intake-and-skill-mapping`
- **Requirements:** `REQ-0007`

</details>

- **Livekit** — Capture session audio and video and produce evidence used for assessment. · custom/unverified
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 1 module · 1 feature · 3 requirements</summary>

- **Modules:** `MOD-09`
- **Features:** `MOD-09:live-technical-interview`
- **Requirements:** `REQ-0025` · `REQ-0028` · `REQ-0029`

</details>

- **Socket.IO** — Bidirectional realtime updates in Node.js.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 1 module · 1 feature · 2 requirements</summary>

- **Modules:** `MOD-09`
- **Features:** `MOD-09:live-technical-interview`
- **Requirements:** `REQ-0025` · `REQ-0026`

</details>

#### Supporting setup

- **OpenAPI / Swagger** — Machine-readable API contract and explorer.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 12 modules · 12 features · 20 requirements</summary>

- **Modules:** `MOD-01` · `MOD-02` · `MOD-03` · `MOD-04` · `MOD-05` · `MOD-06` · `MOD-07` · `MOD-09` · `MOD-10` · `MOD-11` · `MOD-12` · `MOD-13`
- **Features:** `MOD-01:company-sso-role-access` · `MOD-02:candidate-profile-preparation` · `MOD-03:question-bank-curation` · `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation` · `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-12:candidate-scorecard-and-evidence-access` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0001` · `REQ-0003` · `REQ-0005` · `REQ-0007` · `REQ-0008` · `REQ-0012` · `REQ-0015` · `REQ-0019` · `REQ-0025` · `REQ-0026` · `REQ-0028` · `REQ-0029` · `REQ-0030` · `REQ-0031` · `REQ-0034` · `REQ-0036` · `REQ-0037` · `REQ-0040` · `REQ-0041` · `REQ-0042`

</details>

- **Passport** — Node.js authentication adapter.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 1 module · 1 feature · 1 requirement</summary>

- **Modules:** `MOD-01`
- **Features:** `MOD-01:company-sso-role-access`
- **Requirements:** `REQ-0001`

</details>

- **TypeORM** — Decorator-based Node.js ORM.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 9 modules · 9 features · 9 requirements</summary>

- **Modules:** `MOD-02` · `MOD-03` · `MOD-05` · `MOD-06` · `MOD-07` · `MOD-09` · `MOD-10` · `MOD-11` · `MOD-13`
- **Features:** `MOD-02:candidate-profile-preparation` · `MOD-03:question-bank-curation` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation` · `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0003` · `REQ-0005` · `REQ-0012` · `REQ-0015` · `REQ-0019` · `REQ-0029` · `REQ-0030` · `REQ-0036` · `REQ-0042`

</details>

- **TypeORM Migration** — Evolve the persisted records that support assessment workflows. · custom/unverified
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 9 modules · 9 features · 9 requirements</summary>

- **Modules:** `MOD-02` · `MOD-03` · `MOD-05` · `MOD-06` · `MOD-07` · `MOD-09` · `MOD-10` · `MOD-11` · `MOD-13`
- **Features:** `MOD-02:candidate-profile-preparation` · `MOD-03:question-bank-curation` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation` · `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0003` · `REQ-0005` · `REQ-0012` · `REQ-0015` · `REQ-0019` · `REQ-0029` · `REQ-0030` · `REQ-0036` · `REQ-0042`

</details>

- **OpenTelemetry** — Portable traces, metrics, and logs instrumentation.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 1 module · 1 feature · 1 requirement</summary>

- **Modules:** `MOD-13`
- **Features:** `MOD-13:program-oversight`
- **Requirements:** `REQ-0042`

</details>

- **Exponential backoff with jitter** — Bounded retries for transient failures.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 12 modules · 12 features · 20 requirements</summary>

- **Modules:** `MOD-01` · `MOD-02` · `MOD-03` · `MOD-04` · `MOD-05` · `MOD-06` · `MOD-07` · `MOD-09` · `MOD-10` · `MOD-11` · `MOD-12` · `MOD-13`
- **Features:** `MOD-01:company-sso-role-access` · `MOD-02:candidate-profile-preparation` · `MOD-03:question-bank-curation` · `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation` · `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-12:candidate-scorecard-and-evidence-access` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0001` · `REQ-0003` · `REQ-0005` · `REQ-0007` · `REQ-0008` · `REQ-0012` · `REQ-0015` · `REQ-0019` · `REQ-0025` · `REQ-0026` · `REQ-0028` · `REQ-0029` · `REQ-0030` · `REQ-0031` · `REQ-0034` · `REQ-0036` · `REQ-0037` · `REQ-0040` · `REQ-0041` · `REQ-0042`

</details>

- **Zod** — TypeScript runtime schema validation.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 4 modules · 4 features · 4 requirements</summary>

- **Modules:** `MOD-04` · `MOD-05` · `MOD-06` · `MOD-11`
- **Features:** `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-11:mentor-scorecard-review-and-release`
- **Requirements:** `REQ-0008` · `REQ-0012` · `REQ-0017` · `REQ-0037`

</details>


<details>
<summary>Traceability · 6 modules · 6 features · 6 requirements</summary>

- **Modules:** `MOD-01` · `MOD-04` · `MOD-09` · `MOD-10` · `MOD-11` · `MOD-13`
- **Features:** `MOD-01:company-sso-role-access` · `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0001` · `REQ-0008` · `REQ-0025` · `REQ-0030` · `REQ-0034` · `REQ-0042`

</details>

### Database — PostgreSQL

Relational transactional data store.


<details>
<summary>Traceability · 9 modules · 9 features · 9 requirements</summary>

- **Modules:** `MOD-02` · `MOD-03` · `MOD-05` · `MOD-06` · `MOD-07` · `MOD-09` · `MOD-10` · `MOD-11` · `MOD-13`
- **Features:** `MOD-02:candidate-profile-preparation` · `MOD-03:question-bank-curation` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation` · `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0003` · `REQ-0005` · `REQ-0012` · `REQ-0015` · `REQ-0019` · `REQ-0028` · `REQ-0030` · `REQ-0036` · `REQ-0042`

</details>

### Identity — Keycloak

Self-hosted standards-based identity.


<details>
<summary>Traceability · 2 modules · 2 features · 3 requirements</summary>

- **Modules:** `MOD-01` · `MOD-12`
- **Features:** `MOD-01:company-sso-role-access` · `MOD-12:candidate-scorecard-and-evidence-access`
- **Requirements:** `REQ-0001` · `REQ-0040` · `REQ-0041`

</details>

### Object storage — Amazon S3

Durable object storage.

#### Feature tools

- **AWS SDK for S3** — Application adapter for Amazon S3.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 2 modules · 2 features · 2 requirements</summary>

- **Modules:** `MOD-09` · `MOD-12`
- **Features:** `MOD-09:live-technical-interview` · `MOD-12:candidate-scorecard-and-evidence-access`
- **Requirements:** `REQ-0028` · `REQ-0041`

</details>


<details>
<summary>Traceability · 3 modules · 3 features · 3 requirements</summary>

- **Modules:** `MOD-04` · `MOD-09` · `MOD-12`
- **Features:** `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-09:live-technical-interview` · `MOD-12:candidate-scorecard-and-evidence-access`
- **Requirements:** `REQ-0007` · `REQ-0028` · `REQ-0041`

</details>

### Web client — React

Component-based browser client.

#### Supporting setup

- **Context API** — Small shared client state.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 2 modules · 2 features · 3 requirements</summary>

- **Modules:** `MOD-08` · `MOD-09`
- **Features:** `MOD-08:candidate-pre-flight-and-practice` · `MOD-09:live-technical-interview`
- **Requirements:** `REQ-0021` · `REQ-0025` · `REQ-0026`

</details>

- **Formik** — React form state and submission.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 6 modules · 6 features · 6 requirements</summary>

- **Modules:** `MOD-02` · `MOD-03` · `MOD-04` · `MOD-05` · `MOD-06` · `MOD-07`
- **Features:** `MOD-02:candidate-profile-preparation` · `MOD-03:question-bank-curation` · `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation`
- **Requirements:** `REQ-0003` · `REQ-0005` · `REQ-0007` · `REQ-0012` · `REQ-0015` · `REQ-0019`

</details>

- **React Router** — Browser route composition.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 10 modules · 10 features · 10 requirements</summary>

- **Modules:** `MOD-01` · `MOD-04` · `MOD-05` · `MOD-06` · `MOD-07` · `MOD-08` · `MOD-09` · `MOD-11` · `MOD-12` · `MOD-13`
- **Features:** `MOD-01:company-sso-role-access` · `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation` · `MOD-08:candidate-pre-flight-and-practice` · `MOD-09:live-technical-interview` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-12:candidate-scorecard-and-evidence-access` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0001` · `REQ-0007` · `REQ-0012` · `REQ-0015` · `REQ-0019` · `REQ-0021` · `REQ-0025` · `REQ-0034` · `REQ-0040` · `REQ-0042`

</details>

- **TanStack Query** — Client cache for remote server state.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 9 modules · 9 features · 9 requirements</summary>

- **Modules:** `MOD-02` · `MOD-03` · `MOD-05` · `MOD-06` · `MOD-07` · `MOD-09` · `MOD-10` · `MOD-11` · `MOD-13`
- **Features:** `MOD-02:candidate-profile-preparation` · `MOD-03:question-bank-curation` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation` · `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0003` · `REQ-0005` · `REQ-0012` · `REQ-0015` · `REQ-0019` · `REQ-0028` · `REQ-0030` · `REQ-0034` · `REQ-0042`

</details>

- **Tailwind CSS** — Utility-first web styling.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 12 modules · 12 features · 20 requirements</summary>

- **Modules:** `MOD-01` · `MOD-02` · `MOD-03` · `MOD-04` · `MOD-05` · `MOD-06` · `MOD-07` · `MOD-09` · `MOD-10` · `MOD-11` · `MOD-12` · `MOD-13`
- **Features:** `MOD-01:company-sso-role-access` · `MOD-02:candidate-profile-preparation` · `MOD-03:question-bank-curation` · `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation` · `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-12:candidate-scorecard-and-evidence-access` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0001` · `REQ-0003` · `REQ-0005` · `REQ-0007` · `REQ-0008` · `REQ-0012` · `REQ-0015` · `REQ-0019` · `REQ-0025` · `REQ-0026` · `REQ-0028` · `REQ-0029` · `REQ-0030` · `REQ-0031` · `REQ-0034` · `REQ-0036` · `REQ-0037` · `REQ-0040` · `REQ-0041` · `REQ-0042`

</details>

- **Vitest** — JavaScript unit and component tests.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 12 modules · 12 features · 20 requirements</summary>

- **Modules:** `MOD-01` · `MOD-02` · `MOD-03` · `MOD-04` · `MOD-05` · `MOD-06` · `MOD-07` · `MOD-09` · `MOD-10` · `MOD-11` · `MOD-12` · `MOD-13`
- **Features:** `MOD-01:company-sso-role-access` · `MOD-02:candidate-profile-preparation` · `MOD-03:question-bank-curation` · `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation` · `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-12:candidate-scorecard-and-evidence-access` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0001` · `REQ-0003` · `REQ-0005` · `REQ-0007` · `REQ-0008` · `REQ-0012` · `REQ-0015` · `REQ-0019` · `REQ-0025` · `REQ-0026` · `REQ-0028` · `REQ-0029` · `REQ-0030` · `REQ-0031` · `REQ-0034` · `REQ-0036` · `REQ-0037` · `REQ-0040` · `REQ-0041` · `REQ-0042`

</details>

- **shadcn/ui** — Composable React UI primitives.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 12 modules · 12 features · 20 requirements</summary>

- **Modules:** `MOD-01` · `MOD-02` · `MOD-03` · `MOD-04` · `MOD-05` · `MOD-06` · `MOD-07` · `MOD-09` · `MOD-10` · `MOD-11` · `MOD-12` · `MOD-13`
- **Features:** `MOD-01:company-sso-role-access` · `MOD-02:candidate-profile-preparation` · `MOD-03:question-bank-curation` · `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation` · `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-12:candidate-scorecard-and-evidence-access` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0001` · `REQ-0003` · `REQ-0005` · `REQ-0007` · `REQ-0008` · `REQ-0012` · `REQ-0015` · `REQ-0019` · `REQ-0025` · `REQ-0026` · `REQ-0028` · `REQ-0029` · `REQ-0030` · `REQ-0031` · `REQ-0034` · `REQ-0036` · `REQ-0037` · `REQ-0040` · `REQ-0041` · `REQ-0042`

</details>


<details>
<summary>Traceability · 5 modules · 5 features · 5 requirements</summary>

- **Modules:** `MOD-01` · `MOD-04` · `MOD-09` · `MOD-11` · `MOD-12`
- **Features:** `MOD-01:company-sso-role-access` · `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-09:live-technical-interview` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-12:candidate-scorecard-and-evidence-access`
- **Requirements:** `REQ-0001` · `REQ-0007` · `REQ-0025` · `REQ-0034` · `REQ-0040`

</details>

## Cross-cutting approaches

- **REST / JSON** — Resource-oriented HTTP APIs.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 12 modules · 12 features · 20 requirements</summary>

- **Modules:** `MOD-01` · `MOD-02` · `MOD-03` · `MOD-04` · `MOD-05` · `MOD-06` · `MOD-07` · `MOD-09` · `MOD-10` · `MOD-11` · `MOD-12` · `MOD-13`
- **Features:** `MOD-01:company-sso-role-access` · `MOD-02:candidate-profile-preparation` · `MOD-03:question-bank-curation` · `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation` · `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-12:candidate-scorecard-and-evidence-access` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0001` · `REQ-0003` · `REQ-0005` · `REQ-0007` · `REQ-0008` · `REQ-0012` · `REQ-0015` · `REQ-0019` · `REQ-0025` · `REQ-0026` · `REQ-0028` · `REQ-0029` · `REQ-0030` · `REQ-0031` · `REQ-0034` · `REQ-0036` · `REQ-0037` · `REQ-0040` · `REQ-0041` · `REQ-0042`

</details>

- **OpenID Connect** — Standards-based delegated authentication.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 1 module · 1 feature · 1 requirement</summary>

- **Modules:** `MOD-01`
- **Features:** `MOD-01:company-sso-role-access`
- **Requirements:** `REQ-0001`

</details>

- **Role-based access control** — Permissions grouped into roles.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 3 modules · 3 features · 4 requirements</summary>

- **Modules:** `MOD-01` · `MOD-11` · `MOD-12`
- **Features:** `MOD-01:company-sso-role-access` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-12:candidate-scorecard-and-evidence-access`
- **Requirements:** `REQ-0002` · `REQ-0034` · `REQ-0040` · `REQ-0041`

</details>

- **Modular monolith** — One deployable with explicit module boundaries.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 12 modules · 12 features · 20 requirements</summary>

- **Modules:** `MOD-01` · `MOD-02` · `MOD-03` · `MOD-04` · `MOD-05` · `MOD-06` · `MOD-07` · `MOD-09` · `MOD-10` · `MOD-11` · `MOD-12` · `MOD-13`
- **Features:** `MOD-01:company-sso-role-access` · `MOD-02:candidate-profile-preparation` · `MOD-03:question-bank-curation` · `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation` · `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-12:candidate-scorecard-and-evidence-access` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0001` · `REQ-0003` · `REQ-0005` · `REQ-0007` · `REQ-0008` · `REQ-0012` · `REQ-0015` · `REQ-0019` · `REQ-0025` · `REQ-0026` · `REQ-0028` · `REQ-0029` · `REQ-0030` · `REQ-0031` · `REQ-0034` · `REQ-0036` · `REQ-0037` · `REQ-0040` · `REQ-0041` · `REQ-0042`

</details>

- **Server-side session** — Revocable server-held sessions.
  Selected by dev@anticlock.local.

<details>
<summary>Traceability · 12 modules · 12 features · 20 requirements</summary>

- **Modules:** `MOD-01` · `MOD-02` · `MOD-03` · `MOD-04` · `MOD-05` · `MOD-06` · `MOD-07` · `MOD-09` · `MOD-10` · `MOD-11` · `MOD-12` · `MOD-13`
- **Features:** `MOD-01:company-sso-role-access` · `MOD-02:candidate-profile-preparation` · `MOD-03:question-bank-curation` · `MOD-04:client-jd-intake-and-skill-mapping` · `MOD-05:jd-targeted-interview-planning` · `MOD-06:bench-assessment-wave-planning` · `MOD-07:interview-scheduling-and-manual-invitation` · `MOD-09:live-technical-interview` · `MOD-10:auditable-scorecard-drafting` · `MOD-11:mentor-scorecard-review-and-release` · `MOD-12:candidate-scorecard-and-evidence-access` · `MOD-13:program-oversight`
- **Requirements:** `REQ-0001` · `REQ-0003` · `REQ-0005` · `REQ-0007` · `REQ-0008` · `REQ-0012` · `REQ-0015` · `REQ-0019` · `REQ-0025` · `REQ-0026` · `REQ-0028` · `REQ-0029` · `REQ-0030` · `REQ-0031` · `REQ-0034` · `REQ-0036` · `REQ-0037` · `REQ-0040` · `REQ-0041` · `REQ-0042`

</details>
