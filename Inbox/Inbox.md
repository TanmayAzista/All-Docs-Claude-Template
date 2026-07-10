---
type: index
tags: [inbox, mcp]
created: {{date}}
updated: {{date}}
---

# Inbox

An actual mail model for cross-project doc-sync notifications: every update from an external project session is **its own file** in this folder, timestamped, with a `status: unread`/`read` frontmatter field — not one shared append-only list. External sessions can't write directly into this vault; the only path in is a purpose-built `obsidian-inbox` MCP server whose one tool, `send_update`, can only create a new message file here. See `CLAUDE.md`'s "MCP access and the Inbox" section for how the servers are wired up.

## For external project sessions

If you've meaningfully updated your project's own docs (README, CHANGELOG, architecture notes, etc.) and this vault likely needs to be reconciled, call the `send_update` tool from the `obsidian-inbox` MCP server:

```
send_update(project: "<Project name>", files: "<file(s) changed>", summary: "<one-line summary of the primary changes>")
```

Example:
```
send_update(project: "Project2", files: "README.md", summary: "added deployment steps now that the service is live")
```

That's the only thing this tool can do — it can't read, write, or delete anything else in the vault, and it can't create more than one message per call. Don't try to update the vault's project notes yourself; you don't have write access to anything else here, and you don't know its conventions. Just call `send_update` and move on.

## Message format

Each message is created automatically as `Inbox/<YYYY-MM-DD HH-mm> - <Project>.md`:

```markdown
---
type: inbox-message
project: <Project>
files: <file(s) changed>
date: <YYYY-MM-DD HH:mm>
status: unread
tags: [inbox]
---

# <Project> — <date>

**Files:** <file(s) changed>

<summary>
```

## For vault sessions (processing the inbox)

When asked to "check the inbox" / "sync docs": find every message with `status: unread`, open the relevant project's `Codebase:` path to see the actual change, reconcile the vault's project note per the usual conventions in `CLAUDE.md` (fold in what changed, flag any contradiction with a `> [!warning]`, log it to `Discussions/Open Questions.md` if genuinely unresolved), then flip that message's frontmatter to `status: read`.

Unlike `Discussions/Open Questions.md`, **processed messages are not deleted** — this is deliberately an archive, not a transient queue. A read message stays as a permanent record of what was flagged and when; the `status` field is just what separates "still needs a look" from "already handled."
