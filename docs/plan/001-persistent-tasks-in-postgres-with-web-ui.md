---
plan_id: 001-persistent-tasks-in-postgres-with-web-ui
spec: 001-persistent-tasks-in-postgres-with-web-ui
feature: Persistent tasks in Postgres with a task page on the website
gitops_app: ika100-demo/taskboard44-gitops
status: draft
repos:
  - id: taskboard44-gitops
    shape: gitops-app
    summary: Declare the postgres resource, wire it and the Task API address, run 2 API replicas in dev
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.8]
    order: before-merge
    gitops:
      - {resource: postgres}
      - {uses: postgres, component: taskboard44-api}
      - {replicas: 2, component: taskboard44-api, instance: dev}
      - {env: {API_URL: 'http://taskboard44-api'}, component: taskboard44-web}
    depends_on: []
    done: false
  - id: taskboard44-api
    shape: service-python
    summary: Store tasks in Postgres
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.5, AC-001.6, AC-001.8]
    criteria:
      - "Given a task was created with `POST /tasks` `{\"title\": \"Buy milk\", \"due_date\": \"2027-01-31\"}` and its 201 body kept, when the service process is stopped and started again against the same database and a client sends `GET /tasks`, then the response is 200 and contains a task with the same `id`, `title` and `due_date` (system AC-001.1)"
      - "Given two service instances run against the same database, when a task is created through one of them and `GET /tasks` is sent 10 times, alternating between both instances, then every response contains that task (system AC-001.2)"
      - "Given tasks were created one after another, when a client sends `GET /tasks`, then the response is 200 with a JSON array of every task in the database in creation order, oldest first, each with `id`, `title` and `due_date` exactly as returned at creation; with no task in the database it is `[]` (system AC-001.3, AC-001.5) (replaces AC-001.6)"
      - "Given the service is running, when a client sends `POST /tasks` with `{\"title\": \"Call Bob\"}` or with `{\"title\": \"Call Bob\", \"due_date\": \"2027-02-01\"}`, then the response is 201 with `due_date` `null` or \"2027-02-01\", and a following `GET /tasks` contains a task with title \"Call Bob\" and that `due_date` (system AC-001.5)"
      - "Given the service is running, when a client sends `POST /tasks` whose `title` is missing, empty, only spaces or longer than 200 characters after trimming, then the response is 422 with a `detail` entry whose `loc` ends in `title` and whose `type` is `missing`, `string_too_short` or `string_too_long`, and a following `GET /tasks` contains no new task (system AC-001.6)"
      - "Given the database is not reachable, when a client sends `GET /tasks` or `POST /tasks`, then within 5 seconds the response is 503 with the JSON body `{\"detail\": \"The task store is unavailable.\"}`, no task is created, and `GET /ready` answers 503 while `GET /health` stays 200 (system AC-001.8)"
      - "Given tasks were created and the database then became unreachable, when the database is reachable again, then `GET /ready` answers 200 without a restart of the service and `GET /tasks` lists the tasks created before the outage unchanged (system AC-001.8)"
    arguments: |
      Supersedes the in-memory spec docs/specs/001-create-and-list-tasks-in-memory (its durable-storage non-goal ends here).
      Reads the connection from DATABASE_URL / PG* that `uses: postgres` injects; creates its own table on start when it is missing.
      Creation order needs a server-side ordering column (e.g. a creation sequence), not the uuid id.
    depends_on: []
    done: false
  - id: taskboard44-web
    shape: web-nextjs
    summary: Task page on the start page to list and create tasks
    acs: [AC-001.3, AC-001.4, AC-001.5, AC-001.6, AC-001.7]
    criteria:
      - "Given the Task API answers `GET /tasks` with three tasks, the first with `due_date` \"2027-01-31\" and two with `null`, when a person opens the start page `/`, then it lists the three titles in the order the API returned them, shows \"2027-01-31\" next to the first and \"No due date\" next to the others, with the create form below the list (system AC-001.3)"
      - "Given the Task API answers `GET /tasks` with `[]`, when a person opens the start page, then it shows the text \"No tasks yet\" and the create form with a title field and a date picker (system AC-001.4)"
      - "Given the start page is open, when a person enters the title \"Call Bob\", optionally picks a due date and submits the form, then the website sends `POST /tasks` with `{\"title\": \"Call Bob\", \"due_date\": \"<YYYY-MM-DD>\"}` or `\"due_date\": null`, and on 201 the returned task appears at the end of the list without a page reload and the form is cleared (system AC-001.5)"
      - "Given the start page is open, when a person submits the form with an empty title, a title of only spaces, or a title longer than 200 characters after trimming, then the page shows \"Please enter a title.\" or \"The title can have at most 200 characters.\" at the title field, keeps the entered values and sends no `POST /tasks` (system AC-001.6)"
      - "Given the Task API answers `POST /tasks` with 422 and a `detail` entry whose `loc` ends in `title`, when a person submits the form, then the page shows at the title field the same message as the check before sending (\"The title can have at most 200 characters.\" for `type` `string_too_long`, else \"Please enter a title.\") and keeps the entered values (system AC-001.6)"
      - "Given the Task API is unreachable, answers `GET /tasks` with a 5xx (including 503) or any status other than 200, or does not answer within 5 seconds, when a person opens the start page, then the page loads with status 200 and shows \"Tasks could not be loaded. Please try again later.\" instead of the list, with the create form (system AC-001.7)"
      - "Given the Task API is unreachable, answers `POST /tasks` with a 5xx, a response the contract does not list, or does not answer within 5 seconds, when a person submits the form, then the page shows \"The task could not be saved. Please try again.\" and keeps the entered values (system AC-001.7)"
    arguments: |
      Reads the Task API base URL from API_URL (server-side only, never NEXT_PUBLIC_*): the browser cannot reach http://taskboard44-api, so
      the page loads the list on the server and the form submits through a server action or route handler that calls the API.
      Replaces the starter content of `/`; document API_URL in docs/env-vars.md.
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard44-api
    overlay: dev
    apply_after: taskboard44-api
    note: the Postgres-backed API can roll out on its own; the website only needs the existing /tasks contract
  - service: taskboard44-web
    overlay: dev
    apply_after: merge_of_all
    note: the task page needs the persistent API in dev to pass AC-001.3 to AC-001.7 end to end
