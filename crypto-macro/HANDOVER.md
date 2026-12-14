# Crypto Macro: project handover

This document gives another AI assistant (or developer) everything needed to
carry on without starting again. Read it alongside `README.md` (setup and
deployment) and `PROJECT_NOTES.md` (a shorter summary).

Last updated: 14 Dec 2026. **Status:** phase 1 of 5 is finished. Phase 2 has
not started.

---

## 1. Original objectives and vision

A personal-use **"macro events for crypto" app**:

- a mobile-first dashboard laid out like the **Forex Factory economic calendar**;
- its **main job is push notifications to the owner's phone** before and after
  high-impact economic events;
- each event carries an **estimated impact score (0–10) for crypto**, mainly
  BTC/ETH futures.

Delivery and constraints:

- **Format:** an installable **Progressive Web App (PWA)** with web push, so it
  works on iPhone (home-screen install, iOS 16.4+) and Android without app
  stores.
- **Audience:** personal use only.
- **Location:** the owner is in the UK, so **every time is shown in
  Europe/London**.

### The original brief (condensed, keeping its wording)

**Data sources**
- **Calendar:** Forex Factory's free weekly feed at
  `https://nfs.faireconomy.media/ff_calendar_thisweek.json` (also `.xml` and
  `.csv`).
  - It's rate-limited: fetch it from the backend at most every few hours,
    cache it, and never let the frontend call it directly.
  - Handle the feed's timezone offsets correctly.
  - It has forecast and previous values but **not actual values**.
- **Prices and derivatives:** Binance public APIs (no key needed), e.g.
  spot/futures klines for BTCUSDT, plus funding rate and open interest.
- **Swappable sources:** keep data sources behind a small interface, so a paid
  calendar provider (especially one that supplies actual values) can be
  swapped in later.

**Phases.** Get each phase working before moving on.

1. **Calendar dashboard.**
   - A backend job fetches and caches the weekly feed and stores events
     (SQLite is fine).
   - The frontend is a Forex Factory-style list grouped by day: time,
     currency, colour-coded impact (red/orange/yellow), event name, forecast,
     previous, actual (when available), and a countdown to the next event.
   - Filters: currency (USD only by default) and minimum impact (high by
     default).
   - Dark mode, readable on a phone.
2. **Push notifications.**
   - Web push with VAPID keys and a service worker. A settings screen to turn
     notifications on and choose rules.
   - Default alerts: 30 minutes and 5 minutes before each high-impact USD
     event, plus a "released" alert when the actual value becomes available.
     **The owner later changed this to a 30-minute alert only by default; see
     §5.**
   - Example: "US CPI in 30 min · Impact 8/10 · Forecast 3.2% · Prev 3.1%".
   - A backend scheduler that won't double-send after restarts.
   - A "send test notification" button.
3. **Baseline impact score (0–10).**
   - Start from Forex Factory's impact level, weighted for crypto relevance.
     USD events such as CPI, PCE, FOMC, NFP and unemployment rank highest.
   - Show the score on each event, with a brief explanation of how it was
     derived.
4. **Historical reaction scoring.**
   - For each recurring event type, look up past release times and measure
     BTC's absolute % move and high–low range over 15, 30 and 60 minutes
     after release, using Binance klines. Calibrate the score per event type
     from those averages.
   - Show "typical BTC move after this event: ±X%" on the event detail view.
   - If historical dates aren't available from the free feed, store every
     week's events going forward, and say what source would be needed for a
     backfill.
5. **Market-context modifier.**
   - Adjust the score using open interest level, extreme funding rates,
     recent realised volatility, and weekends or low liquidity.
   - After release, add a surprise factor (actual vs forecast).

**Guidance**
- Be clear in the UI that the score estimates likely **volatility, not price
  direction**, and isn't financial advice.
- Secrets (VAPID keys etc.) go in environment variables, with a `.env.example`.
- A README covering local setup, deployment (suggest a cheap host that
  supports a persistent background scheduler), and how to install the PWA and
  turn on notifications on iPhone and Android.
- Basic tests for feed parsing, timezone handling and the scoring logic.
- **Process:** before writing code, propose a stack and structure, flag
  problems, and wait for the owner's OK. This was done and approved.

---

## 2. The owner's preferences and requirements

- **Not a developer.** The owner uses **Windows** (their other tools in the
  repo use `.bat` launchers). Keep instructions short and step-by-step.
  Double-click launchers beat command lines.
