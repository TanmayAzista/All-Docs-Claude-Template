# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

This is not a code repository — it is [User]'s personal Obsidian vault, used to organize every project, sub-project, task, idea, and plan. There is no build/lint/test tooling; "working" here means creating and linking markdown notes correctly.

## Structure

Top-level folders (flat, not PARA — this vault does not use `00 Inbox`/`01 Projects`/etc. numbering):

- **`Projects/`** — every project, grouped into `Work/` and `Personal/` folders, with a third logical type — `experiment` (feasibility tests / exploratory spikes, work-adjacent but not a committed deliverable) — marked via a `tags: [..., experiment]` entry rather than its own folder. See [[Projects/Projects|Projects/Projects.md]] for the index, the full documentation-tiering convention, and the type breakdown.
- **`Tracker/`** — time-based logs: `Daily/`, `Monthly/`, `Quarterly/`. Describes what happened *when*; projects describe what a system *is*. See [[Tracker/Tracker|Tracker/Tracker.md]].
- **`Ideas/`** — a permanent record of things worth trying, one folder per project (or topic), one file per idea from `Templates/Idea.md`, kept even if the idea failed. See `Ideas/Ideas.md` and the "Ideas convention" section below. Quick unshaped scraps can still go straight in `Ideas.md` as a line or two until they're worth their own file.
- **`Discussions/`** — a running log of contradictions found between docs and open questions to confirm with [User] later, so they don't get silently resolved or forgotten. See `Discussions/Open Questions.md`.
- **`Templates/`** — `Daily Note.md`, `Monthly Note.md`, `Quarterly Note.md`, `Project.md`.
- **`Tasks.md`** (vault root) — every pending task across every project, mirrored from each project's own `## Tasks` section, so nothing gets missed by being buried three folders deep. Same idea as `Discussions/Open Questions.md`, for things to do instead of things to ask.

`Home.md` is the vault entry point, linking to `Projects/`, `Tasks.md`, `Tracker/`, `Ideas/`, `Discussions/`.

## Project documentation convention

