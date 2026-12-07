# Individual Contribution Statement — Mohamed Wael

Repository: https://github.com/Group-39-Cloud-Security/scholarship-platform
Figures W1–W10 are the screenshots in my evidence folder (`screenshots/01…10`); "CLI n" are the command outputs (`cli/0n…`).
All runs are on our local Floci stack.

## 1. Owned component and the functions implemented

I own the **Admin & Notification service**: two Lambdas, `admin-service` (Express API behind API Gateway) and
`notification-sender` (triggered by SQS). Code: `services/admin-service`. Main PRs: [#9](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/9) (full admin API),
[#19](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/19) (read routes), [#13](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/13).

Four related functions, all admin-only:

| Function | Endpoints | Business rules enforced by the server |
|---|---|---|
| Scholarship management | `POST /api/admin/scholarships`, `PUT …/{id}`, `PATCH …/{id}/status`, `GET /api/admin/scholarships`, `GET …/{id}` | rubric of 2–6 criteria whose weights sum to 100; eligibility domains must be partner domains; strict ISO deadlines; `draft → published → closed`; rubric, eligibility and deadline locked after publishing; publish only with a future deadline |
| Decisions + email | `GET …/{id}/applications` (with scores), `PATCH /api/admin/applications/{id}/decision` | only `reviewed` applications; a decision is final; flagged ones can only be rejected; accepted count never above awards (atomic counter); the email goes through SQS with retries and a DLQ, and a failed email never undoes the decision |
| Account management | `GET /api/admin/users`, `POST /api/admin/users`, `PATCH …/{id}/status` | admins create reviewers only, with a one-time temporary password and `mustChangePassword`; you can't disable yourself; the last active admin can never be disabled (atomic transaction) |
| Audit log + stats | `GET /api/admin/audit-log`, `GET /api/admin/stats` | audit read by event type with paging; stats counted live by DynamoDB, nothing stored |

Evidence: CLI 3 (every route as registered in API Gateway), `docs/api-contract.md` (admin-service section), Figures W1–W8.

I also built the shared parts the other two services depend on (not counted as my functions):
**auth-service** (register, login, `/me`, password change) and real JWT checking in `shared-lib/auth.js`
([#14](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/14)), **shared-lib** (errors, validation, logging, audit, middleware;
[#1](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/1), [#6](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/6), [#7](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/7)), the **platform scripts**
`seed.sh`, `get-token.sh`, `reset.sh` ([#17](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/17)), and the one-repo setup and team rules
([#2](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/2)–[#5](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/5), [#10](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/10)).

## 2. Frontend work

Six admin pages in `frontend/admin/` ([#18](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/18), [#19](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/19)), plain HTML/CSS/JS on the shared shell (login, token, nav):

- **Overview** — live counts and API health (Figure W1).
- **Scholarships** — every scholarship with status, deadline and awards used; publish/close/edit by status (Figure W2).
- **New / edit scholarship** — rubric editor with a live weight total, eligibility, deadline; fills from the draft; published ones read-only. The server's validation message is shown as it comes (Figure W3).
- **Applications** — per scholarship, highest review score first; accept/reject; flagged ones show reason and reviewer note with Accept disabled (Figures W4–W6).
- **Users** — filters, create reviewer (temporary password shown once, never stored), disable/enable; your own row has no button (Figures W7, W8).
- **Audit log** — one event type at a time, newest first, with "since" and paging (Figure W9).

Every value is written with `textContent` (no `innerHTML`), every page has a CSP of `default-src 'none'`, errors and empty
states are always shown, and the tables scroll inside themselves on a phone. Hiding links is not security: a student
opening an admin page gets "Not available" and the API still answers 403 (Figure W10).

## 3. Backend / API work

- **admin-service**: Express 5 on Lambda through `serverless-http`, behind API Gateway HTTP API. Fixed middleware order
  (request log → security headers → CORS → JSON parser → body fix → routes → 404 → error handler). Routes only map URLs; controllers
  validate and pick status codes; services hold the DynamoDB/SQS calls. One error shape `{ error: { code, message } }` and the
  status codes from our contract (201 on create, 400/401/403/404/409/415).
- **notification-sender**: consumes one SQS message at a time, claims the email with a conditional update (so a duplicate message
  can't send twice), sends a plain-text email through the Brevo API, and records `sent` or `failed`. Retries come from SQS; after 3
  receives the message moves to `notifications-dlq` (CLI 5).
- **Infrastructure as scripts**: `services/admin-service/infra/deploy.sh` creates the table, queues, SSM key, both Lambdas with their
  own IAM roles, the SQS trigger and exactly the documented routes plus OPTIONS (no catch-all), and is safe to re-run.
- **auth-service** ([#14](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/14)): register (partner domains, length, Pwned Passwords), login (JWT, backoff), `/me`, password change.

Evidence: CLI 1, CLI 3, CLI 4, `docs/api-contract.md`.

## 4. Data operations

What is stored (DynamoDB, CLI 9):

- **Scholarships** (my table): title, description, deadline, awards, `acceptedCount`, status, rubric, eligibility, `createdBy`, `createdAt`. Index `status-deadline-index`.
- **Applications** (Khalil's table): I update only `status`, `decidedBy`, `decidedAt`, `emailStatus`.
- **Reviews** (Hazem's table): read only, for scores and the flag reason.
- **Users** (shared, auth): created and status-changed by me; `passwordHash` is never read back or returned.
- **AuditLog** (shared): append only; I read it for the audit page.
- **LoginAttempts** (auth): failure counts per email + IP, deleted by DynamoDB TTL after 24 h.

| Operation | How |
|---|---|
| Create | scholarship `PutItem` with `attribute_not_exists`; reviewer account `PutItem`; audit rows `PutItem` |
| Read / search | one scholarship `GetItem`; list by status `Query` on `status-deadline-index`; a scholarship's applications `Query` on `scholarshipId-index` + `GetItem` on Reviews; users by email `Query` on `email-index`; audit `Query` by action with paging; stats `Query` with `Select: COUNT` |
| Update | edit only while `status = draft`; publish/close as conditional updates; accept = `acceptedCount + 1 IF acceptedCount < awards`, then `reviewed → accepted` (given back if the second write fails); `emailStatus` only from the expected value |
| Delete | none: scholarships are closed, never deleted, so no application is orphaned |
| Transaction | disabling an admin = one `TransactWriteItems` (update the target + check the acting admin is still an active admin) |

## 5. Security controls

| Control | Where / evidence |
|---|---|
| Authentication: JWT (HS256, 1 h), secret in SSM, user re-read from Users on every request so a disabled or demoted user is stopped at once | `shared-lib/auth.js`; CLI 4 (no token, the old test token, and a forged unsigned token all get 401); T-AUT-31…35 |
| Authorization in the backend: admin role on every admin route; 403 written to the audit log | CLI 4 (student and reviewer get 403), Figure W10 |
| Least privilege: one IAM role per Lambda, only the tables/actions it needs, own log group only; `notification-sender` may update only `emailStatus` | CLI 2 |
| Secrets: Brevo key and JWT secret are SSM SecureStrings, never in code, logs or the audit log | CLI 1 (names and types only), T-ADM-79, T-AUT-42 |
| Passwords: bcrypt (cost 10), min 10 characters, checked against Pwned Passwords (k-anonymity); temporary passwords shown once | T-AUT-06, T-AUT-14, Figure W7 |
| No account lockout (lockout lets anyone block an admin): backoff per email + IP, 1 → 15 min, 429 with Retry-After; IP from API Gateway, never `X-Forwarded-For` | CLI 10, Figure W9, T-AUT-24…29 |
| Input validation (400/415), only listed routes exist (API Gateway 404 before any Lambda runs) | CLI 4 |
| Security headers, `no-store`, CORS only for our site | CLI 4 |
| Monitoring: metric filter on `login_failed` log lines + alarm at > 20 in 5 min; audit log of security events | CLI 6, Figure W9 |
| Output escaping: `textContent` only, page CSP | Section 2 |

## 6. Tests

- I wrote curl test runners for my two services: `services/admin-service/tests/api-tests.sh` (T-ADM-01…88) and
  `services/auth-service/tests/api-tests.sh` (T-AUT-01…43). They test every status code and business rule, check DynamoDB,
  SQS, CloudWatch and the audit log directly, and clean up after themselves.
- Final runs (CLI 7, repo `evidence/`): admin **200 passed, 0 failed** through API Gateway and on a local server; auth **71** and
  **60 passed, 0 failed**. All 88 T-ADM and 43 T-AUT rows in `docs/api-test-plan.md` are Pass, each linked to its evidence file.
- Notable tests: two admins disabling each other at the same moment, 5 times (always exactly one left, T-ADM-61); a real email
  through the Brevo sandbox and a duplicate SQS message sending only once (T-ADM-77/78); a message failing 3 times landing in
  the DLQ (T-ADM-80); no password, hash or key in any log or audit row (T-ADM-55/79, T-AUT-36/42).
- `evidence/clean-floci-run.txt`: everything deleted and rebuilt from the scripts, then all three services' tests passed (our recovery approach).

## 7. Integration work

- **Brevo (our external integration)**: decision → SQS `notifications` → `notification-sender` → Brevo API (sandbox for tests).
  Figures W5 → W6 show the same email go from "queued" to "sent" with no manual step; CLI 5 has the logs and audit rows.
- **Status flow across services**: my decisions act on applications created by Khalil's service and reviewed by Hazem's; I read
  their tables only through the fields agreed in CLAUDE.md, and I list applications through Khalil's `scholarshipId-index`,
  which his internal lock rows are never in.
- **Real login for everyone** ([#14](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/14)): replaced the shared test users with real JWTs in all four services; then seed data and
  `get-token.sh` so every test runner, Postman and the demo log in for real ([#17](https://github.com/Group-39-Cloud-Security/scholarship-platform/pull/17)).
- **Monitoring across services**: my auth-service writes the `login_failed` lines that Hazem's metric filter counts; I found the
  filter matched nothing on Floci and fixed the pattern (CLI 6).
- **Whole-system rebuild**: `reset.sh` + `deploy-all.sh` from nothing, then all runners together (`evidence/clean-floci-run.txt`).

## 8. Important technical decisions

All recorded with the reason in `docs/decisions.md`:

1. **DynamoDB, one table per service, conditional writes instead of locks** — every state change is one conditional update, so two
   admins can never both win; 409 when they race.
2. **Awards limit as an atomic counter** (`acceptedCount < awards`) instead of counting applications, which would race.
3. **"Never the last admin" as a transaction** with a check on the acting admin, proven with a concurrent test.
4. **Email through SQS with a DLQ** instead of calling Brevo inside the request: the decision is never lost or blocked by email.
5. **Backoff per email + IP instead of account lockout** (TA feedback: lockout lets anyone lock out an admin).
6. **bcryptjs** (works in Lambda zips built on Windows) and one hash format for every service.
7. **Pwned Passwords fails open** with a logged warning: an outage shouldn't stop all registrations.
8. **`mustChangePassword` blocks every route except `/me` and password change**, enforced in shared code for all services.
9. **Strict ISO deadlines** (zone required, no rolled-over dates, `-00:00` refused) so a deadline is always one known instant.

## 9. Significant difficulties and how they were solved

| Difficulty | How I found it | Solution |
|---|---|---|
| Two admins disabling each other at the same time could leave no admin | Designing the concurrency test | One `TransactWriteItems` with a check on the acting admin; 5/5 race trials keep exactly one admin (T-ADM-61) |
| Every decision email was refused by Brevo (401) | `notification-sender`'s CloudWatch log; the retry and DLQ design kept every decision safe meanwhile | Fixed the API key in Brevo and redeployed (the key goes to SSM, never printed); T-ADM-77/78 pass |
| The failed-login metric counted nothing on Floci | Ran the exact filter pattern against the log: Lambda writes a text prefix before our JSON | Changed the pattern to the phrase `"action":"login_failed"`; the metric started counting (CLI 6) |
| A duplicated SQS message could send the email twice, and a crashed attempt could leave it stuck | Reasoning about SQS "at least once" delivery | Claim with a conditional update before sending; a retry that finds an unfinished attempt marks it failed instead of sending again (T-ADM-82/83) |
| Removing the shared test users broke every test runner | Phase B login swap | Seed users + `get-token.sh`; runners log in through the real login (#17) |
| Seeded ids were not valid UUIDs, so admin-service would have refused them | The full rebuild from nothing | Fixed the id helper and added a self-check in `seed.js` |
| The admin API couldn't list scholarships or applications, so the first admin pages had to rebuild lists from the audit log | Building the pages | Added the GET routes from our API plan, with Queries on existing indexes (no Scan), and switched the pages to them (#19) |
