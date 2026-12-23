<h1 align="center">Tzafir (צפיר)</h1>

<p align="center"><b>Home Front Command alerts on a live map, in 14 languages.</b><br>Free, open source, and it runs on your own computer.</p>

<p align="center">
  <a href="https://solvaris-studio.github.io/RedAlert/"><img src="https://img.shields.io/badge/Try-the_demo-E5383B?style=for-the-badge" alt="Try the demo"></a>
</p>

<p align="center">
  <a href="https://github.com/solvaris-studio/RedAlert/actions/workflows/test.yml"><img src="https://github.com/solvaris-studio/RedAlert/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/Node.js-18%2B-green?logo=node.js" alt="Node.js 18 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-blue" alt="No dependencies">
  <img src="https://img.shields.io/badge/languages-14-orange" alt="14 languages">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-yellow" alt="MIT license"></a>
</p>

<p align="center"><b>English</b> · <a href="README.he.md">עברית</a> · <a href="docs/readme/README.ar.md">العربية</a> · <a href="docs/readme/README.ru.md">Русский</a> · <a href="docs/readme/README.uk.md">Українська</a> · <a href="docs/readme/README.fr.md">Français</a> · <a href="docs/readme/README.es.md">Español</a> · <a href="docs/readme/README.ro.md">Română</a> · <a href="docs/readme/README.hi.md">हिन्दी</a> · <a href="docs/readme/README.th.md">ไทย</a> · <a href="docs/readme/README.tl.md">Filipino</a> · <a href="docs/readme/README.zh-CN.md">简体中文</a></p>

<p align="center"><img src="docs/screenshot.jpg" width="800" alt="Tzafir's main screen: the alert map"></p>

