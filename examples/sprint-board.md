---
labels:
  bugfix:
    color: '#e11d48'
  frontend:
    color: '#2563eb'
  backend:
    color: '#16a34a'
  payments:
    color: '#d97706'
  testing:
    color: '#7c3aed'
  notifications:
    color: cornflowerblue
priorities:
  A:
    color: '#13d3ec'
---

# Sprint 24 — Mar 17 to Mar 28, 2026

Sprint goal: Ship the checkout flow end-to-end and close the top 3 customer-reported bugs.

Labels are defined in frontmatter (colors), but no custom statuses — only the four built-ins are used here.

Team: @alice @bob @carol @dan @eve

## To Do

- [r] (A) Write integration tests for checkout flow +testing @alice sprint:24 estimate:3d #101
- [ ] (B) Add loading skeleton for product images +frontend +testing @eve sprint:24 estimate:4h #104
- [ ] (C) Refactor CartContext to use useReducer +frontend @dan sprint:24 estimate:1d #105

## In Progress

- [~] (A) Implement address validation in checkout step 2 +frontend @dan sprint:24 estimate:2d started:2026-03-24 #106
  Using the postcodes.io API for UK address lookup. Step 1 (email) is done.
- [ ] (B) Fix pagination bug on /products?page=0 +bugfix @bob sprint:24 estimate:2h #103
  Reported in issue #87. Off-by-one in the SQL OFFSET calculation.
- [x] (B) Fix checkout crash on Safari 16 +bugfix @eve sprint:24 estimate:3h finished:2026-03-19 #112
  The issue was `Array.prototype.at()` not available — replaced with bracket notation.
- [x] (A) Implement checkout step 3 — payment form (Stripe Elements) +frontend +payments @dan sprint:24 estimate:2d finished:2026-03-22 #110
- [ ] (A) Add order confirmation email +notifications @carol sprint:24 estimate:1d #102
- [~] (A) Fix "order total mismatch" bug in cart +bugfix @carol sprint:24 estimate:4h started:2026-03-25 #107
  Root cause: discount codes applied twice when cart is re-hydrated from localStorage.
- [x] (A) Create order record in DB on successful payment +backend @carol sprint:24 estimate:1d finished:2026-03-21 #111
- [x] (A) Implement checkout step 1 — contact details form +frontend @dan sprint:24 estimate:1d finished:2026-03-20 #109
- [~] (B) Add Stripe webhook handler for payment_failed events +payments @alice sprint:24 estimate:1d started:2026-03-24 #108
  Handler registered, parsing event payload, retry logic pending.

## Done

- [x] (B) Code review and merge PR #234 (cart persistence) +frontend @alice sprint:24 estimate:2h finished:2026-03-18 #113

## Cancelled / Removed from Sprint

- [-] (C) Explore server-side rendering for product pages +frontend sprint:24 estimate:3d #114
  Moved to sprint 25 — too large to fit and not critical path.
- [-] (D) Update dependency audit report sprint:24 #115
  Bumped to next sprint due to priority shift.
