# TODO Editor

An issue-tracker-like UI for a plain-text TODO.md file — right inside VS Code.

Track tasks in a single Markdown file with the convenience of a real issue tracker: filtering, sorting, sections, priorities, tags, and live sync. The file stays human-readable and diffable; the extension adds a structured layer on top.

![Demo](doc/images/demo.gif)

## Features

- **Activate any `.md` file** as a TODO file — no magic file names or auto-discovery.
- **Rich task syntax** inspired by [todo.txt](http://todotxt.org/): status markers, `(A)`-`(Z)` priorities, `+tags`, `@contexts`, `key:value` metadata, `#id` references.
- **Sidebar tree** showing the heading hierarchy with task counts per section.
- **Webview task table** with status icons, priority badges, tag/context chips, due dates, and IDs.
- **Filter & search** by status, priority, tags, contexts, or free text; search also matches section titles and task descriptions.
- **Sort** by clicking any column header.
- **Drag & drop** tasks between sections directly in the task table.
- **Live sync** — edits in the raw file (by you, a teammate, or an AI agent) appear in the webview within 300 ms.
- **New Task** command with auto-assigned `#id`.
- **Reorder Tasks** command to physically sort task lines in the file (fully undoable).
- **Duplicate ID diagnostics** with squiggles and cross-references.
- **Settings dialog** — visual editor for frontmatter settings (label colors, custom statuses, priority colors) without editing YAML by hand.
- **YAML frontmatter** for label colors, custom statuses, and priority colors (including colorblind-safe palette).
- **Theme-aware** — adapts to any VS Code color theme.

## Task Line Format

```
- [x] (A) Build parser for TODO format +parser @backend due:2026-04-01 #12
```

| Part | Required | Description |
|------|----------|-------------|
| `- ` | yes | Markdown list marker |
| `[x]` | yes | Status: `[ ]` open, `[~]` in-progress, `[r]` in-review, `[x]` done, `[-]` cancelled |
| `(A)` | no | Priority A-Z (A = highest) |
| Title text | yes | Free-form description |
| `+tag` | no | Tag (repeatable) |
| `@context` | no | Context / assignee |
| `key:value` | no | Metadata (e.g. `due:2026-04-01`) |
| `#12` | no | Unique task ID |

Metadata tokens must be grouped at the end of the line. Multi-line notes are supported with 2-space indentation:

```
- [ ] (B) Refactor auth middleware +security @alice due:2026-04-15 #7
  Needs review from legal before merging.
  See also #3.
```

## Getting Started

1. Install the extension.
2. Open any `.md` file in VS Code.
3. Right-click the file in the Explorer and choose **Open as TODO File**, or use the command palette (`Ctrl+Shift+P` / `Cmd+Shift+P` → "TODO Editor: Open as TODO File").
4. The sidebar tree and webview task table will appear.

## Optional: YAML Frontmatter

Add a frontmatter block to define label colors and custom statuses:

```yaml
---
labels:
  bug:     { color: red }
  feature: { color: "#2563eb" }
statuses:
  - { char: b, label: blocked, color: "#dc2626" }
priorities:
  colorblind: true          # red/blue/yellow palette
  A: { color: "#dc2626" }   # or override individual priorities
---
```

See [doc/todo_file_format.md](doc/todo_file_format.md) for the full format specification.

## License

[MIT](LICENSE)
