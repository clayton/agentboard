# Agentboard

A file-based kanban board for AI agents. No UI, no database — just markdown files in a directory that any agent can read and manage.

## The problem

When working with AI coding agents, you need a way to track what to do, what's in progress, and what's done. The typical approach — a single `BACKLOG.md` file — breaks down fast:

- The file gets long and hard to scan
- Edits to a big file are error-prone (agent clobbers adjacent content)
- Everything is mixed together — done items, active work, future ideas
- No clear state transitions

## How it works

Agentboard uses the file system as a kanban board:

```
.backlog/
  backlog.md              ← auto-generated index
  README.md               ← conventions (so the agent knows the rules)
  todo/
    feat-dark-mode.md
    bug-login-timeout.md
    epic-onboarding-v2.md
  doing/
    feat-signup-flow.md
  done/
    chore-setup-ci.md
```

- **Each item is its own file** — small, self-contained, cheap to read
- **State = directory** — moving from todo to doing is `git mv`
- **Git is the audit trail** — no need to track dates or changelogs in files
- **The agent is the UI** — ask it to show the backlog, it reads the files and presents them

### Item format

```markdown
---
type: feature
priority: high
created: 2026-03-18
parent: epic-onboarding-v2
---

# Dark mode support

Users want dark mode. Should respect system preference by default.

- Use CSS custom properties
- Check contrast ratios against WCAG AA
```

Frontmatter is minimal: `type`, `priority`, `created`, and an optional `parent` for linking to epics. The body is freeform — whatever context is needed.

### Types

| Prefix | Type |
|--------|------|
| `feat-` | Feature — new functionality |
| `bug-` | Bug — something broken |
| `chore-` | Chore — maintenance, upgrades, cleanup |
| `epic-` | Epic — a group of related items |

### The index

`backlog.md` is auto-generated after every change. It gives a quick overview grouped by status and priority, with epics showing their children. You never edit it by hand.

## Install

Add to your project's `.claude/settings.json`:

```json
{
  "permissions": {
    "allow": []
  },
  "interactiveMentions": {
    "skills": [
      "agentboard:agentboard"
    ]
  }
}
```

Or install it directly:

```bash
claude mcp add-skill agentboard https://github.com/claytonflesher/agentboard
```

## Usage

There are no commands to remember. Just talk to your agent:

- "Show me the backlog"
- "Add a bug for the login timeout issue"
- "Let's work on dark mode"
- "Move dark mode to done"
- "What should I work on next?"
- "Add an epic for the onboarding redesign with three features under it"

The agent reads the `.backlog/` directory, understands the conventions, and handles everything — creating files, moving them between directories, regenerating the index, and presenting status.

### First run

The first time you reference the backlog, the agent bootstraps the `.backlog/` directory structure automatically. No setup needed.

### Example interaction

```
You: what's on the backlog?

Agent:
 Status  | Type    | Priority | Item
---------+---------+----------+---------------------------
 doing   | feature | high     | feat-signup-flow
 todo    | bug     | high     | bug-login-timeout
 todo    | epic    | medium   | epic-onboarding-v2
 todo    | feature | medium   |   feat-welcome-survey
 todo    | feature | low      | feat-dark-mode
 todo    | chore   | low      | chore-upgrade-rails

 Done: 3 items (most recent: chore-setup-ci)
```

## Why this approach

**Small files over big files** — An agent editing line 47 of a 200-line backlog file can break things. Editing a 15-line item file is safe.

**Directories over status fields** — `git mv` is atomic. No parsing, no field updates, no sync issues. `git log --follow` tracks the full history.

**Git over metadata** — Completion dates, state change history, who did what — it's all in git already. Don't duplicate it.

**No UI** — The agent reads files and presents information however makes sense. An ASCII table, a bullet list, a summary sentence. No rendering layer to maintain.

**Convention over configuration** — The `README.md` in `.backlog/` teaches any agent the rules. No config files, no schema definitions, no setup wizards.

## License

MIT
