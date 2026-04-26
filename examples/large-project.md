# E-Commerce Platform

Multi-team software project with many active tracks — no frontmatter, no custom statuses.
All four built-in statuses in use. Filter by `@person` or `+tag` to focus on your area.

## Backend

### Authentication & Security

- [~] (A) Add OAuth2 social login (Google, GitHub) +auth @alice due:2026-04-10 created:2026-03-01 #3
  Google flow done, GitHub in progress. Callback URL needs update in prod.
- [ ] (B) Implement rate limiting on auth endpoints +auth +security @alice due:2026-04-20 #4
- [x] (A) Implement JWT authentication +auth +security @alice created:2026-01-10 finished:2026-02-01 #1

### API

- [ ] (A) Implement cart and checkout endpoints +api @carol due:2026-04-15 #8
- [ ] (C) API versioning strategy +api @carol #11
- [x] (A) Set up HTTPS and TLS termination +security @bob created:2026-01-10 finished:2026-02-05 #2
- [~] (A) Implement product catalog endpoints +api @carol due:2026-04-01 created:2026-03-01 #7
  GET /products and POST /products done. PATCH and DELETE pending.
- [ ] (B) Set up read replica for analytics queries +db +infra @bob due:2026-04-30 effort:medium #14
- [ ] (B) Implement webhook system for order events +api @bob due:2026-05-01 effort:medium #10
- [ ] (B) Add pagination and filtering to list endpoints +api @carol due:2026-04-20 #9
- [ ] (C) Implement soft-delete pattern for orders +db @bob #15

### Database

- [x] (A) Design and run initial migrations +db @bob created:2026-01-20 finished:2026-02-15 #12
- [ ] (B) Security audit — OWASP top 10 review +security effort:large due:2026-05-01 #5
- [~] (B) Optimize slow product search query +db @bob due:2026-04-05 #13
  Query plan shows sequential scan on products.tags — need composite index.
- [x] (A) Design OpenAPI spec +api @carol created:2026-01-15 finished:2026-02-10 #6

## Frontend

### Core

- [x] (A) Bootstrap React app with TypeScript +frontend @dan created:2026-01-15 finished:2026-02-01 #16
- [x] (A) Set up design system (Tailwind + component library) +frontend +design @dan finished:2026-02-20 #17
- [~] (A) Implement product listing page +frontend @dan due:2026-04-01 created:2026-03-10 #18
  Grid layout done. Filters and pagination are next.
- [~] (A) Build shopping cart UI +frontend @dan due:2026-04-10 #19
  Cart state management with Zustand — basic add/remove working.
- [ ] (A) Build checkout flow (3-step wizard) +frontend @dan due:2026-04-25 effort:large #20
- [ ] (B) Add product image zoom and gallery +frontend +ux @eve due:2026-04-15 #21
- [ ] (B) Implement search autocomplete +frontend +ux @eve due:2026-04-20 #22

### Performance

- [ ] (B) Implement React lazy loading and code splitting +frontend +perf @dan due:2026-05-01 #23
- [ ] (C) Add image CDN and lazy loading +frontend +perf @dan effort:small #24
- [ ] (C) Lighthouse score baseline and performance budget +frontend +perf @eve #25

## Infrastructure

- [x] (A) Provision AWS ECS cluster +infra @bob created:2026-01-10 finished:2026-02-01 #26
- [~] (B) Set up staging environment parity with production +infra @bob due:2026-04-10 #27
  Terraform plan ready — waiting on VPC peering approval.
- [ ] (B) Implement blue-green deployment pipeline +infra +devops @bob due:2026-04-30 effort:large #28
- [ ] (B) Set up centralised logging (CloudWatch → Elasticsearch) +infra +observability @bob due:2026-05-15 #29
- [ ] (C) Cost optimisation review +infra @bob effort:medium #30

## Documentation

- [x] (B) Write API reference docs +docs @carol created:2026-02-01 finished:2026-03-01 #31
- [~] (B) Create developer onboarding guide +docs @alice due:2026-04-15 #32
  Section on local setup done. Deployment and debugging sections outstanding.
- [ ] (C) Record 3 video walkthroughs for key flows +docs @eve due:2026-05-01 effort:large #33
- [ ] (C) Publish public changelog +docs @carol #34

## Backlog

- [ ] Internationalisation (i18n) support +frontend effort:large #35
- [ ] Native mobile app (React Native) +mobile effort:xl #36
- [ ] B2B bulk order portal +backend +frontend effort:xl #37
- [-] Cryptocurrency payment integration +payments #38
  Deprioritised — insufficient customer demand.

## Done (recently)

- [x] (A) Launch closed beta +launch @alice created:2026-03-01 finished:2026-03-20 #39
- [x] (A) Integrate Stripe payment processing +payments @alice created:2026-02-01 finished:2026-03-10 #40
