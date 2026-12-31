# Project board: internal portfolio tool for an IT department

**English** · [Українська](README.uk.md)

A web tool for an IT department that runs a dozen internal projects at once: new systems, modules for existing ones,
upgrades and support. On one screen you see the stage of each project, who works on it and what is stuck and why.
The tool also builds the weekly and monthly reports.

> The client and its data are confidential, so the code is not public. All screenshots use demo data: projects, people, vendors and departments are made up.

The screenshots below show the second version of the interface. It is a design that has been approved and is now being moved into the code; the working tool still runs the first version, described further down.

![Dashboard](docs/screens/dashboard.png)

## The problem

Project status lived in a group chat. To answer "where are we with X" someone had to scroll back through messages
or ask the person in charge. The monthly report was put together by hand from those messages, and it was easy to miss
a project that had quietly stopped moving. The coordinator had no single view of who was working on what.

## What it does

**Dashboard.** One row per project: state, lifecycle stage, the state over the last 8 weeks, the deadline,
days without a status update and what the project is waiting for. On top, how many projects are fine, delayed or stuck,
how many blockers are open and which deadlines are close. On the right, open blockers grouped by who we are waiting on,
with the number of days. Rows can be filtered by state, stage and "waiting on", and sorted by a preset or by two levels of your own.
Systems already in support get a separate short table: working or not, last update, what changed.

The state is calculated, not chosen. It depends on how many days have passed since the last status update,
on open blockers and on how close the deadline is. All thresholds are in settings. A manual state is allowed,
but only with a written reason, and the history keeps both values.

**Project map.** The same projects as a graph, grouped by the department they serve. Node colour is the state,
the stage is written under the name, dashed lines are integrations between our own projects. Stuck and delayed projects pulse.

![Project map](docs/screens/project-map.png)

**Project card.** Lifecycle stages, the current blocker with the date it started, status history with "what's next" items,
the state over 8 weeks, the deadline and the passport: customer, contractor, start date. A status is never edited;
a mistake is fixed by a new entry.

![Project card](docs/screens/project-card.png)

**Weekly review.** Once a week the coordinator goes through every project in turn, highest priority and worst state first.
For each "what's next" item from last time they mark done, not done or moved, write what was done and open or close a blocker.
The form shows what the state will be after saving and why. Plan versus actual is visible without a separate meeting.

![Weekly review](docs/screens/weekly-review.png)

**Systems map.** A graph of the organization's systems and how they are connected: integrations, dependencies,
what is part of what. Planned links are dashed. It shares records with the project board, so a change in one shows in the other.

**Reports.** A monthly report is assembled from the statuses for the period. The analyst picks which projects go in,
edits the text and moves a project between sections, while the preview shows the final document. After that the report is
generated as DOCX and PDF and frozen.

![Monthly report](docs/screens/monthly-report.png)

## How it is built

```mermaid
flowchart LR
  B[Browser<br/>local network] --> W[web: pages and forms]
  B --> A[api: graph data]
  W --> S[services<br/>colour, review, reports, access]
  A --> S
  S --> M[models<br/>SQLAlchemy]
  M --> DB[(SQLite)]
  S --> R[DOCX / PDF<br/>report generator]
```

- Python, Flask, SQLAlchemy with Alembic migrations, server-rendered Jinja templates and plain JavaScript.
- Layers: web and api only parse requests and render; the rules live in services; models are just data.
  The colour calculation is a pure function with no database access, so it is easy to test on edge values.
- SQLite now, with PostgreSQL in mind: the database URL is one setting.
- Runs inside a closed network: fonts and libraries are served locally, no CDN.
- 14 separate permissions per user, with 4 ready-made sets (admin, coordinator, member, reader). Access is checked on the server for every route.
- Every change to projects, statuses, blockers and permissions goes into an audit log.
- Backup command: a zip with the database (integrity-checked), attachments and reports, last 30 kept. Restore and upgrade steps are written down.

## Quality

- **246 automated tests** (pytest): colour rules, permissions, migrations, the weekly review, report generation, import.
- 8 schema migrations; each one is rehearsed on a copy of the live database before it runs on the real one.
- A decision log with 21 entries, so it is clear why things work the way they do.
- A start-up lock: the app refuses to start on a second machine while the first one is still running against the same data folder.

## Stack

Python · Flask · SQLAlchemy · Alembic · SQLite · Jinja2 · JavaScript · Cytoscape.js · python-docx · ReportLab · pytest

## My role

All of it. I talked to the team about how they report today, then did the data model, screens, implementation, tests
and deployment notes.
