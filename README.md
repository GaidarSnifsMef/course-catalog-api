# course-catalog-api

Backend of the course catalog: FastAPI, SQLAlchemy 2.1, PostgreSQL, Alembic and
GraphQL on Strawberry as a second entrance (Labs 4–8, "Advanced Web Technologies").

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
alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
alembic check
fastapi dev main.py
```

REST docs: http://localhost:8000/docs. GraphiQL: http://localhost:8000/graphql.
The password `change-me` is for training; real projects don't commit passwords.

## What changed in the API

- **Services layer and Problem Details (`services.py`, `problem.py`)**: Application rules (`create_student`, `enroll`, `like_course`) and `IntegrityError` handling moved out of `main.py` into `services.py`, raising `ServiceError(code, message)`. In REST, `problem.install(app)` catches both `ServiceError` and `StarletteHTTPException` and responds with `Content-Type: application/problem+json` following RFC 9457 (`type`, `title`, `status`, `detail`, `instance`).
- **GraphQL endpoint (`/graphql`)**: Mounted Strawberry's `GraphQLRouter` with a per-request `Context(db, ...)` created via `Depends(get_db)`. Opening `/graphql` in a browser (`GET`) serves the interactive GraphiQL IDE, while API clients send `POST /graphql` JSON requests (`{"query": ..., "variables": ...}`).
- **Mutations and `userErrors` (`graphql_api.py`)**: Added `enroll` and `likeCourse` mutations accepting an `input`/argument and returning payload envelopes (`enrollment`/`course` + `userErrors`). Expected domain rule failures (`ALREADY_ENROLLED`, `COURSE_NOT_FOUND`, `STUDENT_NOT_FOUND`) are returned inside `data.<mutation>.userErrors` with HTTP `200`, whereas query syntax/validation errors and unexpected server failures appear in the top-level `errors` array with `data: null` (or partial `null` on nullable fields).
- **SQL query counter (`counter.py`, `X-SQL-Queries` header)**: Added an HTTP middleware paired with SQLAlchemy's `before_cursor_execute` event and a `ContextVar` counter so every HTTP response reports the exact number of SQL queries executed in `X-SQL-Queries`.
- **Server protections and introspection (`graphql_api.py`, `config.py`)**: Enabled `QueryDepthLimiter(max_depth=5)`, `MaxAliasesLimiter(max_alias_count=10)`, `check_limit` (`1..100`), `parse_id` (clean `GraphQLError` on non-numeric IDs), and `MaskErrors(should_mask_error=should_mask)` (hides unexpected database/server exceptions behind `"Unexpected error."` while keeping `GraphQLError` and schema validation hints visible). `GRAPHQL_INTROSPECTION` (default `true`) controls `DisableIntrospection()`.
- **New REST routes for "My courses" (`main.py`)**: Extracted shared `enrollment_details()` query and added `GET /students/{student_id}` (returns `404` `student-not-found` Problem Details when missing) and `GET /students/{student_id}/enrollments`.

## Example queries

The "My courses" query (in the GraphiQL Variables panel: `{"id": "2"}`):

```graphql
query MyCourses($id: ID!) {
  student(id: $id) {
    name
    enrollments {
      id
      course {
        title
        credits
        level
      }
    }
  }
}
```

The `enroll` mutation and its answer on a repeated enrollment:

```graphql
mutation Enroll($input: EnrollInput!) {
  enroll(input: $input) {
    enrollment {
      id
      enrolledAt
      course {
        title
      }
    }
    userErrors {
      code
      message
    }
  }
}
```

Successful response (`userErrors` is empty):

```json
{
  "data": {
    "enroll": {
      "enrollment": {
        "id": "13",
        "enrolledAt": "2026-12-03T11:09:16.615694+05:00",
        "course": {
          "title": "Web Security Essentials"
        }
      },
      "userErrors": []
    }
  }
}
```

Response on a repeated enrollment (expected rule error inside `data`):

```json
{
  "data": {
    "enroll": {
      "enrollment": null,
      "userErrors": [
        {
          "code": "ALREADY_ENROLLED",
          "message": "Student is already enrolled in this course"
        }
      ]
    }
  }
}
```

## REST vs GraphQL comparison

The "My courses" screen of student 2; numbers from `measure.py`, starting data.

| Criterion | REST | GraphQL | Source |
|-----------|------|---------|--------|
| Requests and rounds per screen | 5 requests in 2 rounds (`GET /students/2`, `GET /students/2/enrollments`, then 3x `GET /courses/{id}`) | 1 `POST /graphql` request in 1 round | `measure.py`, step 8 |
| Bytes in the responses | 1145 bytes (includes unused fields like `description`, `isElective`, `likes`, `studentName`, `enrolledAt`) | 339 bytes (only `name`, `id`, `title`, `credits`, `level`) | `measure.py`, step 8 |
| SQL queries per screen | 5 queries (`1 + 1 + 3`) | 3 queries (`students`, `enrollments WHERE IN`, `courses WHERE IN` via DataLoader) | `measure.py`, `X-SQL-Queries` |
| SQL growth with more students | Fixed per known route (`GET /enrollments` = 1 `JOIN`), but multi-round screens scale linearly with items (`1 + 1 + N`) | Before DataLoaders: grew from 7 to 27 / 24 (`1 + N + distinct`); with DataLoaders: constant 3 queries regardless of student count | `try_n_plus_1.py`, experiments 4–5 |
| Error in the query text | HTTP `404` / `422` status codes, Problem Details for route errors; network failure throws `TypeError: fetch failed` | HTTP `200` with `errors` array and `data: null`; client `gql()` must check `body.errors?.length` or crash destructuring `null` | experiments 1 and 8 |
| Expected rule error (repeated enrollment) | HTTP `409 Conflict`, `application/problem+json`, `type: .../already-enrolled` | HTTP `200 OK`, `data.enroll.enrollment: null`, `userErrors[0].code = "ALREADY_ENROLLED"` | steps 1 and 4 |
| HTTP cache | Standard HTTP caching works out of the box on `GET` URLs (`Cache-Control`, `ETag`, CDN/browser cache) | All queries use `POST /graphql`, which HTTP caches ignore by default (requires persisted queries over `GET` or client cache) | lecture section 14 |
| Protection from "expensive" queries | Inherently bounded per endpoint (fixed SQL query and `page_size` limit) | Requires explicit server limits: `QueryDepthLimiter(5)`, `MaxAliasesLimiter(10)`, `check_limit`, `parse_id`, `MaskErrors`, `DisableIntrospection` | experiments 6 and 7 |

**Conclusion.** I would keep simple, flat, cacheable catalog resources (`GET /courses`, `GET /courses/{id}`, `GET /stats/courses`) on REST because HTTP caching, CDN support, and standard status codes (`404`, `409`) work naturally with zero extra query-parsing overhead. I would choose GraphQL for composite, screen-specific views like "My courses" where REST required 5 requests in 2 rounds (1145 bytes, 5 SQL queries) while GraphQL delivered the exact fields in 1 request, 1 round, 339 bytes, and 3 batched SQL queries.

## Experiment log

| # | Experiment | What I saw | Cause | How I fixed it |
|---|------------|------------|-------|----------------|
| 1 | a typo in a field name, an argument name in `snake_case` | HTTP `200`, `data: null`, `errors` with `Cannot query field 'titel' ... Did you mean 'title'...?` and `Unknown argument 'is_elective' ... Did you mean 'isElective'?` | Strawberry validates the query against the camelCase schema before execution and returns validation errors in JSON with HTTP `200` | Fixed the field name to `title` and argument to `isElective`; added `body.errors` check in client `gql()` |
| 2 | `\| None` removed from the `course` query, a nonexistent course | HTTP `200`, `data: null`, `Cannot return null for non-nullable field Query.course.`; with aliases `a` and `b`, `a` also disappeared | Non-null (`Course!`) promises a value; GraphQL's null propagation bubbles `null` up to the root `data` | Restored `CourseType \| None` so `b` returns `null` while `a` stays intact |
| 3 | a mutation with the GET method | `400 Bad Request`, plain text `mutations are not allowed when using GET`; `likes` stayed `12` | HTTP `GET` must be safe/idempotent, so Strawberry rejects `mutation` operations on `GET` at the protocol layer | Sent mutations only via `POST /graphql` |
| 4 | `more_students.sql`: 3 and 20 students, the SQL counter | Before DataLoaders: `students → enrollments → course` jumped from `7` to `27` SQL queries; `enrollments → course, student` jumped from `7` to `24` | Lazy loading in resolvers triggered 1 query per student (`1 + 20 + 6 = 27`) and per distinct course/student (`1 + 6 + 17 = 24`); unnoticed in GraphiQL without `X-SQL-Queries` | Added per-request `DataLoader` instances in `Context`, dropping both queries to `3` SQL queries |
| 5 | a DataLoader batch function that doesn't sort rows by key | `students` query failed with `WrongNumberOfResultsReturned` (`expected: 3, received: 6`); `enrollments` query succeeded with HTTP `200` but 4/6 rows showed the wrong course | DataLoader maps returned items to keys by position; `ORDER BY column DESC` changed row order while matching length (`3 == 3`) silently corrupted data | Restored `batch_loader` grouping rows in a `defaultdict(list)` and returning `[groups[key]... for key in keys]` |
| 6 | six dangerous queries without protection and with it | Without: depth-6 cycle & 12 aliases executed (`24` SQL writes in `flood_likes.py`), `-1`/`"abc"`/20-digit ID leaked raw `psycopg`/SQL errors. With: 5 blocked cleanly (`depth 5`, `10 aliases`, `limit 1..100`, `Invalid ID`, `Unexpected error.`), `flood_likes.py` stopped at `0` SQL queries | Without extensions or argument validation, Strawberry accepts arbitrary query trees and exposes unhandled resolver exceptions | Added `QueryDepthLimiter(5)`, `MaxAliasesLimiter(10)`, `check_limit`, `parse_id`, and `MaskErrors(should_mask)` |
| 7 | introspection off, a typo in a field name | `__schema` failed with `GraphQL introspection has been disabled`, normal queries still worked, and `{ cours { title } }` still printed `Did you mean 'course' or 'courses'?` | `DisableIntrospection()` blocks `__schema`/`__type` queries, but schema validation suggestions still reveal real field names | Re-enabled `GRAPHQL_INTROSPECTION=true` for dev; noted that hiding introspection is not authorization |
| 8 | client failures: a typo, no `errors` check, the API stopped | (1) `GraphQLRequestError: Cannot query field 'titel'...`; (2) `TypeError: Cannot destructure property 'student' of '(intermediate value)' as it is null`; (3) `TypeError: fetch failed` (`ECONNREFUSED`) | Without checking `body.errors`, HTTP `200` with `data: null` crashes downstream destructuring and hides the real GraphQL message; stopped API fails at `fetch` before any response | Restored `title` and the `if (body.errors?.length)` check in `lib/graphql.ts`, and restarted the API |

**Experiment 6 notes:**
- **Leaked internals without protection:** `limit: -1` and the 20-digit `id` exposed PostgreSQL driver errors (`psycopg.errors.InvalidRowCountInLimitClause`, `NumericValueOutOfRange`), exact table/column names (`courses`, `students`), full SQL statements, and bound parameter values; `id: "abc"` revealed Python's `int()` conversion error (`invalid literal for int() with base 10: 'abc'`).
- **Why explicit `check_limit` / `parse_id` instead of `MaskErrors` alone:** `MaskErrors` hides internals behind `"Unexpected error."`, which gives the client zero guidance on what went wrong. Raising `GraphQLError("Invalid ID: 'abc'")` or `"limit must be between 1 and 100"` tells the client how to fix its input while keeping database/internal errors masked.
- **Effect of lowering `max_depth` to 2:** Legitimate 3-level nested queries like `MyCourses` (`student -> enrollments -> course`) would be rejected because their depth is 3.

## Decisions

- **Why rules and errors live in `services.py` and are translated separately by REST and GraphQL instead of checking in both layers:**
  Duplicating `IntegrityError` handling and constraint-name dictionaries in both `main.py` and `graphql_api.py` would inevitably drift out of sync as rules evolve. Keeping business rules and `ServiceError` codes in `services.py` gives one source of truth, while `problem.py` translates codes into RFC 9457 HTTP statuses (`404`/`409`) for REST and `graphql_api.py` translates the exact same codes into `userErrors` inside GraphQL `data`.
- **Why DataLoaders are created per request in `Context` and why `batch_loader` matches rows by key value:**
  A `DataLoader` caches loaded objects by key in memory; sharing one instance across requests would leak stale or other users' data and miss concurrent database updates, so creating them inside `Context(db)` binds their lifetime to one HTTP request. Inside `batch_loader`, PostgreSQL does not guarantee `WHERE ... IN (...)` returns rows in the order of `keys`, so grouping rows by `getattr(row, column.key)` and indexing `[groups[key]... for key in keys]` prevents silent row-to-key mismatches (Experiment 5).
- **Why protection is two-layered (`check_limit` / `parse_id` + `MaskErrors`):**
  Explicit checks (`check_limit`, `parse_id`) raise `GraphQLError` with actionable messages (`limit must be between 1 and 100`, `Invalid ID: 'abc'`) so legitimate clients know how to fix bad inputs. `MaskErrors` catches everything unexpected (like `NumericValueOutOfRange` on a 20-digit bigint or internal bugs) and replaces it with `"Unexpected error."`, preventing SQL queries, table names, and parameter values from leaking to clients while keeping the full traceback in server logs.

## Bonus

### Task 1. Validation errors as Problem Details

- **Where the handler gets the errors:** FastAPI raises `RequestValidationError`, whose `exc.errors()` returns Pydantic's list of validation error dicts (`loc`, `msg`, `type`, etc.). The handler in `problem.py` maps each entry to `{"in": loc[0], "field": ".".join(loc[1:]), "detail": msg}` and returns `422 application/problem+json` with `type: https://example.com/problems/validation-error`.
- **Why `errors` is an extension:** RFC 9457 defines five standard members (`type`, `title`, `status`, `detail`, `instance`) and explicitly permits custom extension members (`**extra` in `problem()`), so `errors` delivers all per-field validation issues in one response without breaking the Problem Details contract (`try_errors.py` prints `5 of 5 as expected` with `validation-error`).

