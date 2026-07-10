---
type: index
tags: [projects]
created: {{date}}
updated: {{date}}
---

# Projects

Index of active and past work, grouped by **project** and by **type** (Work / Personal / Experiment). Status reflects the quarterly reports in [[Tracker/Tracker|Tracker]] where available — treat those as the source of truth over older in-repo docs when they disagree.

## Work — core deliverables

- [[Project1]] — one-line description of what it is and who it's for. Simple project, single note.
- [[Project2]] — one-line description of what it is. Tiered docs under `Work/Project2/{Architecture,Implementation}/`.

## Experiment — evaluations & exploratory spikes

Work-adjacent, but feasibility/evaluation in nature rather than a committed deliverable.

- [[Project4]] — one-line description of what's being evaluated and why.

## Personal — learning & side projects

- [[Project3]] — one-line description.

## Graph view groups

The graph view (`.obsidian/graph.json`) is colour-coded to mirror the grouping above — open the graph and expand **Groups** in the right-hand panel to toggle these:

| Colour family | Type | Projects |
|---|---|---|
| Distinct hues | Work | Project1 (blue), Project2 (teal) |
| Orange (shades) | Experiment | Project4 |
| Green (shades) | Personal | Project3 |
| Purple | Tracker (logs/monthly rollups/quarterly reports) | everything under `Tracker/` |

Experiment/Personal/Tracker use one hue per type (shades within the family) so type reads at a glance. Work gives that up once it has more than a couple of projects — same-family shades get too close to tell apart — so each Work project instead gets its own clearly distinct hue, chosen to avoid clashing with the orange/green/purple used elsewhere. See [[../CLAUDE|CLAUDE.md]] step 6 for how to add a new project's colour group.

## Documentation conventions used here

- **One project = one folder.** Simple projects are a single note named after the project. Projects with genuinely distinct sub-problems get tiered subfolders instead of one monolithic note — see [[Project2]] for the pattern.
- **No generic filenames.** A file named `Architecture.md` collides across projects (Obsidian resolves `[[Architecture]]` ambiguously) and says nothing when found via search. Every doc below a project's index note is titled `<Project> - <Specific Topic>.md`.
- **Contradictions and unresolved questions** are called out inline with a `> [!warning]` callout where found, and logged centrally in [[Discussions/Open Questions|Open Questions]] for later follow-up rather than silently resolved.

## Reference

- [[2026-Q1]] — quarterly reports, the most reliable project-status source in this vault.
- [[Discussions/Open Questions|Open Questions]] — contradictions and things flagged to confirm later.
