# Sift web workspace

The workspace is at `dist/app/`. It uses the same command handlers, user IDs,
SQLite store and background runners as the Telegram bot. It is a static HTML,
CSS and JavaScript client; there are no runtime frontend dependencies or paid
services introduced here.

## Views

- Discover: description input, draft review, source status, saved candidate checks.
- My agent: current rules, unresolved instructions, audit and scan controls.
- Watchlist: prepare, review and control the bot's fixed-pool liquidity monitors.
- Alerts: recorded calls and saved discovery/monitor reports, with Copy CA.
- Performance: all-call paper observations, delivery counts and missing horizons.
- Groups: existing owner destinations and the bot's admin-verified controls.
- Account menu: sign-out and quick navigation, with follow-ups and UTC quiet
  hours inside a closed notification-preferences disclosure. There is no settings page.

## Interface

- **Discover dashboard.** A summary row derived only from saved data: discovery
  state and last cycle, saved-check outcomes as a stacked bar, live monitors and
  the 1h paper win rate with a per-horizon sparkline. Before rules are approved,
  the row becomes a four-step guide (connect, describe, approve, start), each a
  shortcut to the real action. Saved checks are sortable (token age, market cap,
  liquidity, pool age, status), show per-rule pass/fail/unknown pips, and expand
  beyond the first eight on request. Unknown values are shown as a dash, never zero.
- **My agent.** Rule cards (required or warning, with thresholds), unresolved
  instructions, coverage limits, discovery health and controls.
- **Watchlist.** Address validation, clipboard paste, threshold and duration
  presets, and monitor cards with baseline vs latest liquidity, a drop gauge
  against the threshold, and window progress.
- **Alerts.** One day-grouped timeline of calls (with paper outcomes per
  horizon) and monitoring reports.
- **Performance.** Mean paper net by horizon, horizon coverage (observed, missed,
  unavailable, pending) and a per-call outcome matrix. Only confirmed sends are
  counted; missing horizons stay visible and are never treated as zero. The bot's
  full methodology text is kept beneath the charts.
- **Command menu** (`⌘K`/`Ctrl K` or `/`, and the centre dock button on phones):
  views, agent commands and saved checks. Pasting a contract address offers a
  market snapshot, risk evidence, a prefilled monitor or copy.
- **Keyboard shortcuts:** `G` then `D/A/W/L/P/G` for views, `C` check a token,
  `N` new criteria, `R` refresh, `T` theme, `?` for the list, `⌘/Ctrl ↵` to review.
- **Light and dark themes** follow the system by default; a choice in the
  account dialog or the top bar is kept in this browser only (`localStorage`,
  theme preference only, never account data).
- **Phones** get a floating dock, bottom-sheet dialogs, a swipeable summary row,
  safe-area insets and 16px inputs (no iOS zoom). Tablets use a compact icon rail.
- Contract addresses use a deterministic pixel identicon (decorative) and the
  saved-check dialog links to Solscan and DexScreener. The app makes no requests
  to those sites.

Fonts are local: DM Sans (400–700) and JetBrains Mono for figures and addresses
(both SIL OFL, licences in `fonts/`). Everything still works under the bot's
`default-src 'self'` Content Security Policy: no inline scripts or style attributes.

The main screen has no filter strip or mode switch. Token checks start with a
market snapshot; additional evidence types are tucked inside a disclosure. Saved
screening rules and notification preferences are never replaced with UI defaults.

Reviews appear in a dialog using the bot's original explanations and controls.
Draft acceptance, approval and scan activation remain separate actions. Existing
unresolved instructions are retained. The app does not invent evidence, remove
screening requirements, or infer a safe coin from a successful API request.

Draft reviews link directly to supported mappings. Scope choices open a preview;
applying a mapping still requires a separate action, followed by approval. The
empty discovery view identifies drafts awaiting clarification and policies that
require evidence Sift cannot currently establish. No scope is selected by default.

Saved checks distinguish failed required rules, unknown evidence, source failures,
matches and matches with warnings. Select a result to see the recorded rule
outcomes and observed values without making a fresh provider request. A separate
button requests a new token check. Unapproved drafts are not used for saved checks.

Background refreshes preserve the monitor form, including focus and cursor
position. Unsaved monitor inputs stay in memory across views and clear on sign-out
or session expiry. A failed refresh shows a connection notice and the last loaded
time instead of claiming the backend is connected. Closing a pending report does
not cancel a submitted action; a late response cannot reopen it or replace a newer
dialog. Review the saved state to confirm the outcome.

The workspace's agent card shows the rabbit in its city scene from the approved artwork, with animated particles and the agent's real name and status overlaid at runtime. It uses `scene-brand.jpg`, a copy of `reference-art.jpg` made by `scripts/make-brand-art.py` that moves the artwork's bright yellows (rabbit, particles) to the brand yellow (#fddf04), leaving the dimmer moon and glow muted, keeping brightness, layout and everything else, so it matches the rest of the interface. The same script makes `brand-rabbit.png`, the header logo on a transparent background in the brand yellow, so it sits cleanly in light and dark themes. The scene is cover-cropped so it is never stretched; nothing is redrawn. The public website keeps the original `reference-art.jpg`, which is unchanged; its example token rows are not used as app data.

The pixel rabbit animation is decorative. Its motion is independent of market
activity. It supports pointer interaction, pause and reduced motion.

## Install identity

The website and workspace share `dist/app/manifest.webmanifest`. The installed
name is **Sift**, the launch URL is `/app/`, and the launch background is yellow.
The icon set uses the full-body black pixel rabbit on yellow, including an Apple
touch icon and a padded maskable icon for Android. The workspace's animated
rabbit scene is unchanged.