- **One project = one folder** under `Projects/Work/` or `Projects/Personal/`.
- **Simple projects** (one page's worth of content) get a single note named after the project, e.g. `Projects/Work/NITIN/NITIN.md`.
- **Projects with genuinely distinct sub-problems** (their own architecture decision, requirements doc, deployment story, etc. — not just "a lot of text") get **tiered subfolders** instead of one monolithic note. Example: `Projects/Work/OC14 (SIIAAS)/` has `Architecture/`, `Requirements/`, `Features/`, `Testing/` subfolders, each holding one file per sub-topic (`OC14 - Job System.md`, `OC14 - GPU Management.md`, `OC14 - Callback Framework.md`, ...). `Projects/Work/MDA/` follows the same pattern with `Architecture/` and `Implementation/`.
- **No generic filenames.** Never write a doc named just `Architecture.md`, `Plan.md`, `Overview.md`, etc. — those collide across projects (Obsidian resolves `[[Architecture]]` ambiguously if two exist) and say nothing when surfaced in search or backlinks. Every doc below a project's index note is titled `<Project> - <Specific Topic>.md`.
- A project's top-level note should link out to its status in `Tracker/Quarterly/` rather than restating quarterly-report content inline.

## Conventions

- Project notes start with frontmatter: `type`, `status` (`active`/`paused`/`done`), `area`, `parent` (optional), `created`, `tags`. Sub-docs inside a project's tiered subfolders don't need frontmatter — a `Related:` line with wikilinks back to the parent note is enough.
- Tasks are plain markdown checkboxes (`- [ ] ...`) inside the relevant project or daily note. No task-management or query plugin is installed — don't use Dataview/Tasks-plugin syntax.
- **Every task also gets mirrored into `Tasks.md`** under that project's section, with a link back to the source note. When a task is added, completed, or reworded in a project note, make the same edit in `Tasks.md` in the same pass — don't let the two drift. A completed task gets deleted from both places, not checked off and left behind.
- Link liberally with `[[wikilinks]]`; rely on Obsidian's native backlinks/graph to surface connections instead of duplicating lists across notes. Prefer bare `[[Note Name]]` links over full paths — Obsidian resolves by filename, and bare links survive folder reorganizations.
- **Contradictions between source docs, or unresolved TBDs, get flagged inline** with a `> [!warning]` callout at the point they're found, *and* logged as a line in `Discussions/Open Questions.md` — don't silently pick one version and discard the other's existence.
- **Once a `Discussions/Open Questions.md` entry is resolved, remove it entirely** rather than marking it resolved in place — fold the answer into the relevant project note (that's where it's actually useful) and delete the entry so the log only ever shows what's still genuinely open.
- Only core Obsidian plugins are enabled by design (daily notes, templates, backlink, graph, tags, properties, canvas, bases). Don't suggest community plugins unless asked.
- **Every project or idea note with a real codebase gets a `Codebase:` line near the top** (first line of body, right after the H1), giving the absolute path to the project directory — e.g. `Codebase: \`path/to/project/dir`. Plain text is enough, it doesn't need to be a clickable link. Archived/old projects or not-yet-started ideas may not have one — that's fine, skip it rather than forcing a placeholder. If the path isn't known, ask rather than guessing (explore the filesystem first — the answer is often findable without asking).

## Adding a new project

1. Decide `Work/` or `Personal/`, and whether it's an `experiment` (add that to `tags` if so).
2. Create `Projects/<Work|Personal>/<Name>/<Name>.md` from `Templates/Project.md`.
3. Link it from `Projects/Projects.md` under the right type section.
4. Set `parent` in frontmatter if it's a sub-project of an existing one.
5. If the project turns out to have several distinct sub-problems worth documenting separately, add tiered subfolders under `Projects/<Work|Personal>/<Name>/` rather than growing one note indefinitely — see the OC14/MDA examples.
6. Add a colour group for it in `.obsidian/graph.json` (`colorGroups`, query `path:"Projects/<Work|Personal>/<Name>"`) — pick a shade from the same hue family as its type (blue=Work, orange=Experiment, green=Personal) so the graph view stays consistent. See the legend in `Projects/Projects.md`.

## Logging time-based work

- Daily: `Tracker/Daily/<date>.md` from `Templates/Daily Note.md` (via the Daily Notes plugin).
- Monthly/Quarterly rollups: `Tracker/Monthly/<YYYY-MM>.md` / `Tracker/Quarterly/<YYYY-QN>.md` from the matching template. Quarterly notes double as the place to park the signed-off quarterly reports to April Azista (see `Tracker/Quarterly/2026-Q1.md`, `2026-Q2.md`) — treat a signed-off report as authoritative over older in-repo project docs when they disagree.

## Ideas convention

- One folder per project or topic under `Ideas/` (e.g. `Ideas/OC14/`, `Ideas/VesselFinder Scraper/`); one file per idea inside it, from `Templates/Idea.md`.
- Every idea file has all seven sections: **What is the idea / Why it would probably work / How is it useful / Steps / Assumptions / What was done / Validation.** Fill in what's known now (`What was done`/`Validation` are often empty for a brand-new idea) and come back to update them as the idea progresses.
- An idea's folder does **not** need to link back to a matching `Projects/` note — most ideas start disconnected from any project, and many never become one. Only add a link from the idea to a project note once the idea is actually adopted/in use by that project, not just related to it.
- Failed ideas stay. Set `status: failed` in frontmatter and fill in `Validation` with what happened and why — a failed idea is a permanent, useful record, not something to delete.
- If an idea leads to a follow-up idea (e.g. a scraping approach fails, prompting a "buy the data instead" idea), link them to each other directly rather than only through the project.
- **Most tasks in `Tasks.md` trace back to an idea** — e.g. a "GPU abstraction" task exists because of an idea to try Triton for it. When a pending task has a corresponding idea file, link the task to it (and vice versa). A task can exist without a written-up idea (small, obvious work doesn't need one), but if there's real "why/how/assumptions" reasoning behind a task, that reasoning belongs in an `Ideas/` file, not buried in the task line itself.

## Version control

This vault is a git repo. After making doc updates, **ask whether it's ready to commit** — don't commit unprompted. Once confirmed:
- **Group commits by project/area**, not one giant commit for an unrelated batch of edits. If a turn touched OC14 docs and MDA docs, that's (at least) two commits.
- **Message format**: `[Project] short summary`, e.g. `[OC14] Added deployment docs -- registry, deploy sh`. Use the project/area name as the tag — `[Tasks]`, `[Ideas]`, `[MDA]`, `[Nitin]`, etc. — matching whatever's already in `git log` for consistency.
- Vault-wide convention changes (e.g. `CLAUDE.md`, `Home.md`, template edits) can get their own commit rather than being folded into a project tag.

## Relationship to code-repo READMEs

This vault is the source of truth for architecture, design history, and decision-making — not the READMEs inside the actual code repos (e.g. `mda-deploy`, `SIIAAS-Deploy`). A code repo's README is scoped purely to what an external developer needs to not be blind: workspace layout, setup steps, daily commands, service ports, what's in the repo. It should **not** carry architecture rationale, doc-evolution history, or contradiction notes — that's what the corresponding project note in `Projects/` is for. When a README is found to be stale (describes an old plan that doesn't match the real repo), rewrite it to match reality and keep it lean; don't turn it into a copy of the vault note, and don't have the README reference the vault (an external dev won't have access to it).
