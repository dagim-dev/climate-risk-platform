# Backlog

One place to see what's waiting, what's in progress, and what's done.
Move a task between sections by cutting and pasting it. New tasks take the next free ID.

## Backlog

### T-011: Move the database from Supabase to Neon

**Do this first.** It's the one important task: finish it before starting anything else in this list.

Supabase pauses free projects after a week without activity and they have to be unpaused by hand (paused 2026-11-23 and again 2026-12-18), which takes the database away from the live site. Neon sleeps when idle but wakes up by itself on the next query.

The app uses Supabase only as plain Postgres 17 (no Supabase Auth, Storage, Realtime or edge functions), so this is a data copy plus a new connection string. The database is about 11 MB (checked 2026-12-24).

1. Create a separate Neon project, `climate-risk`, on Postgres 17 or newer.
2. Copy the `public` schema and data with `pg_dump` / `pg_restore`, including `alembic_version`. Compare row counts on both sides.
3. Neon's connection string ends in `sslmode=require`, which asyncpg does not accept (it wants `ssl=require`), while Alembic's psycopg2 needs `sslmode`. `sync_database_url` only swaps the driver, so handle both.
4. Keep the asyncpg statement-cache settings in `database.py` if using Neon's pooled connection string.
5. Switch `DATABASE_URL` on Cloud Run, then test sign-in, an analysis, saved properties and a PDF download on the live site.
6. Update the docs and privacy page. Keep the Supabase project until the live site has run on Neon without problems, then delete it.

This touches `DATABASE_URL` on Cloud Run and in local `.env`, `backend/app/core/database.py`, `backend/app/core/database_url.py`, `infrastructure/production.env.example`, `scripts/provision-database.sh`, `docs/production-deployment.md`, `README.md`, and the privacy page, which names Supabase as a provider (`frontend/src/app/(site)/privacy/page.tsx`).

Decision to make when building: the Neon region, and a pooled or direct connection string.

### T-002: Review stale-cache age limits per climate source

The cached copy of a climate source is only used when the live fetch fails, and every successful request overwrites it. So the limit is how old a copy we will still show (marked stale) when the provider is down. It's set by `STALE_TTL` in `backend/app/services/climate/source_cache.py`.

Current values (verified 2026-11-08):

- **FEMA flood** (`fema_nfhl_v2`): 30 days
- **Hurricane**, IBTrACS (`ibtracs_v2`): 7 days
- **Wildfire**, WHP + NIFC (`wfigs_whp_v2`): 7 days
- **Heat**, NOAA GSOY DX90 (`noaa_heat_dx90_v2`): 24 hours

Decision to make when building: the new values, and the reasoning for each.

### T-003: Let users delete their own accounts

Today account deletion only happens when a user emails me and I do it by hand. Users should be able to do it themselves, from a delete option in the frontend account area backed by the auth/users endpoints (`app/api/`, `api/deps.py` `get_current_user`).

Deleting an account should also remove the user's saved properties (stored reports) and sign the user out afterwards. Update the privacy policy/contact copy that says to email for deletion.

Decision to make when building: the confirmation step, and hard or soft delete.

### T-004: Trim unused backend dependencies

A smaller Docker image, faster builds and fewer security advisories. The changes are in `backend/requirements.txt` and `backend/app/services/pdf/generator.py`.

What's known so far (checked 2026-11-09):

- **Keep `psycopg2-binary`.** Alembic uses it (`core/database_url.py`).
- **`xhtml2pdf`** is only the fallback when WeasyPrint fails; the Docker image already installs WeasyPrint's system libraries.
- **`python-dotenv` and the direct `requests` pin** look unused in app code (`google-auth` needs `requests`).

Confirm each, remove, run the tests and build the image to check PDFs still render.

Decision to make when building: keep or drop the `xhtml2pdf` fallback.

### T-005: Automate deploy on version tags

Deploys and migrations are done by hand, which is easy to get wrong or forget. Make `.github/workflows/deploy.yml` trigger on `v*` tags, run `alembic upgrade head` before the Cloud Run deploy, and set `APP_VERSION` from the tag (the live `/health` still reports 2.0.0).

Also bump the hardcoded 2.0.0 in `core/config.py`, `ci.yml`, `infrastructure/` and `frontend/package.json`.

Needs GCP and Vercel credentials added as GitHub secrets.

### T-006: Tighten backend CI (ruff, mypy, coverage threshold)