---

## taskboard44-gitops — Declare the postgres resource, wire it and the Task API address, run 2 API replicas in dev

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.8 · **Depends on:** []

The spec decides one Postgres database per environment, used only by the Task API (A7). This entry declares the `postgres` resource, gives `taskboard44-api` `uses: postgres` (which injects `DATABASE_URL` / `PG*`), runs 2 API replicas in dev, the only instance today (AC-001.2 tests with 2), and sets `API_URL` on `taskboard44-web` to the API's in-cluster address so the page can list tasks (AC-001.3). It owns the infrastructure part of AC-001.1 and AC-001.8 (a database that outlives API restarts and can be unreachable on its own). It lands before the components merge: the current in-memory API ignores `DATABASE_URL`, and the 2 replicas show different lists only until the API pin, which follows its own merge.

## taskboard44-api — Store tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.5, AC-001.6, AC-001.8 · **Depends on:** []

The API swaps its in-memory `TaskStore` for Postgres behind the same `/tasks` contract (A1), so tasks survive restarts (AC-001.1) and are shared by every replica (AC-001.2). It keeps the listing order, the empty list, creation and the 422 validation the website relies on (AC-001.3, AC-001.5, AC-001.6), and adds the 503 and readiness behaviour of a database outage (AC-001.8, A8). Its new spec supersedes the in-memory spec 001: its AC-001.6 ("no task since the service started" gives `[]`) no longer holds and is replaced; the other in-memory criteria stay valid.

## taskboard44-web — Task page on the start page to list and create tasks

**Shape:** `web-nextjs` · **Criteria:** AC-001.3, AC-001.4, AC-001.5, AC-001.6, AC-001.7 · **Depends on:** []

The start page `/` becomes the task page (A2): the list (creation order as returned, A3; dates as `YYYY-MM-DD` or "No due date", A4), "No tasks yet" when empty, and the create form with a browser date picker below. It checks the title before sending and maps the API's 422 to the same fixed messages (A5), and shows the two outage texts of AC-001.7 (A6). It talks only to the Task API (A7). It needs no build order against the API: the contract below is the existing `/tasks` contract plus the 503.

