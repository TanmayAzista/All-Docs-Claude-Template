# Tracker

Time-based logs, separate from project docs. Three tiers, one folder each:

- **[[Daily|Daily]]** — one note per day (`YYYY-MM-DD.md`), from the `Templates/Daily Note.md` template via Obsidian's Daily Notes plugin. Freeform — tasks and notes for that day.
- **[[Monthly|Monthly]]** — one note per month (`YYYY-MM.md`), from `Templates/Monthly Note.md`. A rollup of that month's daily notes — what shipped, what's open.
- **[[Quarterly|Quarterly]]** — one note per quarter (`YYYY-QN.md`), from `Templates/Quarterly Note.md`. Doubles as the source-of-truth for any signed-off quarterly/status reports, if that applies to your work.

## Why this is separate from Projects/

Projects/ describes what a system *is* (architecture, requirements, how it works). Tracker/ describes what happened *when* (status over time, what was done in a given period). A project's status line should point at the relevant Tracker note rather than restate it — see how [[Project1]], [[Project2]], etc. cite `[[Tracker/Quarterly/2026-Q1]]` instead of duplicating quarterly-report text.
