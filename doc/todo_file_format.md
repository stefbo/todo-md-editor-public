# TODO File Format

This document specifies the TODO.md file format used by both the [todo-md-editor](https://github.com/stefbo/todo-md-editor-public) VSCode extension (see [Marketplace](https://marketplace.visualstudio.com/items?itemName=stefbo.todo-md-editor)) and the [todo-md-mcp](https://github.com/stefbo/todo-md-mcp) MCP server. It is the single source of truth for parser behavior.

## Line Format

```
- [x] (A) Build parser for TODO format +parser @backend due:2026-04-01 #12
```

### Anatomy

| Part | Required | Description |
|---|---|---|
| `- ` | yes | List marker (Markdown compatible) |
| `[x]` / `[ ]` / `[~]` / `[r]` / `[-]` | yes | Status: done / open / in-progress / in-review / cancelled |
| `(A)` | no | Priority A-Z (A = highest), inspired by todo.txt |
| `Build parser...` | yes | Title text, free-form |
| `+parser` | no | Tag (repeatable, `+tag1 +tag2`) |
| `@backend` | no | Context/assignee/category |
| `due:2026-04-01` | no | Metadata as `key:value` pair |
| `#12` | no | Unique ID for stable references |

### Line Structure: Title Zone and Metadata Zone

A task line has two logical zones:

1. **Title zone** -- free-form text that forms the task description. Tokens like `+`, `@`, or `key:` appearing here are treated as plain text.
2. **Metadata zone** -- a trailing cluster of `+tag`, `@context`, `key:value`, and `#id` tokens at the end of the line.

The metadata zone is identified by scanning tokens from the end of the line backwards. The zone extends as long as each token matches a metadata pattern (`+word`, `@word`, `word:value`, `#number`). The first token (from the end) that does *not* match a metadata pattern ends the zone. Everything before that boundary (inclusive) is the title.

This means metadata must be grouped at the end. You cannot interleave metadata tokens with title text:

```
# Correct -- metadata clustered at end
- [ ] Email the team about the new API +api @stefan due:2026-04-01 #12

# Wrong -- tags scattered in title text will be treated as plain text
- [ ] Email the +api team about @stefan the new API due:2026-04-01 #12
```

### Metadata Keys

Metadata uses open `key:value` pairs. Any `key:value` token in the metadata zone is valid metadata, where the key is lowercase alphanumeric (`[a-z0-9]+`) and the value is everything after the first colon up to the next whitespace. Common keys include:

| Key | Description |
|---|---|
| `due:` | Due date in `YYYY-MM-DD` format |
| `added:` | Date the task was created, in `YYYY-MM-DD` format. Auto-populated when creating tasks. |
| `created:` | Alias for creation date (manual) |
| `started:` | Date work began |
| `finished:` | Completion date |

Custom keys like `effort:large` or `sprint:3` are also allowed. Values may contain colons (e.g. `url:https://example.com`).

### Task IDs

The `#id` token is a stable unique integer identifier. IDs must be positive integers (≥1). IDs can be assigned manually by humans or AI. The VSCode extension warns on duplicates.

### Status Markers

- `[ ]` -- open
- `[~]` -- in-progress
- `[r]` -- in-review
- `[x]` -- done
- `[-]` -- cancelled

### Multi-line Description

Indent continuation lines by 2+ spaces to attach notes or details:

```
- [ ] (B) Refactor auth middleware +security @alice due:2026-04-15 #7
  Needs review from legal before merging.
  See also #3.
```

A task's description block ends at any line with less than 2 spaces of indentation: a new list item (`- `), a heading (`#`), a blank line, or any other un-indented content. Blank lines always terminate the description block, even if followed by indented content. Nested lists inside tasks are not supported.

## Document Structure

### Sections and Headings

Sections are standard Markdown headings (`#` through `######`, levels 1–6). Tasks are grouped under headings to form categories. Heading level determines nesting: a `##` heading is a child of the preceding `#` heading.

```markdown
# Backend

- [x] (A) Set up CI pipeline +devops @stefan due:2026-03-20 #1
- [~] (A) Build REST endpoints +api @stefan due:2026-03-30 #2
  POST /items and GET /items/:id
- [ ] (B) Add rate limiting +api +security due:2026-04-10 #3

# Frontend

- [ ] (C) Design landing page +ui @maria #4
- [-] Drop legacy widget +cleanup #5
```

## YAML Frontmatter

An optional YAML frontmatter block at the top of the file declares labels and custom statuses.

```markdown
---
labels:
  bug:     { color: red }
  feature: { color: "#2563eb" }
  docs:    { color: cornflowerblue }
  infra:   {}
statuses:
  - { char: b, label: blocked, color: "#dc2626" }
  - { char: p, label: paused,  color: orange }
---

# Backend

- [b] Fix auth bug +bug @stefan #1
- [ ] Add rate limiting +feature #2
```

### Labels

Labels enrich existing `+tag` tokens with a display color. Any `+tag` not listed in frontmatter still works normally -- labels are additive.

- Keys are tag names (without `+`).
- `color` accepts any CSS color: named (`red`, `cornflowerblue`) or hex (`#fff`, `#2563eb`).
- `{}` or no value means no custom color.

### Custom Statuses

Custom statuses extend the four built-in brackets with additional single-character options.

| Field | Required | Description |
|---|---|---|
| `char` | yes | Single ASCII character, case-sensitive (any char except the reserved `space`, `x`, `~`, `r`, `-`) |
| `label` | no | Display name (defaults to the char itself) |
| `color` | no | CSS color for the status icon |

Reserved chars (`[ ]`, `[x]`, `[~]`, `[r]`, `[-]`) cannot be overridden. Uppercase `X` is allowed (it is distinct from lowercase `x`). Multi-byte and unicode characters are not supported.

### Commands (Runnable Actions)

The optional `commands` frontmatter section defines named shell commands that appear as buttons on **every** task row in the VSCode extension. This is useful for workflow actions like "plan", "analyze", or "implement" that should be available for any task.

```markdown
---
commands:
  plan: gh copilot suggest "create a plan for: {title}"
  analyze: gh copilot suggest "analyze this task: {title} (id={id}, status={status})"
  implement: gh copilot suggest "implement: {title} +{tags}"
---
```

Each key is the button label; the value is the shell command to run. When clicked, the command is executed in a new integrated terminal. Task data is injected via placeholder tokens:

| Token | Value |
|---|---|
| `{title}` | Task title text |
| `{id}` | Task ID number, or empty string if unset |
| `{status}` | Status string (e.g. `open`, `in-progress`, `done`) |
| `{priority}` | Priority letter (e.g. `A`), or empty string |
| `{tags}` | Space-separated tags (without `+`) |
| `{contexts}` | Space-separated contexts (without `@`) |
| `{details}` | Multi-line description (continuation lines joined with newlines), or empty string |

All defined commands appear as small labeled buttons on hover for every task. If no `commands` section is present, no buttons are shown.

## Design Rationale

- **One line per task** -- scannable, diffable, grep-friendly.
- **Borrows from todo.txt** -- `(A)` priorities, `+tag`, `@context` are well-known conventions.
- **Markdown-native** -- renders as a checkbox list in any Markdown viewer; sections are just `#` headings.
- **Parseable** -- status bracket, priority parens, `+`/`@`/`key:` prefixes and `#id` suffix are unambiguous tokens. The title/metadata zone split eliminates ambiguity with emails, URLs, and natural-language colons.
- **Gracefully degrades** -- a human can ignore every optional field and just write `- [ ] Do the thing`.
