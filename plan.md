# Dine Reserve System — Master Plan

> Single-restaurant online reservation system. Public booking page + staff admin dashboard.
> Deployed publicly on free tiers. Performance target: mcmaster.com-class speed on low-bandwidth connections.

**Date:** 16 December 2026 · **Status:** Planning complete, ready for M0

---

## 1. Scope

- **Single restaurant** (one venue, one config), not multi-tenant.
- **Public users:** browse availability and book a table — no accounts, confirmation by email.
- **Staff users:** sign in with Google. Two roles ([plan-auth.md](plan-auth.md) §3, Roles):
  - `staff` — manage reservations only.
  - `owner` — everything `staff` can do, plus the staff allowlist, tables, operating hours, closures, settings.
- **$0/month infrastructure** (plus a yearly custom domain, needed for guest emails) — free tiers only, upgrade path documented but not required.
- **Free hosting = school project.** Vercel's free (Hobby) plan is for personal or non-commercial use only; a live restaurant needs a paid plan or another host (§5).

## 2. Tech stack

| Layer | Choice | Why |
|---|---|---|
| App | **Next.js 16 (App Router) + TypeScript (strict)** | One codebase, one deploy, server actions instead of a separate API |
| DB | **Neon Postgres (free) + Drizzle ORM** | Serverless driver, type-safe queries, migrations in git |
| UI | **Tailwind CSS + shadcn/ui** | Fast, professional defaults, tiny purged CSS |
| Auth | **Better Auth + Google OAuth only** | See [plan-auth.md](plan-auth.md) |
| Email | **Resend (free, 100/day · 3k/mo)** | Guest confirmations and cancellations; one daily summary for staff |
| Rate limit | **Upstash Redis (free)** | Auth/booking spam protection |
| Hosting | **Vercel (free Hobby plan)** | Auto deploy from GitHub, HTTPS, preview URLs per PR; non-commercial use only (§5) |
| Errors | **Sentry (free tier)** | Prod error tracking |
| Package mgr | **pnpm** | Fast, strict `node_modules`, single lockfile |
| Lint/format | **Biome** | One tool instead of ESLint + Prettier |
| Tests | **Vitest** (unit) + **Playwright** (e2e) | Availability engine unit-tested; one end-to-end booking flow |
| CI | **GitHub Actions** | lint, typecheck, test, migration check, perf budgets |

## 3. Architecture

```
Browser ── public booking pages (SSR/SSG, SEO)
       └── /admin dashboard (session-protected)
              ↓
   Server Actions / Route Handlers  →  Zod validation + Upstash rate limit
              ↓
   Service layer: availability engine, booking rules, table assignment
              ↓
   Drizzle repos ──→ Neon Postgres (timestamps UTC, business date in Asia/Manila)
              ↓
   Resend (email) · Sentry (errors) · Upstash (rate limit)
```

### Domain model

| Table | Purpose |
|---|---|
| `staff_users` | Google allowlist, roles (`owner` / `staff`) |
| `tables` | Physical tables: capacity, section, active flag |
| `operating_hours` | Per-weekday open/close, break windows |
| `closures` | Holidays, private events, maintenance blackouts |
| `reservations` | Core bookings with status lifecycle |
| `restaurant_config` | Party-size max, booking window, turn duration |
| `audit_log` | who / when / what for admin mutations |
| Better Auth tables | `user`, `session`, `account` (library-managed) |

**Reservation status lifecycle:**
`pending → confirmed → seated → completed` · `pending/confirmed → cancelled | no_show`

### Availability engine (core logic)

1. Generate candidate slots from `operating_hours` for the requested local date.
2. Subtract `closures` overlapping that date.
3. Fetch active reservations (`pending/confirmed/seated`) for that date — one indexed query.
4. Subtract occupied seats/tables per slot, respecting **turn duration** between bookings.
5. Match requested party size against available table capacities.
6. Return free slots; push matching logic to pure TypeScript so it's unit-testable.

### Double-booking prevention

- Booking runs in a DB transaction: `SELECT … FOR UPDATE` on the target table row.
- Exclusion constraint on `(table_id, tstzrange(starts_at, ends_at)) WHERE status IN ('pending','confirmed','seated')` (Postgres `btree_gist`) as last line of defense — rejects **any overlapping** booking on the same table, not just identical start times, and counts `seated` guests. SQL in [plan-database.md](plan-database.md) §2; added as a hand-written Drizzle migration step.
- Every reservation stores `ends_at` = `starts_at` + turn duration (`restaurant_config`).
- Race of two guests on the last slot → exactly one wins; loser gets a clean "just taken" message.
- Verified with a parallel-attempts integration test (M6) that also sends **overlapping** start times, including against a `seated` booking.

## 4. Considerations

