# Plan — Database Security & Optimization

> Stack: **Neon Postgres (free) + Drizzle**, Singapore region · single-restaurant scale

## 0. Free-tier facts we design around

- 1 GB storage · 100 CU-hours/mo · scale-to-zero after 5 min idle (resume ~hundreds of ms)
- ~105 direct connections/compute; built-in pooler (pgbouncer) accepts 10k
- 0.25 CU default (≈1 GB RAM), autoscale to 2 CU free
- No real PITR on free → **we own backups**

Scale reality: ~50–100 bookings/day ≈ 36k rows/year → 1 GB is decades of data. **Storage is a non-issue; only `reservations` grows.**

## 1. Security

### Connections & credentials
- **Two DB roles:**
  - `MIGRATOR_URL` — DDL rights, used only by `drizzle-kit migrate` in CI. **Direct** connection.
  - `APP_URL` — `SELECT/INSERT/UPDATE/DELETE` only, `CREATE` revoked. App can never alter schema even if compromised. **Pooled** connection.
- **TLS enforced** (Neon default). Credentials only in Vercel env vars — never repo, never client bundle, never logs. Rotate on leak/staff change.
- **Pooled connection string** for runtime — it is the direct host with `-pooler` added to the endpoint ID (`ep-xxx-pooler.…`), nothing else changes. Vercel serverless spawns many short-lived functions; direct connections would exhaust the ~105 limit.
- **Direct connection string** for migrations and `pg_dump` — Neon says to use a direct connection for `pg_dump`, schema migrations and other session-dependent work.
- **No direct DB exposure to the browser** — all access through server actions with `getSession()` + role checks.

### Query layer
- **Drizzle parameterizes everything** — no string-built SQL anywhere; raw SQL only via `sql` template with params → SQL injection structurally eliminated.
- **Zod validation** at the server-action boundary before any DB touch.
- **Audit log** table on every admin mutation (who/when/what).

### Data protection
- **PII minimization:** guest name/phone/email kept ≤ **24 months**, then hard-delete or anonymize; immediate delete on guest request (gone from backups within 30 days — see Backups).
- **Environments:** Neon **branches** for dev (10 free/project) — dev tooling never points at prod; prod URL only in prod env vars.
- **Backups:** nightly `pg_dump` run by a GitHub Actions workflow in a **separate private repo**, kept as a workflow **artifact** with `retention-days: 30` (GitHub deletes it automatically; a private repo can set 1–400 days). Never committed as a file — a repo keeps every old version, so deleted guest data would stay readable. Dump uses the **direct** connection string. This is our DR story.
- **Migrations:** generated SQL reviewed in PRs, applied by CI with the migrator role — never `push` against prod.

## 2. Optimization

### Schema & indexes (hot path = `reservations`)

```sql
CREATE INDEX idx_res_active_window
  ON reservations (local_date, starts_at, ends_at)
  WHERE status IN ('pending','confirmed','seated');  -- partial: skips cancelled noise

CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE reservations ADD CONSTRAINT no_overlap  -- last line of defense vs double-booking
  EXCLUDE USING gist (table_id WITH =, tstzrange(starts_at, ends_at) WITH &&)
  WHERE (status IN ('pending','confirmed','seated'));
```

- **`no_overlap`** rejects any booking whose time window overlaps another active booking on the same table (not just an identical start time) and counts `seated` guests. A booking starting exactly when the previous one ends is allowed; cancelled / no-show bookings never block.
- Applied as a **hand-written migration step**: `drizzle-kit generate --custom --name=no_overlap`, paste the SQL above into the empty file, `drizzle-kit migrate` applies it.
- Every reservation stores `ends_at` = `starts_at` + turn duration (`restaurant_config`).
- Store **both** `local_date` (Manila business date) and UTC `starts_at/ends_at` → availability filters by `local_date` with zero timezone math in SQL (index-friendly, no function calls).
- **`staff(email)` unique** for allowlist lookups. Nothing else needs indexes — over-indexing tiny tables only slows writes.

### Availability engine
- Fetch active bookings for the date in **one indexed query**, compute slots in **TypeScript**. Milliseconds at this scale, and the logic is pure/unit-testable (Vitest target) instead of opaque SQL.

### Concurrency (the double-booking fix)
- Booking transaction: `SELECT … FOR UPDATE` on the target table row, then insert, backed by the `no_overlap` constraint above.
- Two guests racing for the last slot → **exactly one wins**; the other gets a clean "just taken" message.
- Integration-tested in M6: N parallel booking attempts → exactly 1 success; plus overlapping (not just identical) start times, including against a `seated` booking → refused.

### Connections & performance
- Runtime = pooled string; transaction pooling still supports `FOR UPDATE` inside a single tx.
- **No keep-alive polling** — each connection resets the 5-min suspend timer; polling would burn the 100 CU-hours. Nightly backup = a few min/day, negligible.
- Compute: 0.25 CU plenty; free autoscale to 2 CU covers Friday-dinner peaks.
- **No data-caching layer** (Redis for data) — config tables fit in function memory; Upstash is for rate-limiting only. Add caching only if `EXPLAIN ANALYZE` shows pain.
- **Observability:** Neon console dashboard + `pg_stat_statements`; `EXPLAIN ANALYZE` on the availability query is part of the dev test loop.

## 3. Bottom line

- **Security** = roles + parameterization + auth-gated paths + audit — not cleverness.
- **Optimization** = one partial index + a DB-enforced no-overlap rule + logic in testable TS.
- Costs $0 on the free tier.