One decomposition: two component repos plus the gitops entry. No shared library, because the only shared type is the three-field task, which the contract fixes.

## Contract

Provider: `taskboard44-api`, in-cluster at `http://taskboard44-api` (the website's `API_URL`). Consumer: `taskboard44-web`, server side only. All bodies are `application/json`; no authentication (A10).

Task object: `{"id": string, "title": string, "due_date": "YYYY-MM-DD" | null}`. `id` is a non-empty opaque string chosen by the server, `title` is the trimmed title (1 to 200 characters), `due_date` is the calendar date as sent or `null`.

`GET /tasks`

- `200` → JSON array of every task in creation order, oldest first, no paging; `[]` when there is none.
- `503` → `{"detail": "The task store is unavailable."}` when the database is not reachable.

`POST /tasks`

- Request: `{"title": string, "due_date": "YYYY-MM-DD" | null}`; `due_date` optional, default `null`; other fields are ignored.
- `201` → the created task object.
- `422` → FastAPI's native validation body, no task created: `{"detail": [{"loc": ["body", "<field>"], "msg": string, "type": string, ...}]}`. The field is `loc[-1]`.
- `503` → `{"detail": "The task store is unavailable."}` when the database is not reachable; no task created.

`GET /ready` answers 503 while the database is unreachable (A8) and 200 once it is back; `GET /health` stays 200. While every API pod is unready the Service has no endpoints, so the website sees a refused or timed-out connection; it treats that like a 503.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard44-api
    consumers: [taskboard44-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard44-api
    consumers: [taskboard44-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard44-api
    consumers: [taskboard44-web]
```

Prose rules no tool checks:

- Title lengths count after trimming leading and trailing whitespace; a title of only spaces breaks `title-min`. The API stores the title trimmed.
- `due_date` is a calendar date `YYYY-MM-DD` or `null`; anything else is 422 with `loc[-1]` `due_date` (`type` `value_error` or `string_type`). The website's date picker only produces valid dates, so it never sends an invalid one.
- Duplicate titles are allowed (A9).

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "The task could not be saved. Please try again."}
  shown: {taskboard44-web: fixed}
```

The website shows fixed messages at the title field for a 422 naming `title`, the same as its check before sending (A5): "The title can have at most 200 characters." for `type` `string_too_long`, else "Please enter a title.". Any other answer to `POST /tasks` (503, another 5xx, a 422 for another field, any status the contract does not list, a refused connection or a timeout) shows "The task could not be saved. Please try again." and keeps the entered values. Any answer to `GET /tasks` other than 200 with a JSON array, a refused connection or a timeout shows "Tasks could not be loaded. Please try again later." instead of the list; the page itself still answers 200. The website logs the status and the API's body, never shows it.

### Timeouts

- Website → Task API, `GET /tasks` and `POST /tasks`: 5 seconds per call, no retry (a retried `POST` could create the task twice). On timeout or a refused connection the website behaves as for a 503 (texts above).
- Task API → Postgres: connect timeout 3 seconds, statement timeout 5 seconds; on either, or a lost connection, the request answers 503 within 5 seconds and creates no task. The API reconnects on the next request (a pool that checks connections before use), so it serves again without a restart once the database is back.
- `GET /ready` checks the database with the same 3-second connect timeout, below the probe's timeout.

## gitops-app PR

The entry PR (before-merge) applies, in order: `resource postgres`, `uses: postgres` on `taskboard44-api`, `replicas: 2` for `taskboard44-api` in dev, and `env API_URL=http://taskboard44-api` on `taskboard44-web`. Pins, dev only (neither component has a staging instance yet; promotion stays normal, per the non-goals): `taskboard44-api` right after its own merge, `taskboard44-web` after both merge.

After Argo reconciles dev, verify: the postgres resource is ready and the API pods carry `DATABASE_URL`; 2 API pods are ready (`/ready` 200); create a task, restart both API pods, and `GET /tasks` still lists it (AC-001.1); 10 `GET /tasks` all contain it (AC-001.2); the start page lists it and creating "Call Bob" from the page shows it without reload (AC-001.3, AC-001.5). Note for AC-001.8 checked through the exposed host: while every API pod is unready the gateway, not the API, answers 503 with its own body; the JSON 503 body is the API's answer and is tested in the API repo.
