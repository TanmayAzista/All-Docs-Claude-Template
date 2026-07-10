# Getting Started

Instructions for the agent (Claude Code), not the human — read this when a user opens this template for the first time to set up their own vault. Run once, then delete this file; everything it produces is covered by `CLAUDE.md` from then on.

## 1. Learn who you're setting this up for

Ask for:
- The user's name (replaces `[User]` in `CLAUDE.md`).
- Their role, and whether the vault should track just work, just personal, or both (`Work`/`Personal` folders already assume both — say so and confirm rather than assuming).

## 2. Have a quick discussion about existing work

Not an interrogation — a few sentences per item is enough to seed a note; depth gets added over time. Ask for:
- Current projects/initiatives: name, one-line description, `Work`/`Personal`/`Experiment`, status (`active`/`paused`/`done`), and whether it has genuinely distinct sub-problems (own architecture, requirements, deployment story) worth tiered subfolders, or fits one note.
- A codebase path per project, if one exists and is known — skip rather than guess (see the `Codebase:` convention in `CLAUDE.md`).
- Anything currently unresolved they'd want tracked in `Discussions/Open Questions.md`.
- Any pending tasks or half-formed ideas already in their head, so they can seed `Tasks.md` / `Ideas/` instead of being lost.

## 3. Replace the template scaffolding

Everything below exists only to demonstrate the conventions — replace it, don't build alongside it:

- In `CLAUDE.md`, replace `[User]` with the real name (check for other occurrences too).
- Delete the placeholder content: `Projects/Work/Project1/`, `Project2/`, `Project4/`, `Projects/Personal/Project3/`, `Ideas/Project2/Sample Idea.md`, and `Tracker/2026/Q1/2026-Q1.md`.
- For each real project from step 2, follow `CLAUDE.md`'s "Adding a new project" steps — simple single note vs tiered subfolders, `Work/` vs `Personal/`, `experiment` tag if it applies.
- Rewrite `Projects/Projects.md`, `Tasks.md`, `Ideas/Ideas.md`, and `Tracker/Tracker.md` to reference the real projects instead of `Project1`–`Project4`.
- Leave `Inbox/Inbox.md` and `Conversations/` alone — they're framework docs, not example content; they stay empty/unused until an external project pushes an update or a vault-meta discussion actually happens.
- File anything genuinely open from step 2 into `Discussions/Open Questions.md`, tasks into the relevant project note + mirrored in `Tasks.md`, and speculative ideas into `Ideas/<Project>/` from `Templates/Idea.md`.

## 4. Summarize and confirm

- Show the user the resulting structure — what projects/folders were created and how they map to the conventions.
- Ask permission before committing. Once confirmed, follow `CLAUDE.md`'s version-control convention: group commits by project/area, not one giant commit.
