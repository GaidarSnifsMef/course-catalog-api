# course-catalog-api

Backend of the course catalog: FastAPI, SQLAlchemy, PostgreSQL, Alembic migrations,
GraphQL on Strawberry, and JWT login with roles (Labs 4–9, "Advanced Web Technologies").

## How to run

You need Python 3.11 or newer and PostgreSQL 16 or newer.

Once, as the `postgres` superuser, create the role and the database:

```sql
CREATE ROLE catalog_app LOGIN PASSWORD 'change-me';
CREATE DATABASE course_catalog OWNER catalog_app;
```

Then, from the project folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Generate SECRET_KEY and put it into .env:
python -c "import secrets; print(secrets.token_hex(32))"
alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
python seed_users.py
alembic check
fastapi dev main.py
```

REST docs: http://localhost:8000/docs. GraphiQL: http://localhost:8000/graphql.

Demo users (course passwords; a real project never publishes them):

| E-mail | Role | Password |
|--------|------|----------|
| admin@example.com | admin | admin-demo-password |
| aigerim@example.com | student (student 1) | aigerim-demo-pass |
| daniyar@example.com | student (student 2) | daniyar-demo-pass |
| asel@example.com | student (student 3) | asel-demo-password |

`seed.sql` also clears `users`: after it, always run `python seed_users.py`.

## Access matrix

The codes come from `python try_access.py` (14 of 14 as expected). The `—` cell: the
administrator has no student profile, so there is nobody to enroll "for yourself".

| Request | Anonymous | Student | Administrator |
|---------|-----------|---------|---------------|
| `GET /courses` | 200 | 200 | 200 |
| `GET /me` | 401 | 200 | 200 |
| `GET /enrollments` | 401 | 403 | 200 |
| `POST /enrollments`, for yourself | 401 | 201 | — |
| `POST /enrollments`, for another | 401 | 403 | 201 |

## Open spots

Found by `scan_routes.py` and `scan_graphql.py`; not closed in this lab.

| Route or field | Verdict | How to close it |
|----------------|---------|-----------------|
| `GET /` | by design: healthcheck endpoint | no need to close it |
| `GET /courses` | by design: public course catalog | no need to close it |
| `GET /courses/{id}` | by design: public course details | no need to close it |
| `POST /courses/{id}/like` | a hole: anonymous caller can inflate likes | require `CurrentUser`, track one like per user |
| `POST /students` | a hole: anyone can create student profiles | require `AdminUser` (or tie to registration) |
| `GET /students/{id}` | a hole: leaks student profile and email | require `CurrentUser` and check `can_access_student` |
| `GET /students/{id}/enrollments` | a hole: leaks another student's enrollments | require `CurrentUser` and check `can_access_student` |
| `GET /stats/courses` | by design: aggregate course counts without PII | no need to close it (or restrict if analytics are internal) |
| GraphQL `courses` | by design: public course catalog | no need to close it |
| GraphQL `course` | by design: public course details | no need to close it |
| GraphQL `student` | a hole: exposes `name` and `enrollments` of any student | add `IsSelfOrAdmin` / `IsAuthenticated` + owner check |
| GraphQL `enrollments` | a hole: lists all enrollments for any caller | add `permission_classes=[IsAdmin]` (same as `GET /enrollments`) |
| GraphQL `Course.enrollments` | a hole: exposes all enrollments of a course | add `permission_classes=[IsAdmin]` |
| GraphQL `Student.enrollments` | a hole: exposes a student's enrollments via nested queries | add `permission_classes=[IsSelfOrAdmin]` |
| GraphQL `enroll` | a hole: anonymous caller can enroll any student (unlike REST) | check `info.context.user` and `can_access_student` |
| GraphQL `likeCourse` | a hole: anonymous caller can inflate likes | require authenticated `info.context.user` |

## Threat table

| Where | What can break | How it is covered | How I checked |
|-------|----------------|-------------------|---------------|
| The login form | User enumeration via error text or response timing; brute-force password guessing | Same `"Incorrect email or password"` message for unknown email and wrong password; `DUMMY_HASH` verified when user is missing (`auth.py`) | `try_auth.py` (`6 of 6`), `try_timing.py` (`29.4 ms` vs `29.6 ms`, vs `2.1 ms` / `26.5 ms` without `DUMMY_HASH`) |
| Passwords and the key | Plaintext password leak; weak or hardcoded `SECRET_KEY`; key committed to git | Argon2id (`PasswordHash.recommended()`, `m=65536, t=3, p=4`) with random salt per password; `secret_key: str = Field(min_length=32)` in `config.py`; `.env` in `.gitignore` | `check_users.py` (`4 of 4`), Experiment 1 (startup fails without key or with `short`, hash takes ~33 ms) |
| Token and role | Forged/expired/`alg: none`/wrong-issuer/tampered tokens; stale admin role after demotion | `jwt.decode` with `algorithms=["HS256"]`, `issuer="course-catalog-api"`, `options={"require": ["exp", "sub", "iss"]}`, `int(sub)`; role loaded from `users` table on every request | `try_tokens.py` (`9 of 9`, drops to `3 of 9` if signature check disabled), Experiment 4 (`200` -> `403` right after `UPDATE users`) |
| Permissions on objects | BOLA (`studentId` spoofing), forgotten routes, bypassing root GraphQL query through nested paths | `require_admin` on `GET /enrollments`, `can_access_student` on `POST /enrollments` and `IsSelfOrAdmin` on `StudentType.email` (nullable `str \| None`) | `try_access.py` (`14 of 14`), `try_graphql_access.py` (`9 of 9`), Experiments 5–6, `scan_routes.py`, `scan_graphql.py` |
| Cookie and Next.js | XSS reading token from `localStorage`; CSRF; trusting optimistic cookie check in `proxy.ts` | `httpOnly`, `secure`, `sameSite: "lax"`, `path: "/"`, `maxAge: 900` in `lib/session.ts`; `verifySession()` in `lib/dal.ts` calls `GET /me` | Browser DevTools (`document.cookie == ""`), Experiment 7 (forged cookie gets `401` -> `307`, removing `verifySession()` opens page with `200`) |
| Logout and lifetime | Stolen JWT stays valid after user clicks "Log out" | Token lifetime capped at 15 minutes (`access_token_minutes = 15`); logout deletes browser cookie (`deleteSession()`) | Experiment 8 (`curl /me` with copied token still returns `200` after logout) |

Deliberately not closed:

- **Limiting login attempts:** Currently an attacker is slowed down only by Argon2id (~30–100 ms per attempt). Storing a failure counter in process memory breaks as soon as you run multiple worker processes, so the counter belongs in a shared store (Redis or a database table). Counting only by e-mail lets an attacker lock out someone else's account on purpose, so limits should combine `(IP, email)` pairs and per-IP thresholds.
- **The token after "Log out":** Right now "Log out" guarantees that the cookie is removed from the browser, not that the token string stops working on the API before its 15-minute `exp` runs out. For this project, `token_version` in `users` (incremented on logout-all and checked in `get_optional_user`) is the simplest revocation mechanism because `get_optional_user` already fetches the user row from PostgreSQL on every authenticated request, adding zero extra DB queries (at the cost of revoking all sessions for that user at once rather than one device).

## Experiment log

| No. | Experiment | What I saw | Cause | How I fixed it |
|-----|------------|------------|-------|----------------|
| 1 | no key, a short key; two hashes of one password | Missing key: `ValidationError ... Field required`; short key: `String should have at least 32 characters`; two hashes of `"correct horse battery staple"` were different (`h1 == h2` was `False`), `33 ms` | `config.py` requires `secret_key` >= 32 chars with no default so tokens cannot be forged with a hardcoded fallback; Argon2id generates a fresh random salt each time and is slow on purpose (unlike SHA-256) | Restored the 64-char `SECRET_KEY` in `.env` |
| 2 | login time with and without `DUMMY_HASH` | With `DUMMY_HASH`: `27.9 ms` vs `27.6 ms`; without: `2.1 ms` (unknown) vs `26.5 ms` (known) — 12.6x faster | Returning `None` immediately when the e-mail is missing skips Argon2id hashing, leaking which e-mails exist | Restored `auth.py` with `git restore auth.py` |
| 3 | nine forged tokens; signature check turned off | With verification: `9 of 9 as expected`; with `verify_signature: False`: `3 of 9`, expired/wrong-key/wrong-issuer/no-exp tokens passed, and both `as_admin` (`sub=1`) tokens logged in as `admin@example.com` | Disabling signature verification also skips `exp`, `iss`, and `require` checks in PyJWT; only `int("abc")` and missing DB user `999` still rejected | Restored `security.py` with `git restore security.py` |
| 4 | the role changes in the database, the token is the same | Admin token returned `200`, after `UPDATE users SET role = 'student'` returned `403` immediately; student token went `403` -> `200` -> `403` | `get_optional_user` reads `User` from PostgreSQL on every request instead of trusting claims inside the JWT | Restored original roles in `users` |
| 5 | the owner check in `POST /enrollments` removed | `try_access.py` dropped to `13 of 14` (`POST /enrollments, for another` became `201 (want 403)`); Aigerim enrolled Daniyar (`studentId: 2`) in `web-security` | Without `can_access_student`, the route trusted `studentId` from the request body (BOLA) | Deleted the test enrollment and ran `git restore main.py` |
| 6 | the path closed, not the field; the closed field not nullable | (a) `7 of 9`: `student(2).email` and `enrollments -> student.email` leaked emails (`4 shown, 0 hidden`); (b) `7 of 9` (`?`), raw `student(2)` returned `{"student": null}` and `enrollments` returned `{"data": null}` at path `["enrollments", 2, "student", "email"]` | (a) Locking only `Query.students` leaves `student(id)` and `enrollments` open; (b) a non-nullable field bubbles `null` up to the nearest nullable parent | Restored `graphql_api.py` with `git restore graphql_api.py` |
| 7 | a forged cookie; protection only in `proxy.ts` | With `verifySession()`: forged cookie hit `GET /me` (`401`) and returned `307 -> /login`; without `verifySession()`: forged cookie returned `200` with secret content | `proxy.ts` only checks whether a `session` cookie exists, while `verifySession()` validates the JWT against the API | Restored `app/account/page.tsx` with `git restore` |
| 8 | the token after "Log out" | After clicking "Log out", `/account` redirects to `/login`, but `curl /me` with the copied cookie value still returned `200` (`aigerim@example.com`) | Stateless JWTs remain valid until `exp` (15 min) because the server stores no session or revocation list | Documented 15-minute window and `token_version` option |

## Decisions

- **Reading the user's role from the database on every request instead of storing it in the token:**
  This adds one `SELECT users` query by primary key on every authenticated request (which is why `try_n_plus_1.py` went from 3 to 4 SQL queries). In return, demoting an admin or deleting an account takes effect on the very next request rather than waiting up to 15 minutes for the token to expire.
- **Making closed GraphQL fields nullable and attaching permissions to type fields rather than root queries:**
  A `Student` object can be reached from multiple entry points (`Query.students`, `Query.student`, `Enrollment.student`), so putting `IsSelfOrAdmin` on `StudentType.email` blocks unauthorized reads along every path. Making `email` nullable (`str | None`) ensures that hiding one field returns `email: null` plus an error in `errors` instead of wiping out the rest of the student profile or the whole `enrollments` list via null propagation.
- **Checking cookie presence in `proxy.ts` and verifying the token in `verifySession()`:**
  `proxy.ts` only checks `cookies.has("session")` so anonymous visitors without a cookie are redirected to `/login` before any page rendering or API call happens. Because anyone can invent a cookie named `session` with arbitrary text, real access control has to live next to the data in `verifySession()`, which sends the token to `GET /me` so the API verifies the signature, expiry, and user record.