The browser and operating system control the launch-screen layout. Existing
shortcuts may retain their old name or icon; removing the shortcut and installing
again from `/app/` refreshes them. Installation still requires network access and
does not activate the bot backend or add offline support.

## Connect the backend

The shared backend is merged into the `codex/live-discovery-check` branch of
[Sift-bot](https://github.com/Damianonyx/Sift-bot/tree/codex/live-discovery-check).
The bot must run on Node 24. In that bot's local configuration, set:

```dotenv
SIFT_WEB_ENABLED=true
SIFT_WEB_ROOT=../SiftAgent/dist/app
SIFT_WEB_PORT=3000
SIFT_WEB_HOST=127.0.0.1
SIFT_WEB_ORIGIN=http://localhost:3000
```

`SIFT_WEB_ROOT` is relative to the bot process directory, or can be absolute.
Keep the existing bot token, tester allowlist and data directory. Start the bot
once with `npm start`. Do not start a second polling process or copy its database
into this repository. Send `/web` privately to @SiftAgentbot and open its link.

On Codespaces, use `npm run start:web` from the bot repository. It sets the exact
forwarded HTTPS origin automatically and binds to loopback port 3000. Stop the
previous bot terminal first, then keep the forwarded port private while testing
as its owner. Codespaces access authentication is separate from Sift's tester
authentication. Other testers need a reachable deployment later; this change
does not migrate hosting or provision an always-on service.

[Open the existing Codespace](https://effective-carnival-wr5j9v5g9775c95q9.github.dev/).

## Vercel and origins

The working web app lives at **https://app.siftagent.tech/app/**. That origin is
served by the bot's own HTTP server (behind Caddy for HTTPS; see the bot's
`docs/hosting.md`), which serves these `dist/app` files and `/api` together.
Every "Open app" link on the public website points there, and the bot's `/web`
sign-in links use the same origin because the bot sets `SIFT_WEB_ORIGIN` to it.

The Vercel deployment hosts the public website only. It still contains a copy of
`/app/`, but that copy is signed-out: Vercel cannot run the long-lived polling
bot or reach its SQLite database, so no website link opens it.
Until the bot server for `app.siftagent.tech` is running, those links will not
load; deploy this change to Vercel only once it is.

The app and `/api` must share one trusted HTTPS origin. No cross-origin cookie
workaround, `/api` proxy on Vercel, bot token in frontend code, or permissive
CORS is used. Do not add the Telegram token to Vercel configuration.

## Access and privacy

Private `/web` links are random, single-use and expire after five minutes. The
server derives identity from Telegram, not a browser-supplied user ID. Sessions
expire after eight hours and use HttpOnly, SameSite=Strict cookies; HTTPS uses
Secure cookies. No tokens are stored in localStorage. Login fragments are removed
from the browser URL before data requests. A bot restart expires sessions.

Requests require the configured Host, same-origin POSTs, a session CSRF token,
tester access and bounded input. Review actions are session-bound and expire.
Commands retain ownership, revision and admin checks from the bot. `/web logout`
revokes all that user's web sessions. Signing out does not stop their scans.
No chat transcripts or personal screenshots are bundled with this app.

## Verification

```sh
npm install --no-save --package-lock=false playwright@1.56.1
npx playwright install chromium
node scripts/verify-workspace-static.cjs
SIFT_BOT_ROOT=../Sift-bot node scripts/verify-workspace.cjs
SIFT_BOT_ROOT=../Sift-bot node scripts/verify-workspace-features.cjs
SIFT_BOT_ROOT=../Sift-bot node scripts/verify-workspace-proxy.cjs
SIFT_BOT_ROOT=../Sift-bot node scripts/verify-workspace-recovery.cjs
```

The integration test uses the real web server, store, parser, approval controls,
monitoring controls and discovery runner with **synthetic provider/Telegram
adapters and an isolated in-memory database**. It checks sign-in (including an
already-open tab), rules, separate activation, saved results, Copy CA, monitors,
all views, sign-out, mobile layouts and reduced motion. It never sends Telegram
messages or inspects a user's real database. Artifacts are gitignored.

The proxy regression also requires OpenSSL. It uses disposable localhost TLS
and the same isolated bot fixture to check browser sign-in, Secure/HttpOnly
cookies, commands and logout when a tunnel rewrites both Host and Origin. A
cross-origin browser login remains rejected even if its Origin is rewritten.
The test certificate is deleted afterwards; no TLS checks are disabled in Sift.

The recovery regression uses a phone browser profile to exercise scope previews,
mapping and approval, incomplete evidence blocking delivery, saved-result details,
refresh while typing, a simulated connection outage, delayed report responses,
session revocation and isolation of unsaved inputs between accounts. All data and
deliveries remain synthetic and local to the test runtime.

The features regression seeds the same isolated fixture with synthetic rules,
saved checks, calls, outcomes, monitors and a group (`scripts/workspace-seed.mjs`)
and checks the summary row, sorting, Copy CA feedback, the command menu, contract
actions, monitor presets, keyboard navigation, charts, the alerts timeline, theme
persistence, the phone dock and bottom-sheet dialogs, with no console errors.

For design work, `SIFT_BOT_ROOT=../Sift-bot node scripts/dev-workspace.mjs 4300`
runs the real web server with that synthetic data and prints one-use sign-in links.

Live activation with the operator's bot token, public HTTPS routing and real
testers has not been verified by these tests. No new positive risk-evidence
coverage is implied by this interface.
