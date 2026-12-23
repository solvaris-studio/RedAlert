# Running your own Tzafir server

Everything about running the server beyond the [quick start](../README.md#quick-start). עברית: [SELF-HOSTING.he.md](SELF-HOSTING.he.md)

## Where to run it

**The server needs an Israeli address.** The Home Front Command answers "Access Denied" to data centers abroad (checked 2026-10-16), so hosts such as Vercel or Fly.io start the app but never receive an alert. A home computer, a Raspberry Pi or a server in an Israeli data center works.

It is one long-running process that keeps connections open, so a serverless host does not suit it. `/api/health` reports `degraded` and `upstream_ok: false` when no alerts can be read, and the app shows it.

With Docker:

```bash
docker-compose up -d

# with settings
ADMIN_PASS=mypass HEALTH_WEBHOOK=https://hooks.example.com/xxx docker-compose up -d

docker-compose logs -f
```

To reach it from outside your home, use one of the options under [HTTPS](#-https-required-for-web-push). Keep the `logs/`, `.vapid-keys.json` and `.push-subs.json` files between updates (`DATA_DIR` sets where they are), or phones that signed up for notifications stop getting them.

## ⚙️ Environment variables

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | Server port |
| `ADMIN_USER` | `admin` | Admin username |
| `ADMIN_PASS` | *(random)* | Admin password. If unset, the server **generates a strong password at startup** and prints it once to the log (it changes on every restart until you set a fixed value). |
| `ADMIN_TOTP_SECRET` | (empty) | TOTP secret (base32) for optional 2FA on `/admin` and `/metrics`. When set, the Basic Auth password is `ADMIN_PASS` plus a 6-digit code from any compatible authenticator app. |
| `FALLBACK_ALERT_URL` | (empty) | Alternative alert URL (single, legacy) |
| `FALLBACK_ALERT_URLS` | (empty) | Comma-separated list of URLs, a sequence of mirrors. If the first fails 5 times the server rotates to the next |
| `HEALTH_WEBHOOK` | (empty) | URL to POST to when the system is degraded |
| `DISCORD_WEBHOOK_URL` | (empty) | Discord channel webhook (Channel Settings → Integrations → Webhooks in Discord). Sends an embed for every new real alert batch |
| `OREF_URL_OVERRIDE` | (empty) | Replace the Home Front Command URL (tests only) |
| `OREF_HIST_OVERRIDE` | (empty) | Replace the history URL (tests only) |
| `DATA_DIR` | repo folder | Where runtime files are written (`logs/`, `.store-snapshot.json`, `.vapid-keys.json`, `.push-subs.json`). Tests point it at a temporary folder so they do not write fake alerts into your history |
| `RATE_LIMIT_PER_MIN` | `120` | Requests-per-minute limit per IP (an override exists for E2E tests only) |
| `SHELTERS_URL` | (empty) | External URL of a JSON file of real shelters (for example from your local authority's API). The client merges it if available; otherwise it falls back to ~34 illustrative examples |
| `TELEGRAM_TOKEN` | (empty) | Telegram bot token |
| `TELEGRAM_CHANNEL` | (empty) | Telegram channel ID |

### ⚠️ About shelter data accuracy

The built-in `SHELTERS_DEFAULT` (~34 points, one per major city, marked "example") is **illustrative only**: a rough city-center point, not a verified shelter address. We checked: **data.gov.il has no open, retrievable CKAN dataset** of public shelters (an official API query returns 0 results); the information exists as an internal GovMap layer with no documented, unified national API.

**Update (2026-07 to 2026-08):** we have found three real sources so far:
- **Tel Aviv-Yafo**: `gisn.tel-aviv.gov.il`, layer 592, ~374 shelters with real address, type and fitness status ([opendata.tel-aviv.gov.il](https://opendata.tel-aviv.gov.il/)).
- **Jerusalem**: `jerusalem.datacity.org.il`, ~215 shelters (shelter number only, no address; this is all the official source publishes).
- **Haifa**: `opendata.haifa.muni.il`, ~276 protection records (shelters plus protected spaces), with full address and type. It is the richest layer of the three.

The app fetches and embeds all three automatically (`GET /api/shelters/{tel-aviv,jerusalem,haifa}`, cached 24 hours on the server) **only when `SHELTERS_URL` is not set**. They replace the generic examples for those cities with real markers. **All other cities are still illustrative only.** We also checked Rishon LeZion and Petah Tikva: neither has an open, retrievable GIS shelter layer (only a PDF or static page). Beer Sheva has a real catalog entry in ArcGIS Hub (`gis-beer-sheva.opendata.arcgis.com`, ~81 records), but the actual endpoint (`opendatagis.br7.org.il`) did not respond from here, probably because it is blocked outside Israel, so it is not connected yet. If your municipality has a similar open GIS layer (ArcGIS REST / WFS / CSV), you can point to it through `SHELTERS_URL` and get the same level of accuracy. In a safety app, false precision is more dangerous than no precision, so the distinction between "real" and "example" stays sharp and documented.

### `SHELTERS_URL` format

JSON with an array of objects: `[{lat: number, lng: number, n: string}, ...]`. `n` is the shelter name (truncated to 120 characters). Maximum 5000 items. The API is read once when the client loads and is exposed through `GET /api/config`. Example:

```json
[
  {"lat": 32.0850, "lng": 34.7820, "n": "Dizengoff 99 shelter"},
  {"lat": 31.7683, "lng": 35.2137, "n": "Jaffa 25 shelter"}
]
```

## 🔗 Connecting to OREF

The system connects to the Home Front Command's open API, **with no signup or keys required**:

- **Endpoint:** `https://www.oref.org.il/WarningMessages/alert/alerts.json`
- **Polling:** every 2 seconds
- **Required headers:** Accept-Language: he, X-Requested-With: XMLHttpRequest, Referer
- **Categories:** cat=1 rockets, cat=2 UAV, cat=3 earthquake, cat=6 tsunami

## 🔒 HTTPS (required for Web Push)

The browser **does not allow Web Push over HTTP** (except on `localhost`). For a public deployment, put a reverse proxy in front of the server on `:3000`.

### Option 1: Caddy (easiest, automatic HTTPS)

`Caddyfile`:
```
alertmap.example.com {
  reverse_proxy localhost:3000 {
    flush_interval -1   # essential for SSE: disables response buffering
  }
}
```

```bash
caddy run --config Caddyfile
```

### Option 2: nginx + certbot

`/etc/nginx/sites-enabled/alertmap`:
```nginx
server {
  listen 443 ssl http2;
  server_name alertmap.example.com;
  ssl_certificate /etc/letsencrypt/live/alertmap.example.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/alertmap.example.com/privkey.pem;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;            # essential for SSE
    proxy_read_timeout 24h;         # SSE does not disconnect
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

```bash
sudo certbot --nginx -d alertmap.example.com
```

### Option 3: Cloudflare Tunnel (no open port)

```bash
cloudflared tunnel --url http://localhost:3000
```

## 🤖 Telegram Bot

```bash
TELEGRAM_TOKEN=123:ABC TELEGRAM_CHANNEL=@my_channel node telegram-bot.js
```

No dependencies: it calls the Telegram Bot API (`sendMessage`) over raw `https`, so there is no `npm install` step.

## 📊 Prometheus / Observability

`GET /metrics` (admin-authed, exposition format 0.0.4) suits a Prometheus scraper. It reports:
- `alertmap_uptime_seconds`, `alertmap_memory_rss_bytes`, `alertmap_memory_heap_used_bytes`
- `alertmap_requests_total`, `alertmap_alerts_total`
- `alertmap_oref_polls_total`, `alertmap_oref_errors_total`, `alertmap_oref_latency_ms`
- `alertmap_active_alerts`, `alertmap_sse_clients`
- `alertmap_push_subscribers`, `alertmap_push_sent_total`, `alertmap_push_errors_total`
- `alertmap_fallback_active`

```yaml
# prometheus.yml
scrape_configs:
  - job_name: alertmap
    metrics_path: /metrics
    basic_auth: { username: admin, password: 'changeme' }
    static_configs: [{ targets: ['alertmap.internal:3000'] }]
```

## 🌐 Embed widget

Embed on an external site in one line:

```html
<script src="https://your-alertmap.example.com/embed.js"
        data-lang="he"
        data-city="חיפה"
        data-theme="dark"
        data-width="450px"
        data-height="350px"></script>
```

The script injects an `<iframe>` with `?embed=1`: a minimal mode with no header/sidebar/mobile nav and a full map. The client detects the flag in the URL and applies an `html.embed` class.

## 🔗 Shareable URLs

State is synced to the URL in real time with `history.replaceState`. You can copy the current link to share it:

| Parameter | Example | Action |
|---|---|---|
| `?lang=` | `?lang=en` | Language, one of 14 (he/en/ar/ru/am/ti/th/tl/uk/fr/es/ro/hi/zh) |
| `?theme=` | `?theme=light` | Theme |
| `?city=` | `?city=שדרות` | flyTo a city on load |
| `?embed=1` | `?embed=1` | Reduced iframe mode |

The 🔗 button in the "About" tab uses `navigator.share` or the clipboard.

## 🔌 API endpoints

| Endpoint | Description |
|---|---|
| `GET /` | Main page (HTML) |
| `GET /api/alerts` | Active alerts |
| `GET /api/history?limit=200` | History |
| `GET /api/stream` | Real-time SSE |
| `GET /api/stats` | Statistics |
| `GET /api/health` | Health check |
| `GET /api/config` | Config available to the client (`shelters_url`, `web_push`) |
| `GET /api/shelters/tel-aviv` | Real shelters in Tel Aviv-Yafo (proxy cached ~24h for the city's GIS layer) |
| `GET /api/shelters/jerusalem` | Real shelters in Jerusalem (shelter number only, no address; proxy cached ~24h) |
| `GET /api/shelters/haifa` | Real shelters and protected spaces in Haifa, with address and type (proxy cached ~24h) |
| `POST /api/client-error` | Report a JS error from the client (`window.onerror`/`unhandledrejection`); written to `logs/client-errors.log`, not a full tracking service |
| `GET /api/spec` | OpenAPI 3.0.3 spec (YAML) |
| `GET /api/logs` | View the log |
| `GET /api/v1/*` | Alias for every endpoint under `/api/*`; recommended for stable integrations |
| `GET /api/oref/live` | Proxy to OREF |
| `GET /api/oref/history` | History from OREF |
| `GET /api/push/vapid-key` | VAPID public key |
| `POST /api/push/subscribe` | Subscribe to Push |
| `POST /api/push/unsubscribe` | Unsubscribe from Push |
| `GET /admin` | Admin dashboard (basic auth) |
| `GET /api/admin/metrics` | Detailed metrics (JSON) |
| `GET /metrics` | Prometheus exposition (basic auth) |
| `GET /manifest.json` | PWA manifest |
| `GET /sw.js` | Service Worker |
| `GET /icon.svg` / `/favicon.ico` | App icon |
| `GET /embed.js` | Embed widget loader |
