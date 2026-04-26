---
labels:
  bug:     { color: "#e11d48" }
  feature: { color: "#2563eb" }
  test:    { color: "#16a34a" }
  devops:  { color: "#7c3aed" }
  docs:    { color: cornflowerblue }
commands:
  echo: echo "title={title} id={id} status={status} priority={priority} tags={tags} contexts={contexts} details={details}"
---

# Run Actions Example

This file demonstrates the `commands` frontmatter section.
All commands appear as small labeled buttons on **every** task row (visible on hover).
Clicking a button runs the shell command in a new integrated terminal,
with `{title}`, `{id}`, `{status}`, `{priority}`, `{tags}`, and `{contexts}` substituted.

Open with **TODO Editor: Open as TODO File** to try it out.

## In Progress

- [ ] (B) Fix null pointer on empty search results +bug @stefan due:2026-04-05 #1
  Reproducible with query "zzz". Null pointer in results handler.
- [~] (B) Refactor authentication middleware +feature @alice due:2026-04-10 #2
  Needs review from legal before merging. See also #5.

## Ready

- [ ] (A) Add rate limiting to REST endpoints +feature @stefan due:2026-04-08 #3
- [ ] (B) Write unit tests for the auth module +test @alice #4
- [ ] (C) Update API documentation +docs #5

## Backlog

- [ ] (B) Set up staging deployment pipeline +devops #6
- [ ] (C) Migrate legacy widget to new component system +feature #7
- [ ] (D) Write changelog entry for v1.1 +docs #8

## Done

- [x] (A) Set up CI pipeline +devops added:2026-03-01 #9
- [x] (B) Add frontmatter label support +feature added:2026-03-10 #10
