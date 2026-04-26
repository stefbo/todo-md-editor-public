---
labels:
  bug:     { color: "#e11d48" }
  feature: { color: "#2563eb" }
  docs:    { color: cornflowerblue }
  devops:  { color: "#7c3aed" }
  design:  { color: "#d97706" }
statuses:
  - { char: b, label: Blocked, color: "#dc2626" }
---

# My Side Project
- [-] (A) Design the database schema +feature +bug +foo @maria created:2026-03-10 due:2026-04-05 #16
  Considering PostgreSQL with a simple users/posts/comments structure.
  Check out the diagram in /docs/schema.png.

A small personal project tracker with frontmatter labels and custom statuses.
Open with **TODO Editor: Open as TODO File** to see the tree view.

## Active

- [r] (A) Code review: REST API endpoints +feature @maria created:2026-03-20
  PR #47 — waiting on review from @stefan.
- [ ] Implement full-text search +feature effort:large #8
- [b] (B) Build the frontend scaffold +feature @stefan due:2026-04-20 #4
  Blocked on design handoff from Figma — see #12.
- [ ] (B) Fix crash on empty search results +bug +devops +docs @stefan due:2026-04-08 #13
  Reproducible with query "zzz". Null pointer in results handler.
- [~] (C) Write README and contribution guide +docs @stefan #5
  Draft is at docs/CONTRIBUTING.md — needs a review pass.
- [ ] (C) Set up CI/CD pipeline +devops @stefan due:2026-04-30 #6

## Backlog

- [ ] Mobile-responsive layout +design #9
- [ ] Write unit tests for auth module +bug effort:medium #14
- [ ] Add dark mode support +design #7

## Done

- [x] (A) Choose tech stack +feature @stefan created:2026-02-15 finished:2026-02-20 #10
- [x] (A) Register domain name +devops @stefan created:2026-02-15 finished:2026-02-22 #11
- [x] (B) Create initial wireframes +design @maria created:2026-03-01 finished:2026-03-15 #12
- [x] (A) Set up project repository +devops @stefan created:2026-03-01 finished:2026-03-05 #1