### Task 2. The `createStudent` mutation: one rule for REST and GraphQL

- **Why the rule lives in `services.py`:** Checking `len(name.strip()) < 2` in `services.py` (`ServiceError("INVALID_NAME", ...)`) rejects whitespace-only names like `"  "` consistently across both REST (`POST /students` -> `422`, `type: .../invalid-name`) and GraphQL (`createStudent` -> `userErrors[0].code = "INVALID_NAME"`).
- **What is needed when adding a new error code:** GraphQL reads `err.code` and `err.message` directly from `ServiceError`, whereas REST looks up `exc.code` in `PROBLEMS` in `problem.py`. Forgetting to add a new `ServiceError` code to `PROBLEMS` leaves GraphQL working (`userErrors`) while REST crashes with `500 Internal Server Error` (`KeyError: 'INVALID_NAME'`).

### Task 3. A blocking resolver: four requests at once

- **Observed timings (4 concurrent requests, each `SELECT pg_sleep(0.5)`):**
  - `REST, def route`: `0.56 s`
  - `GraphQL, sync resolver`: `2.05 s`
  - `GraphQL, async + run_in_threadpool`: `0.52 s`
- **Why `def` REST doesn't block while sync GraphQL resolver does:** FastAPI automatically dispatches plain `def` REST endpoints to an AnyIO worker threadpool, so all 4 database waits run in parallel (`~0.56 s`). Strawberry invokes synchronous `def` resolvers directly on the asyncio event-loop thread, serializing the 4 synchronous `db.execute(...)` calls (`4 × 0.5 s ≈ 2.05 s`).
- **Where the difference is in `blocking_app.py`:** In `slow_sync` (`return pause(info.context.db)` on the event loop) vs `slow_threadpool` (`return await run_in_threadpool(pause, info.context.db)`, which offloads blocking I/O to a worker thread just like FastAPI does for `def` routes).
- **Why it is acceptable here and when it becomes dangerous:** Our catalog SQL queries take a few milliseconds, so brief event-loop blocking goes unnoticed; under heavy load or slow queries (dozens/hundreds of ms, external HTTP calls, locks), a sync resolver freezes the whole server for all concurrent clients (and switching to `AsyncSession` or careful `run_in_threadpool` without sharing one sync `Session` across concurrent fields is needed).