The frontend is linted and type-checked on every push, but the backend only runs tests. Add ruff and mypy, fix what they flag, then add `--cov-fail-under` to the pytest step. This touches `backend/requirements-dev.txt`, a new `backend/pyproject.toml`, `.github/workflows/ci.yml` and the coverage badge in `README.md`.

Decision to make when building: the coverage threshold, and how strict mypy should be.

### T-007: Stream the analysis result

One request waits for everything, including an OpenAI call that can take up to 20 seconds, while most of the data is ready in a few seconds. Show the results as they come in. There are two ways to do it:

- **Simpler:** `/analyze` returns the scores straight away and the summary comes from a second endpoint.
- **Fuller:** Server-Sent Events, with the frontend filling in cards as each source finishes.

This touches `backend/app/api/v1/endpoints/risk.py`, `services/ai/`, `frontend/src/lib/api-client.ts`, `use-address-search.ts` and the dashboard components.

Decision to make when building: two endpoints or SSE.

### T-008: Use the source cache as a real cache

The cache table is only read when a live fetch fails, so every search waits on four slow government APIs. Flood zones and 50-year storm history do not change hour to hour.

In `fetch_with_cache` (`backend/app/services/climate/source_cache.py`), check the cache first and return the row when it is younger than a per-source "fresh" age; otherwise fetch live as now. Keep the existing stale fallback for outages. Related to the `STALE_TTL` review in T-002.

Decision to make when building: the fresh age per source, and whether a fresh cache hit is shown as `ok` with its `as_of` date.

### T-009: Real 2050 heat outlook

The old outlook chart was a straight-line extension of past hot days and was removed. Replace it with real climate-model projections, shown as a range. It's already announced in the header "Next up" panel (`frontend/src/lib/roadmap.ts`), so keep the two in sync.

- **The data** is NASA NEX-GDDP-CMIP6: 35 CMIP6 models, daily BCSD, 0.25°, daily `tasmax`/`tasmin`, historical 1950–2014, SSPs 2015–2100, public S3 bucket `nex-gddp-cmip6` (Thrasher et al. 2022, doi:10.1038/s41597-022-01393-4). Scenarios SSP2-4.5 and SSP5-8.5. Not every model has every variable and scenario (paper's Table 2).
- **The delta method:** per model, days/yr with `tasmax` ≥ 32.2°C in 1995–2014 vs 2041–2060; add each change to the heat station's observed GSOY `DX90` mean over 1995–2014; report the median and 10th–90th percentile across models.
- **Warm nights:** same with `tasmin` ≥ 23.9°C, but GSOY has no matching count, so the observed baseline needs GHCN-Daily `TMIN` (the slow path `heat_data.py` moved away from).
- **Precompute** for the U.S. offline.
- **If the station or model data is missing,** return unavailable; never fall back to the old straight line.

It needs a new source module in `backend/app/services/climate/` (plus an offline precompute script and storage table), and changes to the scoring pipeline (`services/scoring/`, `schemas/risk.py` and `frontend/src/types/risk.ts`), the dashboard heat card, `docs/data-sources.md` and the methodology page. The NASA section in `docs/data-sources.md` (S3 paths, 0–360° longitude, Kelvin, v2.0 file suffixes) is the starting point.

Decisions to make when building:

- Store results per 0.25° grid cell or per station.
- Which models: all available or a vetted subset.
- Whether warm nights ship in the first version.
- Whether the "today" figure is the heat score's 30-year average or the 1995–2014 baseline the delta is added to.

### T-010: Mobile layout polish (globe)

On phones the top of the globe does not load and its sides are cut off. Show the whole globe and tidy the mobile look.

Decision to make when building: how to fix it.

## In progress

Nothing right now.

## Done

Finished tasks, newest first, with the date and the PR or commit.

### T-001: Add a methodology page

The scoring rules and data-honesty rule were only visible in the code. Showing them builds user trust and shows how the model works. For each hazard, the page gives the formula, the source and the known limits, with content from `docs/data-sources.md` and the scorer constants in `backend/app/services/scoring/`. The plan also had it say plainly that the 2030–2050 outlook is a linear projection.

A hard-coded page from the scorer constants (`frontend/src/app/(site)/methodology/page.tsx`), linked from the footer, every score card, Terms and About (About's stale scoring bullets replaced). Playwright test in `tests/e2e/methodology.spec.ts`.

Started: 2026-11-09 · Done: 2026-11-09 · d9d9a3f and 9157dbd on `feature/methodology-page`, merged in ff6e68d into `develop`
