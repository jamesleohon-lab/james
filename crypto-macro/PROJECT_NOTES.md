# Crypto Macro: project notes

What has been built so far, the decisions behind it, and what comes next.
For setup and install steps see `README.md`.

## The idea

A personal app, laid out like the Forex Factory economic calendar. Its main
job is to send push notifications to your phone before and after high-impact
economic events. Each event gets an estimated impact score for crypto (mainly
BTC/ETH futures).

- **Platform:** an installable web app (PWA) that works on iPhone and Android
  without an app store.
- **Time zone:** all times are shown in UK time (Europe/London).

## Where the code lives

- **GitHub:** repo `jamesleohon-lab/james`, branch `claude/sweet-bohr-fmd4ec`,
  folder `crypto-macro/`.
- **Separate repo:** you asked for a separate repo, but Claude can't create
  GitHub repos from its session. If you create an empty `crypto-macro` repo,
  the folder can move there unchanged.

## Decisions made

| Topic | Decision |
|---|---|
| Backend | Python 3.12, FastAPI, SQLite. The background scheduler runs in the same process. |
| Frontend | Plain HTML/CSS/JavaScript with no build step, installable as a PWA. |
| Times | Stored in UTC, always shown in UK time. |
| Calendar source | The Forex Factory weekly feed, fetched by the backend only. Fetches are every 4 hours plus a few extra on Sundays, and never less than 60 minutes apart. |
| Login | A single passcode from an environment variable (`APP_PASSCODE`). |
| Alert timing | Default alert 30 minutes before each event, because iPhone can delay notifications. A 5-minute alert will be an option, off by default. |
| "Released" alerts | An "out now" alert at release time (option c), then a second alert with the actual number from official US sources: BLS for CPI, NFP and unemployment, BEA for PCE and GDP (option a). Both need free API keys. |
| Historical scoring | Match past release dates from FRED/ALFRED (free) against historical BTC 1-minute data from Binance (`data.binance.vision` plus the public API). |
| Binance access | Fine, since you're in the UK. |
| Hosting | Fly.io, London region, one always-on machine with a 1 GB volume (about $2–5/month), bought when you're ready. `fly.toml` and the `Dockerfile` are already in place. |

## Limits found during planning

1. **No actual values in the feed.** The free Forex Factory feed has forecast
   and previous values only, so "released" alerts need the BLS/BEA source above.
2. **Surprise factor (phase 5).** It needs actual values, and calibrating it
   against history would need past consensus forecasts, which have no free
   source. It will start with fixed thresholds.
3. **Current week only.** The feed covers just this week. Next week's events
   appear when the feed rolls over at the weekend, which is why there are
   extra fetches on Sundays.
4. **Clock changes.** The US and UK change clocks on different dates, so for a
   few weeks a year US data comes out an hour earlier in UK time. This is
   handled and tested.
5. **iPhone push.** Needs iOS 16.4 or later. The app must be added to the home
   screen from Safari and opened from there. Notifications can occasionally
   arrive late.
6. **Always-on server.** Alerts need the server running all the time, so free
   hosting tiers that go to sleep won't work. Run exactly one server, otherwise
   every alert is sent twice.

## Phase status

### Phase 1: calendar dashboard (done)

- **Fetching:** the backend fetches and caches the weekly feed with a
  rate-limit floor. If a fetch fails, the stored events are kept.
- **Storage:** events are saved in SQLite with stable IDs. Repeated titles in
  the same week (e.g. "FOMC Member Speaks") get their own IDs. Rescheduled
  events keep their ID. Events dropped from the feed are removed.
- **History:** every week is kept, and you can step back through past weeks.
- **Dashboard:** grouped by day; shows time, currency, coloured impact
  (red/orange/yellow) and actual/forecast/previous, plus a live countdown to
  the next event.
- **Display:** filters for currency (USD by default) and minimum impact (high
  by default), saved on the device. Dark mode by default, with a light toggle.
- **App setup:** passcode login, PWA manifest, icons, and a service worker
  that caches the app so it opens offline.
- **Windows launcher:** `start.bat` sets everything up and starts the app on
  http://127.0.0.1:8000.
- **Tests:** 22 automated tests, all passing, covering feed parsing, clock
  changes, storage and the API.

**Not yet verified:**
- **Live feed:** the app hasn't fetched the real Forex Factory feed yet,
  because Claude's cloud machine is blocked from reaching it. All testing used
  a saved sample of the feed.
- **Your machine:** the first live fetch will happen when you run the app on
  your computer.
- **Your earlier error:** you reported that localhost wasn't working. The
  `start.bat` launcher was added to fix the most likely cause. If it still
  fails, send the error text from its window.

### Phase 2: push notifications (next)

- Web push with VAPID keys and a settings screen to turn notifications on and
  choose rules.
- Alerts 30 minutes before each high-impact USD event (5 minutes optional), an
  "out now" alert, and a released-value alert from BLS/BEA. Example:
  "US CPI in 30 min · Impact 8/10 · Forecast 3.2% · Prev 3.1%".
- No double-sending after restarts: each alert is recorded in the database
  before it's sent, and alerts already well past their time are skipped.
- A "send test notification" button.
- Push only works over HTTPS, so testing it on a phone needs the app deployed
  (Fly.io).

### Phase 3: baseline impact score, 0–10 (planned)

Starts from Forex Factory's impact level, weighted for crypto relevance (CPI,
PCE, FOMC, NFP and unemployment highest), with a short explanation on each
event.

### Phase 4: historical BTC reaction (planned)

For each recurring event type, measure BTC's absolute % move and high–low
range 15, 30 and 60 minutes after past releases. Those averages calibrate the
score. The event view shows "typical BTC move after this event: ±X%".

### Phase 5: market context (planned)

Adjust the score for open interest, extreme funding rates, recent realised
volatility, and weekends or low liquidity. Once the actual value is known, add
a surprise factor (actual vs forecast).

## Project layout

```
app/          backend: main.py, api/routes.py, db.py, scheduler.py,
              calendar_service.py, auth.py, timeutil.py, providers/
web/          the app itself: index.html, app.js, styles.css, sw.js, manifest, icons
tests/        automated tests and saved feed samples
scripts/      icon generator, offline sample-data loader
docs/screenshots/   phone screenshots using the sample data
start.bat     Windows double-click launcher
Dockerfile, fly.toml   deployment
.env.example  settings template (copy to .env)
```

## Screenshots

`docs/screenshots/` holds phone-sized screenshots using the sample week of
18 Oct 2026:

- **`screenshot-usd-high.png`:** the default view, USD and high impact only.
- **`screenshot-filters.png`:** with GBP and EUR added and medium impact turned on.
- **`screenshot-light.png`:** light mode.

That week is now in the past, so its events show greyed out.