- **Wants deliverables as a zip file.** After each meaningful change, send a
  fresh zip of the `crypto-macro/` folder. When they ask for "the zip", just
  send the file without extra discussion.
- They asked to move the folder to their Desktop. The cloud assistant can't
  write to their machine, so they download the zip and unzip it to
  `Desktop\crypto-macro`. **Their Desktop copy doesn't update automatically.**
- **Separate GitHub repo:** they wanted one, but the assistant couldn't create
  it (GitHub API 403). See §3.
- **Hosting:** they will buy hosting "when the time comes". Fly.io (London) is
  the chosen option, and the config is ready.
- **Decisions:** they're happy to delegate ("whatever is best"). Give a clear
  recommendation rather than a list of options.
- **Location and Binance:** UK-based; using Binance data is fine.
- Times are always UK time, and the volatility/not-advice disclaimer is
  always shown.

---

## 3. Where the code is

- **GitHub:** repository `jamesleohon-lab/james`, branch
  **`claude/sweet-bohr-fmd4ec`**, folder **`crypto-macro/`**.
- The rest of that repo is unrelated: the owner's Site Monitor and SEO tools
  (`app.py`, `main.py`, `monitor.py`, ...). Don't touch them.
- The `crypto-macro/` folder is self-contained, so it can become the root of
  its own repo unchanged.
- **No pull request has been opened.** Don't open one unless asked.

Commits so far:
1. `Add crypto-macro PWA, phase 1: Forex Factory calendar dashboard`
2. `Add Windows double-click launcher for local runs`
3. `Add project notes and phase 1 screenshots`
4. `Add HANDOVER.md for transferring the project`

---

## 4. Completed so far (phase 1)

- **Feed fetch and cache** (`app/calendar_service.py`):
  - The scheduler refreshes every 4 hours, plus extra runs on Sundays at
    06:10, 18:10 and 23:10 London time to catch the weekly rollover.
  - **Hard floor of 60 minutes between any two fetch attempts, failed ones
    included**, so a rate-limit response never becomes a retry loop.
  - On failure, stored events are left untouched.
  - The raw payload is cached in the `feed_cache` table so it can be
    re-parsed at startup without hitting the network.
- **Parsing** (`app/providers/forexfactory.py`):
  - ISO dates with a US Eastern offset are converted to UTC.
  - Empty strings become `None`.
  - Unknown impact values become `low`.
  - Holidays are flagged as all-day.
  - Malformed rows are skipped. A payload that isn't JSON, or isn't a list,
    raises `FeedError`.