> ⚠️ **For information only.** Tzafir does not replace the instructions of the Home Front Command. Always follow the official authorities.
>
> The demo shows **made-up alerts only** and never receives real ones; a bar at the top says so. For real alerts, run the server from an Israeli address (see [Quick start](#quick-start)).

## What it does

- **A live map** of active alerts, with history, a heat map and a satellite view.
- **What to do now:** the time to reach shelter in each place, a countdown, and the protection instructions.
- **Alerts you choose:** notifications for your favourite cities only, a voice that reads the city names, a siren, and quiet hours at night.
- **Real public shelters** in Tel Aviv-Yafo, Jerusalem and Haifa, with navigation. In other cities the points are examples and are marked that way.
- **Keeps history on your device**, with search, comparison between days, and export to CSV or JSON.
- **For everyone:** 14 languages, right to left where needed, high contrast, screen-reader support and reduced motion.
- **Installs as an app** on a phone or a computer, and shows the last data when there is no connection.
- **Never guesses a place.** An alert for an unknown place is listed as "unknown location" and is not put on the map.

<details>
<summary><b>Every feature</b></summary>

#### Map and visualization
- 🗺️ **Interactive map**: Leaflet.js with dark/light tiles
- 📍 **Animated markers**: pulsing red for active alerts, gray for history
- 🧲 **Marker clustering**: automatic grouping when zoomed out
- 🔥 **Heat map**: a layer showing areas with concentrated alerts
- 🏛️ **Public shelters**: a shelter layer on the map, with navigation (Waze/Google Maps) from any marker. Real data for Tel Aviv-Yafo, Jerusalem and Haifa; other cities are illustrative (see `SHELTERS_URL`)
- 📍 **My location**: GPS plus distance in km from each alert
- 🛰️ **Satellite view**: free Esri World Imagery layer (no API key), toggled with the 🛰️ button

#### Alerts and information
- ⏱️ **Shelter time**: per locality (~57 built-in localities), based on Home Front Command data
- ⏳ **Live countdown**: "23 seconds left" on every active alert
- 🛡️ **Protection instructions**: a green panel with instructions and a central countdown
- 🔍 **Fuzzy city matching**: "תל אביב - יפו" finds "תל אביב"
- 🔎 **Filter and search**: by region, alert type, time range, and free-text locality search
- 📜 **History tab**: every alert saved in IndexedDB (not just the latest in memory), with a date range (today/yesterday/week/month/all) and search

#### Notifications
- 🔔 **Push notifications**: system notifications (Browser Notification API)
- 📡 **Web Push**: VAPID keys plus a Service Worker (with `npm i web-push`); ⭐ favorites are sent to the server and filter pushes automatically
- 🗣️ **TTS voice announcement**: city names read aloud on alert, in any of the 14 supported languages; all new cities in the same batch are read in one announcement
- 📢 **Siren loop**: an Israeli-style siren (400-900Hz) during an active alert
- 🌙 **Do not disturb (DND)**: no sound between 23:00 and 07:00
- ⭐ **Favorite cities**: push only for the cities you choose
- 📢 **Discord webhook**: sends an embed to a Discord channel for every new real alert (`DISCORD_WEBHOOK_URL`)

#### Statistics
- 📊 **24-hour timeline**: a real-time Canvas chart
- 📈 **Historical comparison**: today vs yesterday vs weekly average (IndexedDB)
- 📥 **CSV/JSON export**: with a BOM so Hebrew opens correctly in Excel

#### Accessibility and multilingual
- 🌐 **14 languages**: Hebrew, English, Arabic, Russian, Amharic, Tigrinya, Thai, Tagalog, Ukrainian, French, Spanish, Romanian, Hindi, Chinese, with automatic RTL/LTR (chosen for significant communities in Israel: immigrants, migrant workers and asylum seekers; the Amharic and Tigrinya translations are best-effort and should be verified by a native speaker)
- 🕐 **Digital clock**: a 24-hour clock with seconds in the header
- ♿ **ARIA**: roles, aria-live, sr-only, keyboard navigation
- 🔲 **High contrast**: a high-contrast mode for low-vision users
- 🎬 **Reduced motion**: honors `prefers-reduced-motion`
- 🌙 **Auto dark mode**: `prefers-color-scheme` plus night-time detection

#### Mobile and PWA
- 🆕 **"Updates" tab**: the latest changes inside the app itself, including a one-time "what's new" popup after each version update
- 📱 **Bottom navigation**: a bottom navigation bar for mobile, with a bottom sheet
- 📲 **PWA**: installable on mobile and desktop ("Add to home screen")
- 🔄 **Service Worker**: network-first with cache fallback
- 📵 **Offline**: automatic detection and loading from IndexedDB

#### Server and operations
- ⚡ **SSE**: Server-Sent Events, with polling fallback
- 📦 **Gzip**: automatic compression for any content over 1KB
- 🛡️ **CSP and security**: Content-Security-Policy, X-Frame-Options, rate limiting
- 🔄 **Fallback**: automatic switch to a backup source after 5 OREF failures
- 📡 **Health webhook**: POST to any URL when the system degrades
- 🛡️ **Admin dashboard**: `/admin` with 12 real-time metrics
- 📄 **File logging**: rotation at 10MB × 5 files
- 💾 **IndexedDB**: local history that survives a refresh

</details>

## Quick start

You need [Node.js](https://nodejs.org/) 18 or newer. There is nothing to install and no key to ask for.

```bash
git clone https://github.com/solvaris-studio/RedAlert.git tzafir
cd tzafir
node server.js
# → http://localhost:3000
```

Or with Docker: `docker-compose up -d`.

**Run it on a computer or a server in Israel.** The Home Front Command refuses requests from data centers abroad, so a server there starts but gets no alerts, and the app says it is not connected.

[The self-hosting guide](docs/SELF-HOSTING.md) covers phone notifications, HTTPS, a Telegram bot, Discord, embedding the map in a site, the API and every setting.

## How it works

```mermaid
flowchart LR
  OREF["Home Front Command<br/>alerts.json"] -->|polling every 2s| SRV["server.js"]
  SRV -->|SSE /api/stream| CLIENT["index.html"]
  SRV -->|REST /api/*| CLIENT
  SRV --> STORE[("in-memory store<br/>up to 5000")]
  STORE -.snapshot.-> SNAP[".store-snapshot.json"]
  SRV -.optional.-> DISCORD["Discord webhook"]
  SRV -.optional.-> PUSH["Web Push subscribers"]
  SRV -.after 5 failures.-> FALLBACK["FALLBACK_ALERT_URL(S)"]
  BOT["telegram-bot.js"] -->|independent polling| SRV
  ADMIN["/admin dashboard"] -->|Basic Auth| SRV
  CLIENT --> IDB[("IndexedDB<br/>long-term history")]
  CLIENT --> MAP["Leaflet<br/>+ satellite/place names"]
```

<details>
<summary><b>Project structure</b></summary>

```
tzafir/
├── server.js              # Node.js server: proxy, SSE, API, PWA, admin, snapshot
├── index.html             # Client: map, UI, all logic (loads lib.js)
├── lib.js                 # Single source of truth: data + pure functions (UMD; client + tests)
├── package.json           # Metadata + npm scripts
├── Dockerfile             # Docker image + healthcheck
├── docker-compose.yml     # One-click deployment
├── fly.toml               # Fly.io deployment config
├── telegram-bot.js        # Telegram bot (standalone)
├── test/
│   ├── unit.js             # Unit tests (node:test) for lib.js
│   ├── integration.js      # API-level integration: mock OREF → server → SSE
│   └── e2e.js               # Real-browser E2E (Playwright)
├── scripts/
│   ├── release-banner.mjs  # Generates the branded banner for each release
│   └── smoke.mjs           # Smoke test for a deployed site (required before tagging a release)
├── docs/
│   ├── openapi.yaml        # OpenAPI 3.0.3 spec (served at /api/spec)
│   ├── ARCHITECTURE.md     # Technical depth (read as needed)
│   └── screenshot.jpg      # README image
├── release-banners/        # Branded banner per version (vX.Y.Z.png)
├── .github/                # CI + deploy workflows, CONTRIBUTING.md, SECURITY.md, Dependabot, issue/PR templates
├── AGENTS.md               # Working instructions for coding agents (Codex/Grok/Cursor/...), the source of truth
├── CLAUDE.md               # Pointer to AGENTS.md (Claude Code)
├── CHANGELOG.md            # Version history
├── README.md               # You are here (Hebrew: README.he.md)
├── LICENSE                 # MIT
└── .gitignore              # logs, secrets, snapshot, node_modules
```

> 🗺️ **Location accuracy:** an alert for a city that is not in the coordinate database (`lib.js` → `CITIES`) is **not placed at a random location on the map**. It appears in the list with an "unknown location" label. This is a safety app; a marker in the wrong place misleads more than a missing marker.

</details>

<details>
<summary><b>Tests</b></summary>

```bash
node test/unit.js           # node:test runner — 100+ unit tests (incl. full i18n key-parity)
node test/integration.js    # API-level integration: mock OREF → server → SSE (16 assertions, incl. dead feed → degraded)
node test/e2e.js            # real-browser E2E via Playwright (needs Chrome/Edge installed locally)
npm run test:all            # all three
npm run lint                # ESLint (flat config, devDependency)
```

CI in [.github/workflows/test.yml](.github/workflows/test.yml) runs unit + integration on Node 18/20/22 (Ubuntu) and Node 20 (Windows + macOS), plus a separate E2E job on the runner's built-in Chrome. Dependabot in [.github/dependabot.yml](.github/dependabot.yml) runs weekly for npm and monthly for GitHub Actions and Docker.

`test/unit.js` uses the built-in `node:test` (Node 18+) and checks pure functions (escapeHtml, formatShelter, shelterClass, distanceKm, isDND, fuzzyMatch, isRTL), and that all 14 languages in `LN` share exactly the same key set. `test/integration.js` starts a mock OREF server, points to it through `OREF_URL_OVERRIDE`, and checks that an alert flows to `/api/alerts`, to SSE and to `/api/health` (12 assertions), all at API level, with no browser. `test/e2e.js` runs a real Chrome through Playwright (`channel:'chrome'`, no bundled browser download) and checks concrete UI regressions from the project's history (search focus, tab persistence, mobile nav width, shelter labels, option colors).

The ESLint config in [eslint.config.js](eslint.config.js) (flat config) is minimal and focuses on finding real bugs (`no-unused-vars`, `no-undef`, `no-redeclare`, `eqeqeq`); it deliberately ignores style because the code is intentionally dense.

</details>

Tzafir was called "Israel Alert Map" before. It is built with the help of AI and reviewed by the developer. The Amharic and Tigrinya texts in the app are best-effort and still need a native speaker's check.

## Contributing and security

- [CONTRIBUTING.md](.github/CONTRIBUTING.md): setup, tests and style. [ROADMAP.md](ROADMAP.md): what is planned. [CHANGELOG.md](CHANGELOG.md): what changed.
- [SECURITY.md](.github/SECURITY.md): how to report a problem, and a checklist for a public server.

## License

[MIT](LICENSE). Data: [Home Front Command](https://www.oref.org.il/). Map: [Leaflet](https://leafletjs.com/) and [CARTO](https://carto.com/).

<!-- solvaris-links:start -->

---

<p align="center">
  <b>Made by Solvaris</b><br>
  <a href="https://solvaris-website.pages.dev/projects/tzafir/">Project page</a> · <a href="https://solvaris-website.pages.dev/">More apps, games and extensions</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/@solvaris-studio"><img src="https://img.shields.io/badge/YouTube-FF0000?logo=youtube&amp;logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/sol.varis/"><img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&amp;logoColor=white" alt="Instagram"></a>
  <a href="https://www.tiktok.com/@solvaris1"><img src="https://img.shields.io/badge/TikTok-000000?logo=tiktok&amp;logoColor=white" alt="TikTok"></a>
</p>

<p align="center">
  This project is free. If it helps you, you can support its development:
</p>

<p align="center">
  <a href="https://ko-fi.com/solvaris1"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://buymeacoffee.com/solvaris"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&amp;logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://www.patreon.com/c/Solvaris"><img src="https://img.shields.io/badge/Patreon-FF424D?logo=patreon&amp;logoColor=white" alt="Patreon"></a>
</p>

<!-- solvaris-links:end -->
