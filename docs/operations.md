# Operations

*Written 2026-07-15 by Claude (Opus 4.8), updated 2026-12-29.*

The one-shot infrastructure setup lives in
`docs/design/2026-07-08-phase-1-deploy-runbook.md` (written against the older
`live-playlists-*` service names). This doc is the ongoing side.

## Where failures surface

Nothing here overlaps: each failure has exactly one place that tells you, and
usually a different place where you debug it.

| Failure | Alerts via | Investigate in |
| --- | --- | --- |
| Any exception (api, worker, frontend) | Sentry → Slack | Sentry |
| Upstream API error (Last.fm, Spotify, Ticketmaster, RA, MusicBrainz) | Sentry → Slack | Sentry |
| Postgres / pooler failure | Sentry → Slack | Supabase dashboard |
| Sync step failure | Sentry → Slack | the `sync_runs` row (which step, the failure detail) |
| Worker crash / restart loop | Sentry → Slack | Render logs |
| Worker OOM | Render → Slack | Render |
| Deploy failure | Render → Slack | Render |
| Frontend build failure | Vercel → Slack | Vercel |
| Nightly schedule stops firing | **nothing** - see [Known gaps](#known-gaps) | - |

Sentry tells you something broke; it rarely tells you why. For a failed sync
the row in `sync_runs` has the rest - which step failed, the internal error
detail, and the run's timeline - and the worker log has every attempt.

## Where the logs are

`configure_observability()` (`backend/app/core/observability.py`) sends every
`app.*` record to two places. Both are useful for different things.

- **Render** - the raw stdout of `next-fm-api` and `next-fm-worker`, one stream
  per service. Retention depends on the *workspace* plan, not the service plan.
- **Sentry** (Explore → Logs) - the same records, plus 30-day retention, both
  services searchable together, and the run-up to any error attached to the
  issue as breadcrumbs.

This is deliberate duplication, not a migration: Render captures stdout whether
Sentry exists or not.

Application records remain enabled at INFO, but the `httpx` logger starts at
WARNING. Its INFO request records include complete upstream URLs, and some
upstreams put credentials in query parameters, so those records must not reach
either Render or Sentry. Upstream failures remain visible through the explicit
warnings and exceptions logged by the clients and sync pipeline.

Frontend logs are wired (`consoleLoggingIntegration` in
`frontend/src/sentry.shared.ts` and the three runtime configs) but near-silent,
because nothing in `frontend/src` calls `console.*`. The first one added starts
flowing with no further setup. Vercel's own runtime logs keep 1 hour on Hobby
and 1 day on Pro, which is why Sentry is the better place to look.

## How reporting is wired

- **Sentry reports at WARNING, not its ERROR default.** WARNING is the level
  this codebase logs real failures at - a broken upstream, a failed sync step, a
  missing API key. At the default, almost nothing would be reported.
- **Sync steps report the original exception, not the wrapper.** The
  `_user_facing_errors` funnel (`backend/app/sync/sync_steps.py`) logs with
  `exc_info` *before* re-raising as `SyncStepError`, so Sentry receives the
  real cause and its stack. Distinct causes stay distinct issues instead of
  collapsing into one issue per step. The pipeline deliberately does not log
  the `SyncStepError` again: that would double-report every sync failure, once
  as the real exception and once as the user-facing message.
- **Step timeouts are reported by the pipeline, not the step.** A timed-out
  attempt never reaches `_user_facing_errors` (the step is simply cancelled),
  so `run_sync` (`backend/app/sync/sync_pipeline.py`) logs a warning naming
  the step when it fails by timeout. That warning is the only Sentry-visible
  record of the failure.
- **The api and worker share one DSN**, told apart by the `component` tag
  (`api` / `worker`). One project, two processes.
- **Tracing is off** (`traces_sample_rate=0`) on both sides. It bills per span
  and answers "how slow is this", which is not a question this app is asking.
  Turning it on is also what would link logs to traces.
- **Errors carry the deploy that caused them.** Render sets
  `RENDER_GIT_COMMIT`; Sentry reports it as the release.

## Gotchas

Five things that look like broken wiring and are not.

- **"Dropped N joint-credit suggestion candidates" warnings are the filter
  working, not a failure.** Suggestion syncs drop Last.fm's auto-created
  joint-credit pages ("Turnstile & Blood Orange") from the candidate pool and
  log each batch at WARNING (`joint_credit_keys` in
  `backend/app/sync/suggestion_sync.py`), deliberately clearing the Sentry
  threshold so every dropped name can be reviewed while the filter earns
  trust. Verdicts cache in `joint_credit_verdicts` for 90 days, so each name
  logs when first judged and again when its verdict expires and re-verifies,
  not on every sync; a name repeating sooner than that means concurrent syncs
  raced the cache, which is harmless. A real artist in the list is a false
  positive: either it gains Last.fm tags/MBID on its own, or MusicBrainz is
  missing the artist entity the rescue check looks for; a wrong cached verdict
  can also be cleared by deleting its row. Once the filter has proven itself,
  demote these logs to INFO. Listening-history ingestion deliberately does not
  filter:
  a joint-credit page a user actually scrobbles is often the sole carrier of
  that taste signal, and as a suggestion seed its similar-artist edges rank
  the real constituent artists at the top.

- **Spotify artist-resolution warnings are the resolver abstaining, not a
  failure.** Playlist syncs warn when an artist only resolves fuzzily ("No
  exact Spotify match for ...") and when Spotify search returns nothing
  ("Spotify search found no artist for ..."). Both mean a matched concert
  whose artist contributes no tracks (`backend/app/sync/playlist_sync.py`,
  `_resolve_artist`). A fuzzy row is kept and sticky, so that warning fires
  once per artist ever; a no-result artist gets no row, so its search retries
  and re-warns on every sync of every user it matches for. Reviewing the
  logged name is the action: a wrong fuzzy claim needs its `spotify_artists`
  row replaced by hand (purge the artist's `artist_top_tracks` with it - see
  docs/design/2026-07-06-playlist-plan.md).

- **`onRequestError` never fires under `next dev`.** Frontend server errors only
  report from a production build. Testing with `npm run dev` will show nothing
  in Sentry and prove nothing.
- **Render will not alert on a worker crash loop.** `backend/app/worker.py`
  supervises itself: a crash is caught, logged, and retried in-process, so the
  process never dies and Render sees a healthy service. That `logger.exception`
  clears the WARNING threshold, so Sentry is the crash-loop detector here.
  Render still catches OOM, because the kernel kills the process outright.
- **Frontend stack traces are minified** (`app:///_next/server/chunks/…`) unless
  `SENTRY_AUTH_TOKEN`, `SENTRY_ORG`, and `SENTRY_PROJECT` are set in Vercel.
  `withSentryConfig` skips the source-map upload silently without them, so the
  build succeeds either way and the failure is invisible until you read a trace.

## Runbooks

### The Spotify refresh token expired

**Symptom:** a Sentry issue for `SpotifyAuthError`, and playlist syncs failing
with "Spotify is temporarily unavailable". **Spotify expires refresh tokens
after 6 months**, so this is recurring, not a one-off. The token is
operator-only: users can do nothing but wait.

Two Spotify accounts are involved, and they may be different:

| Account | What it is for |
| --- | --- |
| **App owner** | Owns the app in the Spotify developer dashboard. `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET` come from here. |
| **Bot account** | The account the service runs under: it owns the playlists. Approve access while logged in as this one. |

The refresh token belongs to whichever account approves access, not to the app
owner. If the two differ, the bot account must also be listed under the app's
User Management in the dashboard.

Each environment has its own refresh token, so do this once per environment:

1. In the developer dashboard, logged in as the **app owner**, confirm
   `http://127.0.0.1:8765/callback` is listed under the app's Redirect URIs.
2. Set the app's `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET` in the root
   `.env`. They must match the ones the target environment uses: a refresh token
   only works with the app that issued it.
3. From `backend/`, run:

   ```sh
   uv run python -m cli.spotify_auth
   ```

4. Open the printed URL in a browser logged in as that environment's **bot
   account**. Use a private window if the browser is already logged in as
   another account. Approving as the wrong account still prints a valid-looking
   token, but playlist syncs then fail because that account does not own the
   playlists.
5. Approve. The browser lands on an unreachable `127.0.0.1:8765/callback?code=…`
   page. Copy that whole URL from the address bar and paste it back.
6. The script prints `SPOTIFY_REFRESH_TOKEN=…`. Save it:
   - **Locally**: put it in the root `.env`, then run `docker compose up -d` to
     recreate the containers.
   - **In production**: put it in the Render **`next-fm` env group**, then
     redeploy **both** `next-fm-api` and `next-fm-worker`. Env group changes do
     not reach a running process on their own, and the worker is the one that
     actually writes playlists.

The script requests the `playlist-modify-private` (create and write the
playlists, which are unlisted), `playlist-modify-public` (write access to any
playlist still flagged public on the bot account), and `playlist-read-private`
(list the bot's own playlists for the orphan audit) scopes. Scopes are baked
into the refresh token, so widening them means re-running this flow, not just
editing the code.

### Event sources: Ticketmaster quota, RA breakage

Concert data comes from two sources with different failure profiles
(`docs/design/2026-08-09-multi-source-event-ingestion.md`):

- **Ticketmaster** (official, keyed): the free Discovery API tier allows
  5000 requests/day and 5 req/s. The client throttles below the rate limit
  and retries the occasional burst 429 after a short backoff; quota
  exhaustion surfaces as `TicketmasterApiError` 429s that survive the
  retries, the affected artists are counted `failed` in the step summary
  and retried on the next sync, so a brief overrun heals itself. Budget:
  event feeds batch up to ten resolved artists per request, plus pagination;
  Ticketmaster identity searches remain one request per unresolved artist but
  run only on first contact and weekly after a miss. A *persistent* 429 stream
  means the nightly volume outgrew the tier: request a rate increase from the
  Ticketmaster developer portal.
- **RA** (unofficial, keyless): the client speaks the GraphQL endpoint behind
  ra.co, batching up to ten identity searches or event feeds into one request
  with GraphQL aliases. It can change shape or start blocking without notice.
  Occasional `RaApiError`s are expected weather; only a sustained failure rate
  is worth investigating. Confirm with a manual query (the exact requests live
  in `backend/app/clients/ra.py`); if the schema moved, update the queries; if
  Cloudflare is blocking, revisit the User-Agent and request interval. Events
  keep serving from the last successful sync while the RA pass fails -
  Ticketmaster coverage is unaffected.

### A sync is failing for one user

Sentry names the exception; the `sync_runs` table has the run. From the Supabase
SQL editor (or `psql`):

```sql
select trigger, status, created_at, finished_at, error, steps
from sync_runs
where user_id = '<user id>'
order by created_at desc
limit 5;
```

`steps` is the per-step progress the user saw, `error` the internal detail of
the failing step's last attempt. Retries are capped at 3 per step (the worker
log has each attempt), with `SpotifyAuthError` and `LastfmPrivateDataError`
marked non-retryable, so a permanent failure means the cause is real and not
transient. A run stuck at `running` with a `heartbeat_at` older than five
minutes belongs to a worker that died; the next worker reclaims it on its own.
Finished runs are pruned after 30 days (each user's latest is kept).

### Syncs are not starting

`POST /me/sync` only queues a row (`status = 'queued'`); the worker picks it
up within a second. If the card sits on the first step with nothing happening,
the worker isn't running or can't reach the database - check the
`next-fm-worker` logs on Render for "Claimed sync run" lines and for "Sync lane
failed" errors. The worker's SQLAlchemy pool counts against the Supabase pooler
budget alongside the api's: at most about six connections in use at peak (two
manual lanes plus the nightly loop, each with a step session and a short
heartbeat/progress session).

### Seeding cities in a new environment

The `cities` table is seeded manually, once per environment - deploys do not
seed (the predeploy runs migrations only), and neither does `docker compose up`.
The seed downloads the current GeoNames dumps and upserts every city, so
re-running the same command later refreshes stale city data.

From `backend/`, with `DATABASE_URL` pointing at the target database:

```sh
uv run python -m cli.seed
```

- **Locally**: the default `.env` already points at the Supabase CLI Postgres
  (or use `docker compose run --rm api uv run python -m cli.seed`). After a
  `supabase db reset`, the table is empty again - re-run the seed.
- **In production**: run it from your machine with `DATABASE_URL` set to the
  Supabase pooler URL from the Render **`next-fm` env group**. Migrations must
  have run first (the table has to exist); city picking and matching are empty
  until this has run once.

## Known gaps

- **A nightly schedule that stops firing alerts nobody.** Nothing throws, so
  nothing reports. The worker logs "Nightly dispatch scheduled for ..." at
  startup and a "Nightly dispatch: N synced, ..." summary after each run, so the
  check is a log search. Sentry's Cron Monitors would close this natively:
  `dispatch_nightly_syncs` checks in each night, and Sentry opens an issue when
  a check-in fails to arrive. Deliberately not wired yet.
- **Supabase's own health** has no alert path. Its failures surface only as
  exceptions in the backend, which is enough in practice - the July 2026 pooler
  outage would have hit Slack as `EMAXCONNSESSION` errors.

## Dashboard configuration

Not in the repo; recorded here so it can be rebuilt.

**Sentry** (org `next-fm`, free Developer plan - 5k errors/month, 5GB logs,
30-day retention). Two projects, because a project maps to a deployed codebase
and not to a service you depend on. Supabase gets none.

| Project | Platform | Covers |
| --- | --- | --- |
| `backend` | FastAPI | `next-fm-api` **and** `next-fm-worker` |
| `frontend` | Next.js | the Vercel app (browser, server, edge) |

One issue alert spans both projects and posts to Slack, triggering on: a new
issue is created, a resolved issue becomes unresolved, an issue escalates. The
regression trigger matters - without it, resolving an issue mutes it forever.
Each project also keeps Sentry's default email alert for high-priority issues, a
subset of the above.

**The alert is scoped to `environment:production`.** The api/worker tag events
via `SENTRY_ENVIRONMENT` on Render; the frontend sets `environment` from
`NEXT_PUBLIC_VERCEL_ENV` in `sentry.shared.ts`. That explicit frontend tag is
what makes one combined rule possible: left to its default the SDK tags Vercel
events `vercel-production` / `vercel-preview`, which does not match the backend's
`production`, and a Sentry issue alert filters to a single environment - so no
one value would cover both projects' production at once. Normalizing the frontend
to `production` / `preview` lets a single `environment:production` filter cover
api, worker, and frontend prod while leaving previews out. Preview errors still
land in Sentry for debugging; they just do not alert.

Sentry's environment filter lists every environment it has ever ingested and
never prunes them, so stale values linger there - `vercel-production`,
`vercel-preview` (the SDK's old default, superseded by the above) and any one-off
like `prod`. Pick `production`; ignore the rest.

**Render**: notification destination Slack, default "Only failure
notifications". Env group `next-fm` holds `SENTRY_DSN` and `SENTRY_ENVIRONMENT`;
`SENTRY_ORG`/`SENTRY_PROJECT` are not needed, as Python has no source maps and
the DSN carries its own routing.

**Vercel**: notifications on for failed deploys. Env vars
`NEXT_PUBLIC_SENTRY_DSN` (public by design - it ships in the browser bundle;
do not mark it sensitive) plus `SENTRY_ORG`, `SENTRY_PROJECT`, and
`SENTRY_AUTH_TOKEN` (a real secret - mark it sensitive). The environment tag
comes from `NEXT_PUBLIC_VERCEL_ENV`, a Vercel system variable exposed
automatically per deployment, so no env var holds it by hand.
