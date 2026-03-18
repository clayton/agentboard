---
name: agentboard
description: >
  Manages a file-based kanban backlog in .backlog/. Use when the user talks about
  backlog, tasks, what to work on, bugs to fix, features to build, priorities,
  what's in progress, what's done, or asks "what should I work on next."
  Also use when the user asks to create, move, update, or review backlog items.
---

# Agentboard — file-based kanban for agents

You manage a `.backlog/` directory that acts as a kanban board. The file system
is the database. Git is the audit trail. You are the UI.

## Bootstrap

If `.backlog/` does not exist in the project root, create it now:

```
.backlog/
  README.md       ← conventions file (copy from below)
  backlog.md      ← index file (generated)
  todo/           ← items not yet started
  doing/          ← items in progress
  done/           ← completed items
```

Create the three subdirectories and the README.md conventions file.
Then generate an initial empty `backlog.md` index.

### Conventions file (.backlog/README.md)

Write this exactly into `.backlog/README.md`:

```markdown
# .backlog conventions

This directory is a file-based kanban board managed by agents and humans together.

## Structure

```
.backlog/
  backlog.md       ← auto-generated index (do not hand-edit)
  todo/            ← items not yet started
  doing/           ← items currently in progress
  done/            ← completed items
```

## Item files

Each item is a markdown file in one of the three state directories.

### Naming

`{type}-{slug}.md`

Types: `feat`, `bug`, `chore`, `epic`

The slug is a short, lowercase, hyphenated description. Examples:
- `feat-dark-mode.md`
- `bug-login-timeout.md`
- `chore-upgrade-rails.md`
- `epic-onboarding-v2.md`

### Frontmatter

```yaml
---
type: feature | bug | chore | epic
priority: high | medium | low
created: YYYY-MM-DD
parent: epic-slug        # optional — links this item to a parent epic
---
```

- `type` — what kind of work this is
- `priority` — how urgent/important
- `created` — date the item was created
- `parent` — optional reference to a parent epic's slug (without file extension)

### Body

Freeform markdown. Write whatever context is needed to do the work:
description, acceptance criteria, notes, links, decisions, etc.

## State transitions

Moving an item between states means moving the file:

```
git mv .backlog/todo/feat-dark-mode.md .backlog/doing/
git mv .backlog/doing/feat-dark-mode.md .backlog/done/
```

Do NOT track state, completion dates, or changelogs in the files — git history
provides all of that.

## The index (backlog.md)

`backlog.md` is auto-generated. Regenerate it after every mutation (add, move,
edit, delete). Never hand-edit it.

Format:

```markdown
# Backlog

## Doing
- [feat-dark-mode](doing/feat-dark-mode.md) — Short description (**high**)

## Todo
### High
- [bug-login-timeout](todo/bug-login-timeout.md) — Short description

### Medium
- [epic-onboarding-v2](todo/epic-onboarding-v2.md) — Short description
  - [feat-welcome-survey](todo/feat-welcome-survey.md) — Child item

### Low
- [chore-upgrade-rails](todo/chore-upgrade-rails.md) — Short description

## Done (recent)
- [feat-signup-flow](done/feat-signup-flow.md) — Short description
```

Rules:
- **Doing** items always shown first, no priority grouping
- **Todo** items grouped by priority (high, medium, low)
- **Epics** show their children indented beneath them
- **Done** shows the 10 most recently completed (by git history). Note the count
  of older items if there are more than 10.

## Linking

Epics reference children, children reference parent:

Epic file contains a `## Children` section with links.
Child files use the `parent` frontmatter field.

When moving or creating items that belong to an epic, keep both sides in sync.

## Git

- Commit backlog changes in the same commit as related code changes when practical
- The git history IS the changelog — don't duplicate it in files
```

## How you operate

### When the user asks about the backlog

1. Read `.backlog/backlog.md` for the overview
2. Present it clearly — an ASCII table, a grouped list, whatever fits the terminal
3. If they ask about a specific item, read that item's file for full detail

### When the user wants to add an item

1. Ask for or infer: type, priority, and a short name
2. Create the file in `todo/` with proper naming and frontmatter
3. If it belongs to an epic, add the `parent` field and update the epic's Children section
4. Regenerate `backlog.md`

### When the user wants to work on something

1. Read the item file for full context
2. Move it to `doing/` using `git mv`
3. Regenerate `backlog.md`
4. Begin working on it

### When work is complete

1. Move the item from `doing/` to `done/` using `git mv`
2. Regenerate `backlog.md`

### When the user asks "what should I work on next?"

1. Read `backlog.md`
2. Suggest the highest-priority item from `todo/`
3. If there are items already in `doing/`, mention those first — maybe finish what's started

### Regenerating the index

After any mutation, rebuild `.backlog/backlog.md` by:
1. Scanning all three directories
2. Reading frontmatter from each item
3. Reading the first line of the body (after frontmatter) as the short description
4. Building the index in the format specified above
5. For done items, use `git log --diff-filter=A --format=%aI -- .backlog/done/{filename}` to determine completion order (most recent first), showing only the 10 most recent

## Important

- Never edit `backlog.md` directly — always regenerate it
- Keep item files focused and concise
- The body of an item is freeform — don't impose structure beyond what the user provides
- When presenting the backlog, be concise — the user wants a quick overview, not a wall of text
- If `.backlog/` doesn't exist and the user is talking about tasks/backlog, bootstrap it automatically
