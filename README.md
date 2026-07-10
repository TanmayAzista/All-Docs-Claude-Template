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
- `Tracker/` — daily/monthly/quarterly/yearly logs (what happened, when), nested `<year>/<quarter>/<month>/<date>.md`.
- `Ideas/` — a permanent record of things worth trying, kept even if they failed.
- `Discussions/Open Questions.md` — contradictions and unresolved TBDs to confirm later.
- `Tasks.md` — every pending task, mirrored from each project note.
- `Templates/` — the note templates everything above is built from.
- `Inbox/` — a mail-model inbox for doc-sync notifications from external Claude Code project sessions, if you wire up the optional MCP servers (see `Inbox/Inbox.md`).
- `Conversations/` — created only when it's first needed: one file per significant vault-meta discussion (decisions about the vault's own structure/tooling), not every exchange.

Full conventions (frontmatter, linking style, commit format, etc.) are in `CLAUDE.md`. `Home.md` is the in-app entry point once the vault is set up.

## Worth reading before you dive in

Every folder here has an index note at its root, and each one exists for a specific reason rather than just being a container. It's worth actually reading them once — they're short, and each one explains the convention it's demonstrating:

- [`Projects/Projects.md`](Projects/Projects.md) — how projects are grouped and status is tracked, and when a project earns tiered subfolders instead of a single note.
- [`Ideas/Ideas.md`](Ideas/Ideas.md) — see below, this one's worth reading closely.
- [`Tracker/Tracker.md`](Tracker/Tracker.md) — why time-based logs (what happened, when) are kept separate from project docs (what a system is).
- [`Discussions/Open Questions.md`](Discussions/Open Questions.md) — why unresolved TBDs get logged centrally instead of silently resolved one way and forgotten.
- [`Tasks.md`](Tasks.md) — why every task is mirrored here instead of only living three folders deep inside a project note.
- [`Inbox/Inbox.md`](Inbox/Inbox.md) — the mail-model convention for cross-project doc-sync notifications, and how to process them.
- `Templates/*.md` — the five templates (Daily, Monthly, Quarterly, Project, Idea) that every note above is instantiated from. Read these once and you've effectively read the shape of everything in the vault.

**Ideas deserve special mention.** Most of what you actually try doesn't start as a project — it starts as "what if I tried X," a scratch spike that might go nowhere. That kind of work doesn't fit neatly into `Projects/` (it's not committed work) but is too easy to lose if it only lives in your head or a throwaway note. `Ideas/` is built specifically for that gap: one file per idea, with a fixed shape (what it is, why it'd probably work, how it's useful, steps, assumptions, what was done, validation), kept **permanently — even if it fails**. That last part matters most: a documented dead end means you don't rediscover the same dead end six months later, and a documented success is a paper trail for why something works the way it does. Since writing one up costs almost nothing and pays off much later, capture the half-formed ones too, not just the ones you're already confident about.