- **Timezone:** store UTC instants + a `local_date` (Asia/Manila business date) column; never rely on server local time.
- **PII:** guest name/phone/email retained 24 months (configurable), then deleted/anonymized; immediate deletion on request (gone from backups within 30 days — see Backups).
- **Free-tier cold starts:** Vercel functions and Neon compute suspend when idle → ~1–2 s wake. Accepted trade-off; no keep-alive polling (burns CU-hours).
- **Email limits:** Resend free = **100 emails/day and 3,000/month**, each recipient counted separately; the daily quota resets at midnight UTC (8 a.m. Manila). Transactional only. One guest confirmation per booking, so staff get **one daily summary email** instead of one alert per booking. At ~100 bookings/day that already uses the whole daily limit — a live restaurant at that volume needs a paid email plan.
- **Backups:** nightly `pg_dump` run by a GitHub Actions workflow in a **separate private repo**, kept as a workflow **artifact** with `retention-days: 30` (GitHub deletes it automatically; a private repo can set 1–400 days). Never committed as a file — a repo keeps every old version. Dump uses the **direct** DB connection. No PITR on the free tier.
- **Mobile-first + a11y:** most bookings happen on a phone, one-handed.
- **Idempotency:** booking-link confirm clicks must not create duplicates.

## 5. Deployment topology (all free)

| Service | Purpose | Notes |
|---|---|---|
| GitHub | Source + CI | Push = deploy trigger; a second **private** repo holds only the nightly backup workflow |
| Vercel | App hosting | Function region **`sin1` (Singapore)** — nearest to Manila. Free (Hobby) plan = personal/non-commercial use only → fine for a school project; a live restaurant needs a paid plan or another host |
| Neon | Postgres | Region **Singapore**; branches for dev; pooled connection string for the website (`APP_URL`), direct one for migrations and backups |
| Resend | Email | Own domain verified before launch — until then Resend delivers only to the account owner's address |
| Upstash | Rate limiting | Free tier |
| Sentry | Error tracking | Free tier |
| Google Cloud | OAuth client | See [plan-auth.md](plan-auth.md) |

Custom domain (~$10/yr) is **required** for guest emails; `*.vercel.app` works from day one for the site itself.

## 6. Milestones

| # | Deliverable | Exit criteria |
|---|---|---|
| **M0** | Scaffold + CI + deploy pipeline | Empty Next.js 16 app live on Vercel, Neon connected, CI green on PR (lint, typecheck, test, **size/Lighthouse perf budgets**: 180 KB JS, 300 KB per page) |
| **M1** | Data layer + auth | Schema/migrations/seed incl. the no-overlap rule as a hand-written migration step; Better Auth Google login working; `owner`/`staff` roles; guards on `/admin`; allowlist re-checked on every staff request, removing someone deletes their sessions |
| **M2** | Public booking flow | Date/party-size → slots → confirm → email received at a guest address (needs the verified domain; without one only the Resend account owner receives it) |
| **M3** | Admin dashboard | Day/week calendar; confirm/seat/cancel/no-show; block tables |
| **M4** | Config | Operating hours, closures, table & party-size management (owner only) |
| **M5** | Hardening | Rate limits, Sentry, audit log, backup job (private repo, 30-day expiry), daily staff summary email, e2e test (perf budgets already live since M0) |
| **M6** | Launch | Concurrency test on booking race (identical **and overlapping** times, incl. against a `seated` booking), README + handover docs |

## 7. How the finished system is judged (ISO/IEC 25010)

Judged against the nine product qualities of ISO/IEC 25010:2023, using the codes in the team's requirements document. (The 2023 edition renamed Usability → Interaction capability and Portability → Flexibility.)

| Quality | In plain words | Requirements that cover it |
|---|---|---|
| Functional suitability | Does the job, correctly and completely | G-1 to G-4, A-1, A-2, A-4, M-1 to M-3, Q-6 |
| Performance efficiency | Fast enough, within the free plans' limits | P-1 to P-6 |
| Compatibility | Works with the services it talks to | S-1, S-2, G-5, M-4 |
| Interaction capability | Easy and safe to use, including for people with disabilities | G-7, Q-7 |
| Reliability | Keeps working and recovers when something fails | G-6, G-8, A-3, Q-4 |
| Security | Only the right people see or change things; changes are recorded | S-1 to S-7, M-5, Q-1 to Q-3 |
| Maintainability | Problems are easy to find and fix | Q-5, CI checks from M0, handover notes in M6 |
| Flexibility | The owner can change settings without a programmer | R-1 to R-5 |
| Safety | Avoids harm to people or property | None — the system controls no physical process |

Scoring: each requirement is marked **Pass / Partial / Fail** with its evidence kept beside it (test log, timing, screenshot). A quality passes when every requirement under it passes. People outside the group (classmates, restaurant staff) run the Interaction capability checks.

Auth details → [plan-auth.md](plan-auth.md) · Database details → [plan-database.md](plan-database.md) · Performance details → [plan-performance.md](plan-performance.md)
