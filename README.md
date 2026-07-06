# Obsidian Vault Template — Agent-Managed Documentation

A template [Obsidian](https://obsidian.md) vault for tracking projects, tasks, ideas, and time-based logs, meant to be maintained mostly by an embedded coding agent rather than hand-written. Copy this repo, open it as a vault, and let the agent build it out around your actual work.

## Setup

1. Clone/copy this repo, then in Obsidian: **Open folder as vault** → select this folder.
2. Install the **Claudian** community plugin: Settings → Community plugins → Browse → search "Claudian" → Install → Enable. (Author: [Yishen Tu](https://github.com/YishenTu).) Claudian embeds Claude Code — or Codex/other coding agents — directly in the vault, using the vault itself as the agent's working directory: file reads/writes, search, bash, multi-step workflows, all from a chat pane in Obsidian.
3. Open a new Claudian chat and, as your **first message**, reference `@Getting Started.md`. That file is written for the agent, not for you — it will ask for your name, have a quick discussion about your current projects, and build out `Projects/`, `Ideas/`, `Tasks.md`, and `Discussions/Open Questions.md` from that conversation. Just answer its questions. It deletes itself once setup is done.

## Why the structure is this granular

Everything in here is deliberately split into small, narrowly-scoped files rather than a few big ones — see `CLAUDE.md` for the exact conventions. It's designed to expand in two directions without ever needing a rewrite:

- **Horizontally** — new projects just get a new folder, no restructuring of existing ones.
- **Vertically** — a project that grows real sub-problems (its own architecture, requirements, deployment story) grows tiered subfolders instead of one file getting longer and longer.

This costs more files and more total words than a handful of long documents would. The trade-off is worth it: a file scoped to one topic stays internally consistent and is cheap to keep accurate, where one big file tends to drift and self-contradict as it's edited over time. It also makes the vault navigable by an agent that doesn't have the whole thing in context — branch by project, then by topic, and the relevant doc is a couple of links away instead of buried in a wall of text.

## One writer, many readers

Don't point multiple different external coding agents at this vault to write into it directly — different agents, different conventions, and the structure above degrades fast into duplicated or contradictory notes.

The intended split:
- **Claudian, in this vault, is the only thing that writes the documentation.**
- For actual project work, use a local, project-scoped agent inside that project's own repo (its own `CLAUDE.md`, its own conventions) to read and write that codebase's docs.
- Then bring Claudian back in and point it at what changed. It reads the updated docs from the project repo and folds the relevant changes into the corresponding vault notes — it doesn't maintain the project's code-facing docs itself, just the vault's record of them.

## What's in here

- `Projects/` — every project, grouped `Work/`/`Personal/`, tiered subfolders for projects with real sub-problems.
- `Tracker/` — daily/monthly/quarterly logs (what happened, when).
- `Ideas/` — a permanent record of things worth trying, kept even if they failed.
- `Discussions/Open Questions.md` — contradictions and unresolved TBDs to confirm later.
- `Tasks.md` — every pending task, mirrored from each project note.
- `Templates/` — the note templates everything above is built from.

Full conventions (frontmatter, linking style, commit format, etc.) are in `CLAUDE.md`. `Home.md` is the in-app entry point once the vault is set up.
