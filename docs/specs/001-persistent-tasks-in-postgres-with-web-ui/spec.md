---
spec_id: 001-persistent-tasks-in-postgres-with-web-ui
title: Persistent tasks in Postgres with web UI
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres with web UI

## Problem

The taskboard44 Task API keeps tasks in memory: every restart or redeploy of the API loses all tasks, and several running instances would each show a different list. Only clients that speak HTTP/JSON can use it, because the website shows nothing but the starter page. People who want to write down what they have to do cannot rely on the system yet. Durable storage and a page for seeing and creating tasks make taskboard44 usable as a task board.

## Stories

As a task board user, I want the tasks I created to still be there after the system restarts or is redeployed, so that I can rely on the board.
**Repos:** taskboard44-api, taskboard44-gitops

As a task board user, I want to see all tasks on the website, so that I do not need an API client to read my list.
**Repos:** taskboard44-web, taskboard44-api

As a task board user, I want to create a task with a title and an optional due date on the website, so that I can write down what I have to do in the browser.
**Repos:** taskboard44-web, taskboard44-api

## Acceptance criteria

- **AC-001.1** Given a task was created with `POST /tasks` `{"title": "Buy milk", "due_date": "2027-01-31"}`, when every instance of the Task API is restarted (or redeployed) and a client then sends `GET /tasks`, then the response is 200 and contains that task with the same `id`, `title` and `due_date` as returned at creation.
- **AC-001.2** Given the Task API runs with 2 instances, when a task is created through one request and `GET /tasks` is sent 10 times, then every response contains that task, whichever instance answers.
- **AC-001.3** Given three tasks exist, one with due date "2027-01-31" and two without, when a person opens the website's start page, then it lists the three task titles in creation order, shows "2027-01-31" next to the first and "No due date" next to the others.
- **AC-001.4** Given no task exists, when a person opens the website's start page, then it shows the text "No tasks yet" and the form for creating a task.
- **AC-001.5** Given the start page is open, when a person enters the title "Call Bob", optionally picks a due date, and submits the form, then the new task appears in the list without a manual page reload, the form is cleared, and a following `GET /tasks` on the Task API contains a task with title "Call Bob" and the chosen due date (or `null`).
- **AC-001.6** Given the start page is open, when a person submits the form with an empty title, a title of only spaces, or a title longer than 200 characters, then the page shows an error message at the title field, keeps the entered values, and no task is created.
- **AC-001.7** Given the Task API is not reachable from the website, when a person opens the start page, then the page loads and shows "Tasks could not be loaded. Please try again later." instead of the list; and when a person submits the form in that state, then it shows "The task could not be saved. Please try again." and keeps the entered values.
- **AC-001.8** Given the database is not reachable, when a client sends `GET /tasks` or `POST /tasks` to the Task API, then the response is 503 with a JSON error body, no task is created, and once the database is reachable again the tasks created before the outage are listed unchanged.

## Non-goals

- Reading, editing, completing or deleting a single task, on the website or in the API.
- Filtering, sorting options, search or paging of the list.
- Users, login, access control and per-user task lists: everyone who can reach the website sees and creates every task (A10).
- Moving tasks that exist in memory at the switch into the database (they are lost on the next restart anyway).
- Database backups and restore (a later spec).
- Making the feature available in staging or prod beyond what normal promotion does; this spec adds no environment limit.

## Assumptions

- **A1** The existing Task API contract stays as it is: `/tasks`, fields `id`, `title`, `due_date`, title 1 to 200 characters after trimming, `due_date` as `YYYY-MM-DD` or `null`, 422 on invalid input (other option: change the contract along with the storage; affects AC-001.1, AC-001.5, AC-001.6).
- **A2** The website's start page (`/`) is the task page: list above, create form below, replacing the starter content (other option: a separate `/tasks` page; affects AC-001.3, AC-001.4, AC-001.5).
- **A3** The list shows all tasks in creation order, oldest first, as the API returns them (other option: newest first or by due date; affects AC-001.3).
- **A4** Due dates are shown as `YYYY-MM-DD` and tasks without one show "No due date"; the form uses the browser's date picker, so only valid calendar dates can be entered (other option: a localized date format; affects AC-001.3, AC-001.5).
- **A5** The website checks the title (1 to 200 characters after trimming) before sending and also shows the API's 422 for the same field, so both paths give the same message (other option: rely on the API's 422 alone; affects AC-001.6).
- **A6** UI texts are in English with the wording in AC-001.4 and AC-001.7 (other option: German or other wording; affects AC-001.4, AC-001.7).
- **A7** The database is one Postgres database per environment, declared as a resource of the system and used only by the Task API; the website talks only to the Task API (other option: the website reads the database directly; affects AC-001.1, AC-001.2, AC-001.8).
- **A8** A database outage gives 503 with a JSON error body, and the API reports itself not ready while the database is unreachable (other option: 500; affects AC-001.8).
- **A9** Duplicate titles stay allowed, as in the API today (other option: reject duplicates; affects AC-001.5).
- **A10** No login: anyone who can reach the website or the Task API in an environment can see and create every task, as with the API today; login is a later spec (other option: require login now; affects AC-001.3, AC-001.5) (decided by the user 2026-12-13).

## Notes for the architect

- Declaring the database as a postgres resource and giving the Task API `uses: [postgres]` injects `DATABASE_URL` / `PG*`; the website needs the Task API's in-namespace address as configuration.
- The API spec 001 (in-memory) lists durable storage as a non-goal and its AC-001.6 ("no task since the service started" gives `[]`) no longer holds once tasks persist; the API's component spec derived from this plan should supersede it.
- Once storage is shared, the API may run more than one replica (AC-001.2 needs 2 in the test).

## Open questions

- ~~The website and the Task API have no login: anyone who can reach the website in an environment can see and create all tasks. Is that acceptable for this spec? (suggested: yes, the same as the API today; login is a later spec; affects AC-001.3, AC-001.5)~~ Answered 2026-12-13: yes, see A10 and Non-goals.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-13 created
- 2026-12-13 priority P1 proposed: P1: normal bug or feature
- 2026-12-13 open question on access answered (no login, accepted): A10 added, non-goal clarified
- 2026-12-13 approved
- 2026-12-13 building
- 2026-12-13 done