- **Stable event IDs:** `sha1("ff|country|title.lower()|feed_week|ordinal")[:16]`.
  - `feed_week` is the Sunday (US Eastern) that starts the Forex Factory week.
  - `ordinal` separates repeated titles in the same week (e.g. two "FOMC
    Member Waller Speaks").
  - Changing an event's time or values within the same week keeps its ID.
- **Storage** (`app/db.py`, SQLite in WAL mode):
  - `sync_events` upserts a whole snapshot and **deletes** events that
    disappeared from a week the feed covers.
  - It never overwrites a stored `actual` with null (`COALESCE`).
- **History:** every week is kept, so history builds up from the first run.
  The UI can browse past weeks (`week` offset from -104 to +1).
- **API** (`app/api/routes.py`):
  - `GET /api/events?currencies=USD,GBP|ALL&min_impact=high|medium|low|holiday&week=0`
    returns `{now, week_start, events[], next_event, feed{last_success_at, last_error}}`.
    Each event includes UTC `starts_at` plus server-computed `london_date`,
    `london_day`, `london_time`, `london_tz` and `is_past`.
  - `GET /api/currencies`, `POST /api/refresh` (still subject to the floor),
    `GET /api/health`.
  - `GET /api/auth`, `POST /api/login`, `POST /api/logout`.
- **Login:**
  - A single passcode from `APP_PASSCODE`, kept in an HMAC-signed cookie
    (`cm_session`) that lasts 180 days.
  - If `SECRET_KEY` is empty, the signing key is derived from the passcode.
  - With no passcode set, login is disabled (for local use), and a warning is
    logged.
  - The app shell is always public. Everything under `/api/*` needs login,
    except health, auth, login and logout.
- **Frontend** (`web/`, plain ES modules, no build step):
  - Forex Factory-style rows grouped by day, with sticky day headers. The time
    is shown only when it changes, like on Forex Factory.
  - Coloured impact bars; actual/forecast/previous; past rows dimmed; the next
    event highlighted.
  - A countdown card for the next event.
  - Currency chips (multi-select; none selected means ALL) and impact chips
    (High, Med+, All). Both are saved in `localStorage`.
  - Dark by default, with a light toggle.
  - Auto-refresh every 5 minutes and when the app comes back to the
    foreground.
  - A login dialog appears when the API returns 401.
- **PWA:**
  - `manifest.webmanifest`, icons (made by `scripts/make_icons.py` with
    Pillow), and an Apple touch icon.
  - `sw.js` caches the app shell (network first, then cache). It never caches
    `/api/*`. It has **no push handler yet**.
- **Tests:** 22 pytest tests, all passing on 14 Dec 2026. They cover feed
  parsing, the US/UK clock-change gap, storage sync, the rate-limit floor,
  the API filters and login.
- **Tooling:**
  - `start.bat`: Windows launcher. Finds Python 3.10+, makes `.venv`, installs
    requirements, copies `.env`, opens http://127.0.0.1:8000 and runs uvicorn.
  - `scripts/seed_fixture.py`: loads a saved feed file for offline
    development.
  - `Dockerfile` and `fly.toml` (London, always-on, volume at `/data`, one
    machine).
- **Docs:** `README.md`, `PROJECT_NOTES.md`, and three screenshots in
  `docs/screenshots/`.

---

## 5. Important decisions and the reasons for them

| Decision | Reason |
|---|---|
| Python + FastAPI + SQLite + APScheduler in **one process** | The owner already writes Python. One process keeps deployment simple. **It must run as a single worker on a single machine**, or the scheduler runs twice and alerts double up. |
| Plain JS with no build step | Simple to maintain for a non-developer owner, with nothing to rebuild. The owner said "whatever is best". |
| Store UTC, convert to London on the server | Day grouping is right whatever timezone the phone is in, and it can be tested. |
| A 60-minute floor that counts failed attempts | The feed is rate-limited and blocks abusive IP addresses. |
| A delete-on-disappear sync, per feed week | Cancelled or retitled events vanish, as they do on Forex Factory. |
| A passcode login | The app will sit on a public URL. Without one, anyone could subscribe or fire test pushes. |
| **Default alert: 30 minutes before only.** The 5-minute alert is optional and off by default | The owner chose this, because iOS can delay web pushes. |
| "Released" alerts use **option a + c** | (c) An "out now" alert at release time, without the number. (a) A second alert with the actual value from the official **BLS API** (CPI, NFP, unemployment rate) and **BEA API** (PCE, GDP). Both are free and need API keys (`BLS_API_KEY`, `BEA_API_KEY`). FOMC decisions come from the Fed. |
| Historical backfill (phase 4) | Past release dates come from **FRED/ALFRED** (`fred/release/dates`, free key). Release times follow convention: 08:30 ET for CPI, NFP, PCE, GDP and claims; 14:00 ET for FOMC statements. Match these against **Binance 1-minute klines**: bulk files from `data.binance.vision` (no region block; futures from late 2019, spot from 2017) plus the public API for recent data. Also keep storing every week of the feed. The owner approved matching past news dates against historical BTC data. |
| Hosting on Fly.io, `lhr`, 256 MB, `auto_stop_machines = "off"`, `min_machines_running = 1`, 1 GB volume | About $2–5/month, HTTPS included (push needs HTTPS), and the scheduler stays alive. Alternative: a Hetzner VPS with Docker and Caddy. Not bought yet. |
| Provider interfaces in `app/providers/base.py` (`CalendarProvider`, `ActualsProvider`) | The brief asked for swappable sources, especially a future paid calendar with actual values. |

---

## 6. Project structure

```
crypto-macro/
  app/
    main.py              create_app(settings, provider) factory: middleware, routes, static, lifespan
    config.py            Settings from env and .env (DATABASE_PATH, FF_FEED_URL, FEED_REFRESH_HOURS,
                         FEED_MIN_INTERVAL_MINUTES, SCHEDULER_ENABLED, APP_PASSCODE, SECRET_KEY)
    timeutil.py          UTC/London helpers, london_fields()
    db.py                schema (events, feed_fetches, feed_cache) and Database class
    calendar_service.py  refresh_calendar() with floor; restore_from_cache()
    scheduler.py         APScheduler jobs (feed refresh and Sunday rollover)
    auth.py              passcode and signed cookie
    api/routes.py        REST endpoints
    providers/base.py    CalendarEvent dataclass, CalendarProvider, ActualsProvider, IMPACT_LEVELS
    providers/forexfactory.py  feed fetch and parse, feed_week(), stable IDs
  web/                   index.html, app.js, styles.css, sw.js, manifest.webmanifest, icons/
  tests/                 conftest.py (FakeProvider, frozen_now = 2026-10-20 14:00 UTC), 3 test files,
                         fixtures/ff_thisweek.json (week of 18 Oct 2026), fixtures/ff_dst_mismatch.json
  scripts/               make_icons.py, seed_fixture.py
  docs/screenshots/      phase 1 screenshots
  start.bat  Dockerfile  fly.toml  .env.example  requirements.txt  requirements-dev.txt  pytest.ini
  README.md  PROJECT_NOTES.md  HANDOVER.md
```

Run the app with `uvicorn app.main:create_app --factory` from inside
`crypto-macro/`. The module has no top-level `app` object on purpose:
importing it in tests must not create a database.

Code style: short docstrings explaining *why*, type hints, plain `sqlite3`
(no ORM), and one connection per call through `Database.connect()`.

---

## 7. Dependencies and setup

- **Python 3.10+.** The code uses `X | None` and `zoneinfo`. The Dockerfile
  uses Python 3.12. On Windows, `tzdata` is required for zoneinfo; it's
  already listed in `requirements.txt`.
- **Runtime packages:** fastapi 0.156.2, uvicorn[standard] 0.54.0, httpx
  0.28.1, APScheduler 3.11.3, tzdata.
- **Dev packages:** pytest 9.1.1, pillow (icons only).
- **Phase 2 will add:** `pywebpush` (and `py-vapid` for generating keys).
- **Windows:** double-click `start.bat`.
- **Manual setup:** `python -m venv .venv`, activate it,
  `pip install -r requirements-dev.txt`, `cp .env.example .env`, then
  `uvicorn app.main:create_app --factory --port 8000`.
- **Tests:** `pytest` from `crypto-macro/`.
- **Offline development:**
  `SCHEDULER_ENABLED=0`, then `python scripts/seed_fixture.py tests/fixtures/ff_thisweek.json`.
  The fixture is the week of 18 Oct 2026, so browse back to that week in the
  UI.
- **Deployment:** see the README. Use `fly launch --copy-config --no-deploy`,
  create the volume, `fly secrets set APP_PASSCODE=... SECRET_KEY=...`,
  `fly deploy`, and keep one machine.

---

## 8. Known bugs, issues and limitations

1. **Never run against the live feed.**
   - The cloud sandbox's proxy blocks `nfs.faireconomy.media` and
     `fapi.binance.com` (403), so all testing used saved samples.
   - The real field names were assumed from the known format: `title`,
     `country`, `date`, `impact`, `forecast`, `previous`. **Check against the
     real feed on the first live run.**
2. **The owner reported that localhost wasn't working**, before `start.bat`
   existed.
   - The likely cause was the venv activation failing on Windows, so
     `uvicorn` wasn't found.
   - `start.bat` was added to fix this, but **the owner hasn't confirmed it
     works**. Ask for the text in the launcher window if it still fails.
3. **No actual values from the free feed.** The "Actual" column shows "—"
   until phase 2's BLS/BEA provider exists.
4. **One week at a time.** The feed covers the current week only. "Next week"
   stays empty until the weekend rollover. The UI shows a message about this.
5. **A failed first fetch blocks retries for 60 minutes** (by design), so a
   new install that fails once shows an empty calendar for an hour.
6. **Tentative events.** The JSON feed gives no "Tentative" marker. Only
   `impact == "holiday"` rows are treated as all-day. Tentative events may
   show at a placeholder time.
7. **IDs move between weeks.** An event rescheduled into a *different* week
   gets a new ID, and an ordinal can shift if same-title events reorder.
   Acceptable for now. It matters for phase 2, where alerts are keyed on
   event ID.
8. **Partial feeds delete events.** `sync_events` deletes events missing from
   a covered week, so a truncated feed would delete real events. The parser
   rejects empty or non-list payloads, but not a partial list.
9. **Service worker cache.** The cache name is `crypto-macro-v1`; bump it when
   shell files change in a way that matters. Network first means updates show
   up anyway when online.
10. **Logging** is configured with `basicConfig` at module import in
    `app/main.py`.
11. **Not yet done from the brief:** scoring tests (no scoring exists yet),
    XML/CSV feed parsing (JSON only), and push.

---

## 9. Outstanding tasks and planned features

### Phase 2: push notifications (next; the owner said "yes start phase 2" before pausing)

Planned design:

- **VAPID keys** in env: `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`,
  `VAPID_SUBJECT=mailto:...`. They're already commented out in
  `.env.example`. Add a `scripts/gen_vapid.py`.
- **New tables:**
  - `push_subscriptions(id, endpoint UNIQUE, p256dh, auth, user_agent, created_at, last_ok_at)`;
  - `alert_rules` (or a single settings JSON row): currencies (USD),
    min_impact (high), `before_30` on, `before_5` off, `out_now` on,
    `released` on;
  - `sent_alerts(event_id, rule, subscription_id, sent_at, UNIQUE(event_id, rule, subscription_id))`.
- **Scheduler tick every minute:**
  - Work out which (event, rule) pairs are due from the database alone, so
    nothing depends on in-memory state.
  - **INSERT into `sent_alerts` before sending**, so a restart can't resend.
  - Skip alerts more than about 3 minutes overdue (e.g. after downtime).
- **Sending:** use `pywebpush`. On HTTP 404 or 410, delete the subscription.
- **Message format:** "US CPI in 30 min · Impact 8/10 · Forecast 3.2% · Prev 3.1%".
  Leave out the impact part until phase 3 exists.
- **"Out now" alert** at release time.
- **`ActualsProvider` for BLS/BEA:**
  - Poll from release time until the value appears (e.g. every 30 seconds
    for 10 minutes), then write `events.actual` and send the "released"
    alert.
  - Map FF titles to series. BLS: CUUR0000SA0 / CUSR0000SA0 (CPI), CES0000000001
    (NFP), LNS14000000 (unemployment rate). BEA: the NIPA tables for PCE and GDP.
  - Changes in CPI series need computing as the m/m or y/y percentage to
    match FF's format.
- **Frontend:**
  - A settings screen: "Enable notifications" (permission requested from a
    tap, which iOS requires), the rule toggles, and a "Send test
    notification" button (`POST /api/push/test`).
  - `sw.js` gets `push` and `notificationclick` handlers.
  - Endpoints: `GET /api/push/key`, `POST /api/push/subscribe`,
    `POST /api/push/unsubscribe`, `GET/PUT /api/settings`.
- **Tests:** due-alert computation, no duplicate after a simulated restart,
  skipping stale alerts, message formatting.
- **Real-phone testing needs HTTPS**, so the app must be deployed.
  `localhost` works for desktop Chrome only.

### Phase 3: baseline score 0–10
Base on impact level (high/medium/low), multiplied by a crypto-relevance table
keyed on country and title patterns. FOMC/rate decision, CPI/Core CPI, NFP,
PCE and unemployment rate are top. Show the score and a short "why" on each
event, and add tests.

### Phase 4: historical BTC reaction
Use the FRED/ALFRED release dates plus 1-minute klines described in §5 to
compute the mean absolute % move and high–low range at 15, 30 and 60 minutes.
Store them per event type, calibrate the score, and show "typical BTC move:
±X%" in an event detail view (not built yet).

### Phase 5: market context
Pull Binance futures open interest, funding rate (`/fapi/v1/premiumIndex`)
and realised volatility from klines. Adjust the score for weekends and thin
liquidity. Once the actual is known, add a surprise factor from
(actual − forecast) against a typical spread, using fixed thresholds at first.

### Other open items
- Create the separate `crypto-macro` GitHub repo (the owner does this, or
  gives access) and move the folder there.
- Owner to buy Fly.io and deploy.
- Confirm the live feed and local run work on the owner's Windows PC.

---

## 10. Exactly where we left off and what comes next

- **Phase 1** is complete, committed and pushed.
- **Zip:** the owner has a zip of `crypto-macro/`. A fresh zip including this
  handover was sent at the same time.
- **Last owner actions:** they asked for "all the work and info in a zip",
  then for this handover document.
- **Phase 2 status:** they had said "yes start phase 2", then paused to move
  the folder and to report the localhost problem.

**Next steps, in order:**
1. Ask the owner whether `start.bat` runs and whether the calendar fills with
   live data. Fix any parsing differences against the real feed, and update
   the fixtures if the real format differs.
2. Build phase 2 as designed in §9. Run `pytest`, commit to
   `claude/sweet-bohr-fmd4ec` (or the new repo), and send a fresh zip.
3. Help the owner deploy to Fly.io so push can be tested on their phone. Walk
   through the iPhone "Add to Home Screen → open → Enable notifications"
   flow.
4. Then phases 3, 4 and 5 in order, getting each one working before the next.
