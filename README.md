# Sift Agent

**Sift through the noise. Find your signal.**

Sift is building a personal AI agent for discovering and monitoring
memecoins based on your criteria, through Telegram and a connected web workspace.

Your criteria. Your agent. Every call explained.

## About this repository

This repository contains the Sift public website and private web workspace.
The public page uses an open editorial layout inspired by AllScale, with Sift’s
own colours, product copy and approved pixel rabbit artwork.

- Clear headline and visible app entry point on desktop and mobile.
- Animated rabbit, product previews and a three-step walkthrough.
- Concise evidence, monitoring and coverage explanations.
- Telegram and GitBook links.
- A web workspace focused on describing criteria, reviewing rules and scouting.
- Account and notification controls are disclosed only when needed.

## Project status

Sift is in development and private testing, starting with Solana.

Supported market checks, rule-based discovery, selected on-chain evidence
checks and market monitoring are being tested. Coverage varies by source
and pool type. Complete bundle detection and universal lock verification
are not available. Hosted AI interpretation depends on bot configuration.

No wallet connection. No custody. No trade execution.

## Website development

The new web app is at `dist/app/`. It shares Sift-bot's backend instead of
duplicating the screening engine. See [WEB_APP.md](WEB_APP.md) for sign-in,
setup, security boundaries and verified functionality. The working app is served
by the bot runtime at https://app.siftagent.tech/app/, and the website's "Open app"
links point there. Vercel hosts the website only.

Built with HTML, CSS and JavaScript.

Website files are in `dist/`. No installation or build step is required.

To preview locally, run:

    python -m http.server 4173 --directory dist

Then open http://localhost:4173 in your browser.

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import `Damianonyx/SiftAgent`.
2. Keep **Root Directory** at the repository root (`./`).
3. Use **Other** for the framework preset. The included `vercel.json` sets
   `dist` as the output directory and skips installation and build commands.
4. No environment variables are needed. Select **Deploy**.

This deploys the website. The Telegram bot and the working web app run
separately on the bot server at `app.siftagent.tech`.

After deployment, open the Vercel project's **Settings → Domains** to connect
a domain you own. Follow the DNS records Vercel supplies for that domain.

Configuration reference: [Vercel static configuration](https://vercel.com/docs/project-configuration/vercel-json).

## Files

- `dist/index.html`: page content and links.
- `dist/styles.css`: responsive site styling.
- `dist/hero.css`: editorial hero and interactive simulation panel.
- `dist/app.js`: navigation and shared mascot initialization.
- `dist/app/mascot.js`: the shared approved artwork and particle animation.
- `dist/app/workspace.js`, `workspace.css`, `theme.js`: the web workspace (see WEB_APP.md).
- `dist/app/fonts/`: local DM Sans, JetBrains Mono and Sift pixel fonts (OFL).
- `dist/app/scene-brand.jpg`, `brand-rabbit.png`: brand-yellow versions of the approved artwork and logo rabbit for the workspace (`scripts/make-brand-art.py`).
- `dist/assets/`: supplied brand images and local font.
- `scripts/package-preview.py`: optional offline HTML and source ZIP packaging.
- `vercel.json`: static deployment configuration.
- `scripts/verify-browser.cjs`: real Chromium layout and interaction checks.
- `.github/workflows/website-checks.yml`: browser checks and screenshot artifacts.
- `scripts/verify-deployment.cjs`: confirms the production URL serves the current files.
- `scripts/verify-workspace-features.cjs`, `workspace-seed.mjs`, `dev-workspace.mjs`: workspace feature checks and a synthetic local harness.

The website has no API keys, wallet connection or live token-data requests.
Animation supports reduced-motion preferences and pause controls.
See [VERIFICATION.md](VERIFICATION.md) for checks and remaining validation.

## Browser verification

The website remains dependency-free at runtime. Browser checks use Playwright
as development tooling only:

```sh
npm install --no-save --package-lock=false playwright@1.56.1
npx playwright install chromium
node scripts/verify-browser.cjs
```

Checks cover 320–1440px layouts, the particle simulation, menu and FAQ
controls, app navigation, reduced motion, and unavailable-canvas/JavaScript fallbacks.
Screenshots are written to `artifacts/browser/` and uploaded by GitHub Actions.

## Links

- [Official website](https://siftagent-five.vercel.app/)
- [Web app](https://app.siftagent.tech/app/) — served by the bot runtime; sign in with `/web` in Telegram.
- [Telegram bot](https://t.me/SiftAgentbot)
- [Documentation](https://siftagent.gitbook.io/sift/)
- [Bot repository](https://github.com/Damianonyx/Sift-bot)
