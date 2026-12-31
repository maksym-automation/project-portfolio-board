# Project board: internal portfolio tool for an IT department

**English** · [Українська](README.uk.md)

A web tool for an IT department that runs a dozen internal projects at once. One screen shows the stage of each project, what is stuck and why. The same data goes into the weekly and monthly reports.

> The client and its data are confidential, so the code is not public. Projects, people, vendors and departments on the screenshots are made up.

![Dashboard](docs/screens/dashboard.png)

## The problem

Project status lived in a group chat. To answer "where are we with X" someone had to scroll back through messages, and a project could quietly stop moving without anyone noticing.

## What it does

**Dashboard.** State, stage, deadline and open blockers for every project. The state is calculated from the last update, the blockers and the deadline, so nobody paints a stuck project green.

**Project map.** The same projects as a graph with the links between them.

![Project map](docs/screens/project-map.png)

**Project card.** Stages, the current blocker and the full status history.

![Project card](docs/screens/project-card.png)

**Weekly review.** The coordinator goes through the projects one by one and marks what was done and what was not.

![Weekly review](docs/screens/weekly-review.png)

**Reports.** Weekly and monthly reports are built from the statuses and exported to Word and PDF.

## Stack

Python · Flask · SQLAlchemy · SQLite · Jinja2 · JavaScript · python-docx · ReportLab

## My role

All of it: talking to the team about how they report, data model, screens, code, tests and deployment notes.
