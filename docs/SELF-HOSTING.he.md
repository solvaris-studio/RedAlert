# להריץ שרת צפיר משלכם

כל מה שמעבר ל[התחלה המהירה](../README.he.md#איך-מתחילים). English: [SELF-HOSTING.md](SELF-HOSTING.md)

## איפה מריצים

**השרת צריך כתובת בישראל.** פיקוד העורף מחזיר "Access Denied" למרכזי נתונים בחו"ל (נבדק ב־16.10.2026), ולכן שירותי אירוח כמו Vercel או Fly.io מעלים את האפליקציה אבל לא מקבלים אף התרעה. מחשב ביתי, Raspberry Pi או שרת במרכז נתונים ישראלי מתאימים.

זה תהליך אחד שרץ כל הזמן ומחזיק חיבורים פתוחים, ולכן אירוח ללא שרת (serverless) לא מתאים לו. כשאי אפשר לקרוא התרעות, `/api/health` מחזיר `degraded` ו־`upstream_ok: false`, והאפליקציה מציגה זאת.

עם Docker:

```bash
docker-compose up -d

# עם הגדרות
ADMIN_PASS=mypass HEALTH_WEBHOOK=https://hooks.example.com/xxx docker-compose up -d

docker-compose logs -f
```

לגישה מחוץ לבית משתמשים באחת הדרכים שתחת HTTPS בהמשך. שומרים את `logs/`, ‏`.vapid-keys.json` ו־`.push-subs.json` בין עדכונים (`DATA_DIR` קובע איפה הם), אחרת טלפונים שנרשמו להתראות יפסיקו לקבל אותן.

## ⚙️ משתני סביבה

| משתנה | ברירת מחדל | תיאור |
|---|---|---|
| `PORT` | `3000` | פורט השרת |
| `ADMIN_USER` | `admin` | שם משתמש לאדמין |
| `ADMIN_PASS` | *(אקראי)* | סיסמת אדמין. אם לא מוגדרת — השרת **מגריל סיסמה חזקה בהפעלה** ומדפיס אותה פעם אחת ללוג (משתנה בכל restart עד שתגדיר ערך קבוע). |
| `ADMIN_TOTP_SECRET` | (ריק) | סוד TOTP (base32) ל-2FA אופציונלי על `/admin`+`/metrics`. כשמוגדר — הסיסמה ב-Basic Auth היא `ADMIN_PASS` + קוד בן 6 ספרות מכל אפליקציית authenticator תואמת. |
| `FALLBACK_ALERT_URL` | (ריק) | URL חלופי לאזעקות (יחיד, legacy) |
| `FALLBACK_ALERT_URLS` | (ריק) | רשימת URLs מופרדת בפסיק — sequence של mirrors. אם הראשון נכשל 5 פעמים השרת מסתובב לבא בתור |
| `HEALTH_WEBHOOK` | (ריק) | URL ל-POST כשהמערכת degraded |
| `DISCORD_WEBHOOK_URL` | (ריק) | Webhook של ערוץ Discord (Channel Settings → Integrations → Webhooks בדיסקורד) — שולח embed על כל batch אזעקות אמיתי חדש |
| `OREF_URL_OVERRIDE` | (ריק) | החלף את URL של פיקוד העורף (לטסטים בלבד) |
| `OREF_HIST_OVERRIDE` | (ריק) | החלף את URL של ההיסטוריה (לטסטים בלבד) |
| `DATA_DIR` | תיקיית הריפו | היכן נכתבים קבצי ה-runtime (`logs/`, `.store-snapshot.json`, `.vapid-keys.json`, `.push-subs.json`). הטסטים מצביעים עליו לתיקייה זמנית כדי לא לכתוב אזעקות מדומות להיסטוריה שלכם |
| `RATE_LIMIT_PER_MIN` | `120` | מגבלת בקשות לדקה לכל IP (override קיים לטסטי E2E בלבד) |
| `SHELTERS_URL` | (ריק) | URL חיצוני ל-JSON של מקלטים אמיתיים (למשל מ-API של הרשות המקומית שלך). הקליינט מאחה אם זמין; אחרת fallback ל-~34 דוגמאות illustrative |
| `TELEGRAM_TOKEN` | (ריק) | Bot token לטלגרם |
| `TELEGRAM_CHANNEL` | (ריק) | Channel ID לטלגרם |

### ⚠️ לגבי דיוק נתוני המקלטים

ה-`SHELTERS_DEFAULT` המובנה (~34 נקודות, אחת לכל עיר גדולה, מסומנות "לדוגמה") הוא **illustrative בלבד** — נקודת מרכז-עיר גסה, לא כתובת מקלט מאומתת. בדקנו: **אין ב-data.gov.il מאגר CKAN פתוח וניתן-לשליפה** של מקלטים ציבוריים (שאילתת API רשמית מחזירה 0 תוצאות); המידע קיים כשכבת GovMap פנימית ללא API מתועד ומאוחד ארצי.

**עדכון (2026-07 עד 2026-08):** מצאנו שלושה מקורות אמיתיים עד כה:
- **תל אביב-יפו** — `gisn.tel-aviv.gov.il`, שכבה 592, ~374 מקלטים עם כתובת, סוג וסטטוס כשירות אמיתיים ([opendata.tel-aviv.gov.il](https://opendata.tel-aviv.gov.il/)).
- **ירושלים** — `jerusalem.datacity.org.il`, ~215 מקלטים (מספר מקלט בלבד, ללא כתובת — זה כל מה שהמקור הרשמי מפרסם).
- **חיפה** — `opendata.haifa.muni.il`, ~276 רשומות מיגון (מקלטים + מיגוניות), עם כתובת וסוג מלאים — השכבה העשירה ביותר מבין השלוש.

האפליקציה שולפת ומטמיעה את שלושתן אוטומטית (`GET /api/shelters/{tel-aviv,jerusalem,haifa}`, מטמון 24 שעות בצד השרת) **רק כשלא הוגדר `SHELTERS_URL`** — הן מחליפות את הדוגמאות הכלליות של אותן ערים במרקרים אמיתיים. **שאר הערים בארץ עדיין illustrative בלבד.** נבדקו גם ראשון לציון ופתח תקווה — לשתיהן אין שכבת GIS פתוחה וניתנת-לשליפה למקלטים (רק PDF/דף סטטי); לבאר שבע יש רישום קטלוגי אמיתי ב-ArcGIS Hub (`gis-beer-sheva.opendata.arcgis.com`, ~81 רשומות) אך ה-endpoint בפועל (`opendatagis.br7.org.il`) לא הגיב מכאן — כנראה חסום מחוץ לישראל — ולכן לא חובר עדיין. אם יש לעירייה שלכם שכבת GIS פתוחה דומה (ArcGIS REST / WFS / CSV), אפשר להצביע אליה דרך `SHELTERS_URL` ולקבל את אותה רמת דיוק. דיוק מזויף מסוכן יותר מהיעדר דיוק באפליקציית בטיחות — לכן ההבחנה בין "אמיתי" ל"לדוגמה" נשארת חדה ומתועדת.

### פורמט `SHELTERS_URL`

JSON עם מערך אובייקטים: `[{lat: number, lng: number, n: string}, ...]`. `n` הוא שם המקלט (יתחתך ל-120 תווים). מקסימום 5000 פריטים. ה-API נקרא פעם אחת בטעינת הקליינט וזמין דרך `GET /api/config`. דוגמה:

```json
[
  {"lat": 32.0850, "lng": 34.7820, "n": "מקלט דיזנגוף 99"},
  {"lat": 31.7683, "lng": 35.2137, "n": "מקלט יפו 25"}
]
```

## 🔗 חיבור ל-OREF

המערכת מתחברת ל-API הפתוח של פיקוד העורף — **ללא צורך ב-signup או מפתחות**:

- **Endpoint:** `https://www.oref.org.il/WarningMessages/alert/alerts.json`
- **Polling:** כל 2 שניות
- **Headers נדרשים:** Accept-Language: he, X-Requested-With: XMLHttpRequest, Referer
- **קטגוריות:** cat=1 רקטות, cat=2 כטב"מ, cat=3 רעידת אדמה, cat=6 צונאמי

## 🔒 HTTPS (נדרש ל-Web Push)

הדפדפן **לא מאפשר Web Push ב-HTTP** (חוץ מ-`localhost`). לפריסה ציבורית — שים reverse proxy מול השרת ב-`:3000`.

### אופציה 1 — Caddy (קל ביותר, HTTPS אוטומטי)

`Caddyfile`:
```
alertmap.example.com {
  reverse_proxy localhost:3000 {
    flush_interval -1   # חיוני ל-SSE: מבטל בוצרינג של תגובות
  }
}
```

```bash
caddy run --config Caddyfile
```

### אופציה 2 — nginx + certbot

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
    proxy_buffering off;            # חיוני ל-SSE
    proxy_read_timeout 24h;         # SSE לא מתנתק
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

```bash
sudo certbot --nginx -d alertmap.example.com
```

### אופציה 3 — Cloudflare Tunnel (ללא פתיחת פורט)

```bash
cloudflared tunnel --url http://localhost:3000
```

## 🤖 Telegram Bot

```bash
TELEGRAM_TOKEN=123:ABC TELEGRAM_CHANNEL=@my_channel node telegram-bot.js
```

ללא תלויות — קריאה ל-Telegram Bot API (`sendMessage`) דרך `https` גולמי, אין יותר `npm install`.

## 📊 Prometheus / Observability

`GET /metrics` (admin-authed, פורמט exposition 0.0.4) — מתאים לסקרייפר Prometheus. מציין:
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

הטמעה באתר חיצוני בשורה אחת:

```html
<script src="https://your-alertmap.example.com/embed.js"
        data-lang="he"
        data-city="חיפה"
        data-theme="dark"
        data-width="450px"
        data-height="350px"></script>
```

הסקריפט מזריק `<iframe>` עם `?embed=1` — מצב מינימלי ללא header/sidebar/mobile nav, מפה מלאה. הקליינט מזהה את הדגל ב-URL ומחיל מחלקת `html.embed`.

## 🔗 Shareable URLs

המצב מסונכרן ל-URL בזמן אמת ב-`history.replaceState`. ניתן להעתיק את הקישור הנוכחי לשיתוף:

| פרמטר | דוגמה | פעולה |
|---|---|---|
| `?lang=` | `?lang=en` | שפה — אחת מ-14 (he/en/ar/ru/am/ti/th/tl/uk/fr/es/ro/hi/zh) |
| `?theme=` | `?theme=light` | ערכת נושא |
| `?city=` | `?city=שדרות` | flyTo לעיר בטעינה |
| `?embed=1` | `?embed=1` | מצב iframe מצומצם |

כפתור 🔗 בטאב "אודות" משתמש ב-`navigator.share` או clipboard.

## 🔌 API Endpoints

| Endpoint | תיאור |
|---|---|
| `GET /` | דף ראשי (HTML) |
| `GET /api/alerts` | אזעקות פעילות |
| `GET /api/history?limit=200` | היסטוריה |
| `GET /api/stream` | SSE זמן אמת |
| `GET /api/stats` | סטטיסטיקות |
| `GET /api/health` | Health check |
| `GET /api/config` | קונפיג שזמין לקליינט (`shelters_url`, `web_push`) |
| `GET /api/shelters/tel-aviv` | מקלטים אמיתיים בתל אביב-יפו (proxy מטומן ~24h לשכבת ה-GIS העירונית) |
| `GET /api/shelters/jerusalem` | מקלטים אמיתיים בירושלים (מספר מקלט בלבד, ללא כתובת — proxy מטומן ~24h) |
| `GET /api/shelters/haifa` | מקלטים ומיגוניות אמיתיים בחיפה, עם כתובת וסוג (proxy מטומן ~24h) |
| `POST /api/client-error` | דיווח שגיאת JS מהקליינט (`window.onerror`/`unhandledrejection`) — נרשם ל-`logs/client-errors.log`, לא שירות tracking מלא |
| `GET /api/spec` | OpenAPI 3.0.3 spec (YAML) |
| `GET /api/logs` | צפייה בלוג |
| `GET /api/v1/*` | Alias לכל endpoint תחת `/api/*` — מומלץ לאינטגרציות יציבות |
| `GET /api/oref/live` | Proxy ל-OREF |
| `GET /api/oref/history` | היסטוריה מ-OREF |
| `GET /api/push/vapid-key` | VAPID public key |
| `POST /api/push/subscribe` | הרשמה ל-Push |
| `POST /api/push/unsubscribe` | ביטול Push |
| `GET /admin` | Admin dashboard (basic auth) |
| `GET /api/admin/metrics` | מטריקות מפורטות (JSON) |
| `GET /metrics` | Prometheus exposition (basic auth) |
| `GET /manifest.json` | PWA manifest |
| `GET /sw.js` | Service Worker |
| `GET /icon.svg` / `/favicon.ico` | App icon |
| `GET /embed.js` | Embed widget loader |
