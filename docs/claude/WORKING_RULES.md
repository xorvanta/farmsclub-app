# Working rules for Claude (all three repos)

The owner's standing rules and the steps Claude must perform on every change. The same file is in the backend
(`docs/claude/WORKING_RULES.md`), the dashboard and the FarmsClub app. Keep the copies identical.

## The three repos
- **Backend**: `paudhewale-dashboard-backend` (Spring Boot 3.2, Java 17, Maven, Flyway, PostgreSQL on Supabase).
- **Dashboard + retail storefront**: `paudhewale-dashboard-frontend` (React Router 7 / Vite, deployed on Vercel).
- **FarmsClub B2B app**: `farmsclub-app` (Expo).
- **Deploy**: the backend deploys through Cloud Build to Cloud Run (`xoms-backend`, asia-south1) on every push to `main`.
  The dashboard is on Vercel (production deploys from the branch set in Vercel). **Claude never merges and never
  pushes to `main`**: the owner merges.
- **Rollback (no code needed)**: Cloud Run → xoms-backend → Revisions → send all traffic to the previous revision.
  Vercel → Deployments → the previous production deployment → Promote / Instant Rollback.

## Before changing anything
1. Read the repo's `CLAUDE.md` (the backend's has the payment-critical seller-balance rules).
2. If an admin setting already does what's asked, tell the owner to use the setting instead of changing code.
3. If a doc asks to change built, working behaviour, first check whether the change is really needed or a doc mistake.
4. Never guess reference data (courier statuses, provider replies, settings). Ask the owner for a real example or export.
5. Work on one branch per repo for the whole session: `feature/pw_dec_changes` in all three repos (the owner's
   working branch from 13 Dec 2026). Never spread the work over several branches, and never create new ones unasked.

## After every change (always, in this order)
1. **Tests for the touched flow and every flow that shares the changed code.** Before pushing anything that touches
   orders, payments, payouts, balances, couriers, migrations or startup, run the **full** backend suite:
   ```
   mvn test -DargLine="-Duser.timezone=UTC" -Db2b.pg.url='jdbc:postgresql://localhost:<port>/<db>?prepareThreshold=0'
   ```
   - Tests named `*PostgresTest` need a real local PostgreSQL. Without `-Db2b.pg.url` they are **skipped silently**.
     In a cloud session, install and start PostgreSQL first (for example `apt-get install -y postgresql` and create
     an empty database). If that isn't possible, say plainly which Postgres tests did not run. Never call a change
     tested when they were skipped.
   - The seller-balance tests in `CLAUDE.md` must stay green. Never weaken a test to make it pass.
   - Read results only from the current run. Never trust stale surefire output.
2. **SQL / migration checks** (any new `V###__*.sql`):
   - Next version: the highest `V` number on `origin/main` **and** on the branch, plus one (others commit too; a
     duplicate version stops the app from starting).
   - Never edit a migration that is already applied. Never backfill or repair past data unless the owner names the entry.
   - Flyway runs during the Cloud Run startup probe (about 4 minutes): any statement over a large table (orders,
     products, ledger) needs its plan checked first. Use plain statements or CTEs, not temp tables.
   - Timestamps are `timestamp without time zone` holding UTC (JVM runs in UTC). In SQL use `NOW() AT TIME ZONE 'UTC'`;
     to show IST use `ts AT TIME ZONE 'UTC' AT TIME ZONE 'Asia/Kolkata'`.
   - Run the migration on a copy of realistic seeded data in a test and on a fresh empty database.
3. **Startup check** (backend): `mvn clean package`, then start the jar against a fresh empty PostgreSQL database
   (env `JWT_SECRET`=any random 48+ chars, `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`; add
   `--spring.datasource.hikari.data-source-properties.ssl=false --spring.datasource.hikari.data-source-properties.sslmode=disable`
   for a local database without SSL). It must log "Started MarketplaceApplication", answer `GET /api/v1/public/health`
   with 200, and log no `ERROR` lines. Stop it by its own PID only.
4. **Frontend**: the build must succeed (`npx vite build` or `npm run build` in the dashboard). Check each new or changed
   screen on a phone width first, then desktop. No screen may break.
5. **Commit and push only when the owner asks.** One commit per repo per task, pushed to the working branch, with the
   attribution line the session gives for commits.
6. **Report to the owner**: what changed and why, test counts (and anything skipped), migrations, startup result,
   and anything the owner must do (settings, merge, deploy).

## Code rules
- Java: use imports, never inline fully qualified class names. Comments describe logic only (no doc names, dates,
  owner decisions or build history).
- Logs: `ERROR` only when code is broken; expected outside failures (provider refusals, dropped DB connections) are
  `WARN`/`INFO`. Logs must be enough to diagnose without a redeploy. Never log secrets, tokens or full personal data.
- Tests never call real couriers, Teleforce, WhatsApp, payment providers or any outside service. Fake them.
- An integration isn't done until one real call to the provider succeeded (the owner does that call).
- Test orders that could reach a real database are numbered TO001, TO002, …
- Security is checked on every build. A seller sees only their own data, everywhere (screens, bots, AI answers, exports).

## UI and copy rules
- Every on-screen error is a clear sentence with no codes. Buyers' payment or order failures point to support.
- Never show "StoreHippo", "old store", "new platform", "legacy" or "native" anywhere users can see.
- No made-up fallback data (GSTIN, phone, bank, ratings): leave it blank.
- Mobile first: phone, then tablet, then desktop. Every screen, control and filter must earn its place.
- Paudhewale sells plants **and** gardening products: never use "plants" as the generic word for what's bought.
- Customer copy: generic, short, no claims (no guarantee, free or 24-hour replacement, safe transit).
- Paudhewale retail and FarmsClub B2B are separate to customers: never link, mention or share prices between them.
- National platform: never build logic, tests or copy around a specific seller, city or pincode from a spec.
- Never change product or category slugs, names or URL structure (already indexed by Google).
- The courier chosen at booking is the only one tried; a refusal shows its reason, never an automatic switch.
- Local delivery has no after-delivery claim window.

## Current state (13 Dec 2026)
- Working branch `feature/pw_dec_changes` (all three repos). It holds everything from `feat/nov28-updates` (backend up to
  `b59520d0`, dashboard up to `dfc3734`) and `feat/nov19-updates` (FarmsClub); the owner merges to `main`.
- Database: Supabase compute Medium (4 GB), connection pool size 50. The Data API is off on purpose: keep it off
  (its "pg_pgrst_no_exposed_schemas" errors in the Supabase log are expected noise).
- Teleforce calling: everything is set from Admin → Integrations → Calling ("Caller sent as", "Phone sent as",
  Test connection). Change those settings before changing code.
- Known slow queries left for later (not urgent): search-suggestion word list (~1.7 s, cached), admin order counts
  (~1.5 s), order outcome flags job (~2.3 s), seller product-card notices (~1.1 s; fix by reading the seller's flagged
  photos once instead of the per-product `LIKE` on `product_image_signal`).
