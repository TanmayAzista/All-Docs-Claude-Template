---
type: index
tags: [tracker]
created: {{date}}
updated: {{date}}
---

# Tracker

Time-based logs, separate from project docs. Nested by date: `Tracker/<year>/<quarter>/<month>/<date>.md`, e.g. `Tracker/2026/Q1/2026-01/2026-01-07.md`. Quarters are calendar quarters (Q1 Jan–Mar, Q2 Apr–Jun, Q3 Jul–Sep, Q4 Oct–Dec). Each folder also holds its own rollup note named after itself — `2026.md`, `2026-Q1.md`, `2026-01.md` — summarizing that period.

## Daily workflow

- As docs get edited during the day, append a raw one-liner to today's `## Log` section: `HH:MM — Project: what changed`. No wikilinks in the Log — name projects as plain text so the graph doesn't bloat with same-day noise.
- Editing the same doc again later the same day adds a **new** line; past lines aren't rewritten.
- At day's end, **on explicit request only**, the Log gets reorganized by project into `## Summary`.

## Monthly / quarterly / yearly rollups

- A period's rollup note (`2026-01.md`, `2026-Q1.md`, `2026.md`) is written **on explicit request only** — there's no background process generating these automatically, even on the 1st of a month.
- Month rollups summarize that month's daily logs; quarter rollups summarize that quarter's months; the year rollup summarizes its quarters.
- If your work involves signed-off status reports to someone else, the quarter note doubles as the place those live — see [[2026-Q1]] for the example period.

## Why this is separate from Projects/

Projects/ describes what a system *is* (architecture, requirements, how it works). Tracker/ describes what happened *when* (status over time, what was done in a given period). A project's status line should point at the relevant Tracker note rather than restate it — see how [[Project1]], [[Project2]], etc. cite [[2026-Q1]] instead of duplicating quarterly-report text.

## Index

- [[2026-Q1]] (example period)
