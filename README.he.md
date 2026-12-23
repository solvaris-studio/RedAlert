<h1 align="center">צפיר (Tzafir)</h1>

<p align="center" dir="rtl"><b>התרעות פיקוד העורף על מפה חיה, ב־14 שפות.</b><br>חינם, בקוד פתוח, ורץ על המחשב שלכם.</p>

<p align="center">
  <a href="https://solvaris-studio.github.io/RedAlert/"><img src="https://img.shields.io/badge/Try-the_demo-E5383B?style=for-the-badge" alt="לנסות את ההדגמה"></a>
</p>

<p align="center"><a href="README.md">English</a> · <b>עברית</b> · <a href="docs/readme/README.ar.md">العربية</a> · <a href="docs/readme/README.ru.md">Русский</a> · <a href="docs/readme/README.uk.md">Українська</a> · <a href="docs/readme/README.fr.md">Français</a> · <a href="docs/readme/README.es.md">Español</a> · <a href="docs/readme/README.ro.md">Română</a> · <a href="docs/readme/README.hi.md">हिन्दी</a> · <a href="docs/readme/README.th.md">ไทย</a> · <a href="docs/readme/README.tl.md">Filipino</a> · <a href="docs/readme/README.zh-CN.md">简体中文</a></p>

<p align="center"><img src="docs/screenshot.jpg" width="800" alt="המסך הראשי של צפיר: מפת ההתרעות"></p>

<div dir="rtl">

> ⚠️ **למידע בלבד.** צפיר לא מחליף את ההנחיות של פיקוד העורף. תמיד פועלים לפי הגורמים הרשמיים.
>
> ההדגמה מציגה **התרעות מומצאות בלבד** ואף פעם לא מקבלת אמיתיות, ופס בראש העמוד אומר זאת. להתרעות אמיתיות מריצים את השרת מכתובת בישראל (ראו [איך מתחילים](#איך-מתחילים)).

## מה הוא עושה

- **מפה חיה** של ההתרעות הפעילות, עם היסטוריה, מפת חום ותצוגת לוויין.
- **מה עושים עכשיו:** זמן ההגעה למרחב מוגן בכל יישוב, ספירה לאחור והנחיות ההתגוננות.
- **התרעות לפי בחירה:** רק לערים המועדפות, עם קול שמקריא את שמות היישובים, צופר ושעות שקטות בלילה.
- **מקלטים ציבוריים אמיתיים** בתל אביב־יפו, בירושלים ובחיפה, עם ניווט. בשאר הערים הנקודות הן דוגמאות, וכך הן גם מסומנות.
- **היסטוריה שנשמרת במכשיר**, עם חיפוש, השוואה בין ימים וייצוא ל־CSV או ל־JSON.
- **לכולם:** 14 שפות, מימין לשמאל כשצריך, ניגודיות גבוהה, תמיכה בקורא מסך ופחות תנועה.
- **מותקן כאפליקציה** בטלפון או במחשב, ומציג את הנתונים האחרונים כשאין חיבור.
- **לא מנחש מיקום.** התרעה ביישוב לא מוכר מופיעה ברשימה כ"מיקום לא ידוע", ולא על המפה.

<details>
<summary><b>כל התכונות</b></summary>

#### מפה וויזואליזציה
- 🗺️ **מפה אינטראקטיבית** — Leaflet.js עם dark/light tiles
- 📍 **מרקרים אנימטיביים** — פעימה אדומה לאזעקות פעילות, אפור להיסטוריה
- 🧲 **Marker Clustering** — קיבוץ מרקרים אוטומטי בזום רחוק
- 🔥 **מפת חום** — שכבה ויזואלית לאזורים עם ריכוז אזעקות
- 🏛️ **מקלטים ציבוריים** — שכבת מקלטים על המפה, כולל ניווט (Waze/Google Maps) מכל מרקר. נתונים אמיתיים לתל אביב-יפו, ירושלים וחיפה; שאר הערים illustrative (ראה `SHELTERS_URL`)
- 📍 **המיקום שלי** — GPS + מרחק בק"מ מכל אזעקה
- 🛰️ **תצוגת לוויין** — שכבת Esri World Imagery חינמית (ללא מפתח API), toggle בכפתור 🛰️

#### אזעקות ומידע
- ⏱️ **זמן מיגון** — לכל ישוב (~57 ישובים מובנים) לפי נתוני פיקוד העורף
- ⏳ **ספירה לאחור חיה** — "נותרו 23 שניות" על כל אזעקה פעילה
- 🛡️ **הנחיות התגוננות** — פאנל ירוק עם הנחיות + countdown מרכזי
- 🔍 **Fuzzy city matching** — "תל אביב - יפו" מוצא "תל אביב"
- 🔎 **סינון וחיפוש** — לפי אזור, סוג אזעקה, טווח זמן, וחיפוש חופשי לפי שם יישוב
- 📜 **טאב היסטוריה** — כל האזעקות שנשמרו ב-IndexedDB (לא רק האחרונות בזיכרון), עם טווח תאריכים (היום/אתמול/שבוע/חודש/הכל) וחיפוש

#### התראות
- 🔔 **Push Notifications** — התראות מערכת (Browser Notification API)
- 📡 **Web Push** — VAPID keys + Service Worker (עם `npm i web-push`); ⭐ מועדפות עוברות לשרת ומסננות את הפושים אוטומטית
- 🗣️ **TTS הכרזה קולית** — הקראת שמות הערים בהתרעה, בכל אחת מ-14 השפות הנתמכות; כל הערים החדשות באותו batch נקראות יחד בקריאה אחת
- 📢 **לולאת צופר** — סירנה ישראלית (400-900Hz) בזמן אזעקה פעילה
- 🌙 **מצב שקט (DND)** — ללא צליל בין 23:00-07:00
- ⭐ **ערים מועדפות** — Push רק על ערים שבחרת
- 📢 **Discord webhook** — שליחת embed לערוץ Discord על כל אזעקה אמיתית חדשה (`DISCORD_WEBHOOK_URL`)

#### סטטיסטיקה
- 📊 **ציר זמן 24 שעות** — גרף Canvas בזמן אמת
- 📈 **השוואה היסטורית** — היום vs אתמול vs ממוצע שבועי (IndexedDB)
- 📥 **ייצוא CSV/JSON** — עם BOM לעברית ב-Excel

#### נגישות ורב-לשוניות
- 🌐 **14 שפות** — עברית, אנגלית, ערבית, רוסית, אמהרית, תיגרינית, תאילנדית, טאגלוג, אוקראינית, צרפתית, ספרדית, רומנית, הינדי, סינית + RTL/LTR אוטומטי (נבחרו לפי קהילות משמעותיות בישראל — עולים, עובדים זרים ומבקשי מקלט; תרגומי אמהרית/תיגרינית הם best-effort ומומלץ אימות ע״י דובר native)
- 🕐 **שעון דיגיטלי** — שעון 24 שעות עם שניות בכותרת
- ♿ **ARIA** — roles, aria-live, sr-only, keyboard navigation
- 🔲 **ניגודיות גבוהה** — מצב high contrast לכבדי ראייה
- 🎬 **Reduced motion** — כיבוד `prefers-reduced-motion`
- 🌙 **Auto dark mode** — `prefers-color-scheme` + זיהוי שעת לילה

#### מובייל ו-PWA
- 🆕 **טאב "עדכונים"** — רשימת השינויים האחרונים בתוך האפליקציה עצמה, כולל פופאפ "מה חדש" חד-פעמי אחרי כל עדכון גרסה
- 📱 **Bottom navigation** — סרגל ניווט תחתון למובייל עם bottom sheet
- 📲 **PWA** — ניתן להתקנה ממובייל ודסקטופ ("הוסף למסך הבית")
- 🔄 **Service Worker** — network-first + cache fallback
- 📵 **Offline** — זיהוי אוטומטי + טעינה מ-IndexedDB

#### שרת ו-Operations
- ⚡ **SSE** — Server-Sent Events, fallback ל-polling
- 📦 **Gzip** — דחיסה אוטומטית לכל תוכן > 1KB
- 🛡️ **CSP + Security** — Content-Security-Policy, X-Frame-Options, rate limiting
- 🔄 **Fallback** — מעבר אוטומטי למקור גיבוי אחרי 5 כשלונות OREF
- 📡 **Health webhook** — POST לכל URL כשהמערכת degrade
- 🛡️ **Admin dashboard** — `/admin` עם 12 מטריקות בזמן אמת
- 📄 **File logging** — רוטציה 10MB × 5 קבצים
- 💾 **IndexedDB** — היסטוריה מקומית ששורדת רענון

</details>

## איך מתחילים

צריך [Node.js](https://nodejs.org/) 18 ומעלה. אין מה להתקין ואין מפתח לבקש.

</div>

```bash
git clone https://github.com/solvaris-studio/RedAlert.git tzafir
cd tzafir
node server.js
# → http://localhost:3000
```

<div dir="rtl">

או עם Docker: ‏`docker-compose up -d`.

**מריצים על מחשב או שרת בישראל.** פיקוד העורף דוחה פניות ממרכזי נתונים בחו"ל, ולכן שרת שם יעלה אבל לא יקבל התרעות, והאפליקציה תאמר שאין חיבור.

[מדריך האירוח העצמי](docs/SELF-HOSTING.he.md) מסביר על התראות לטלפון, HTTPS, בוט Telegram, ‏Discord, הטמעת המפה באתר, ה־API וכל ההגדרות.

## איך זה עובד

```mermaid
flowchart LR
  OREF["פיקוד העורף<br/>alerts.json"] -->|polling כל 2s| SRV["server.js"]
  SRV -->|SSE /api/stream| CLIENT["index.html"]
  SRV -->|REST /api/*| CLIENT
  SRV --> STORE[("store בזיכרון<br/>עד 5000")]
  STORE -.snapshot.-> SNAP[".store-snapshot.json"]
  SRV -.אופציונלי.-> DISCORD["Discord webhook"]
  SRV -.אופציונלי.-> PUSH["Web Push subscribers"]
  SRV -.אחרי 5 כשלונות.-> FALLBACK["FALLBACK_ALERT_URL(S)"]
  BOT["telegram-bot.js"] -->|polling עצמאי| SRV
  ADMIN["/admin dashboard"] -->|Basic Auth| SRV
  CLIENT --> IDB[("IndexedDB<br/>היסטוריה ארוכת-טווח")]
  CLIENT --> MAP["Leaflet<br/>+ לוויין/שמות מקומות"]
```

<details>
<summary><b>מבנה הפרויקט</b></summary>

```
tzafir/
├── server.js              # שרת Node.js — proxy, SSE, API, PWA, admin, snapshot
├── index.html             # קליינט — מפה, UI, כל הלוגיקה (טוען lib.js)
├── lib.js                 # מקור-אמת יחיד: data + פונקציות פניניות (UMD; קליינט + טסטים)
├── package.json           # Metadata + npm scripts
├── Dockerfile             # Docker image + healthcheck
├── docker-compose.yml     # One-click deployment
├── fly.toml               # Fly.io deployment config
├── telegram-bot.js        # בוט טלגרם (עצמאי)
├── test/
│   ├── unit.js             # בדיקות יחידה (node:test) ל-lib.js
│   ├── integration.js      # אינטגרציה ברמת API: mock OREF → server → SSE
│   └── e2e.js               # E2E בדפדפן אמיתי (Playwright)
├── scripts/
│   ├── release-banner.mjs  # מייצר את הבאנר הממותג לכל release
│   └── smoke.mjs           # בדיקת smoke לאתר פרוס (חובה לפני תיוג release)
├── docs/
│   ├── openapi.yaml        # OpenAPI 3.0.3 spec (מוגש ב-/api/spec)
│   ├── ARCHITECTURE.md     # Technical depth (English; Hebrew: ARCHITECTURE.he.md)
│   └── screenshot.jpg      # תמונת ה-README
├── release-banners/        # באנר ממותג לכל גרסה (vX.Y.Z.png)
├── .github/                # CI + deploy workflows, CONTRIBUTING.md, SECURITY.md, Dependabot, issue/PR templates
├── AGENTS.md               # הוראות עבודה לסוכני קוד (Codex/Grok/Cursor/...) — מקור האמת
├── CLAUDE.md               # הפניה ל-AGENTS.md (Claude Code)
├── CHANGELOG.md            # היסטוריית גרסאות
├── README.he.md            # אתה פה (English: README.md)
├── LICENSE                 # MIT
└── .gitignore              # logs, secrets, snapshot, node_modules
```

> 🗺️ **דיוק מיקום:** אזעקה לעיר שאינה במאגר הקואורדינטות (`lib.js` → `CITIES`) **לא מוצבת במיקום אקראי על המפה** — היא מופיעה ברשימה עם תווית "מיקום לא ידוע". זו אפליקציית בטיחות; מרקר במקום שגוי מטעה יותר ממרקר חסר.

</details>

<details>
<summary><b>בדיקות</b></summary>

```bash
node test/unit.js           # node:test runner — 100+ unit tests (incl. full i18n key-parity)
node test/integration.js    # API-level integration: mock OREF → server → SSE (16 assertions, incl. dead feed → degraded)
node test/e2e.js            # real-browser E2E via Playwright (needs Chrome/Edge installed locally)
npm run test:all            # כל השלושה
npm run lint                # ESLint (flat config, devDependency)
```

CI ב-[.github/workflows/test.yml](.github/workflows/test.yml) — מריץ unit + integration על Node 18/20/22 (Ubuntu) + Node 20 (Windows + macOS), ועוד job נפרד ל-E2E על Chrome המובנה של ה-runner. Dependabot ב-[.github/dependabot.yml](.github/dependabot.yml) — שבועי ל-npm, חודשי ל-GitHub Actions ול-Docker.

`test/unit.js` משתמש ב-`node:test` המובנה (Node 18+) ובודק פונקציות פניניות (escapeHtml, formatShelter, shelterClass, distanceKm, isDND, fuzzyMatch, isRTL) וכן ששלל 14 השפות ב-`LN` חולקות בדיוק את אותו סט מפתחות. `test/integration.js` מקים שרת mock של OREF, מצביע אליו דרך `OREF_URL_OVERRIDE`, ובודק שאזעקה זורמת ל-`/api/alerts`, ל-SSE, ול-`/api/health` (12 assertions) — הכל ברמת API, בלי דפדפן. `test/e2e.js` מריץ Chrome אמיתי דרך Playwright (`channel:'chrome'`, לא מוריד דפדפן bundled) ובודק רגרסיות UI קונקרטיות מהיסטוריית הפרויקט (פוקוס בחיפוש, שימור טאב, רוחב ניווט מובייל, תוויות מקלטים, צבעי option).

קונפיג ESLint ב-[eslint.config.js](eslint.config.js) (flat config) — מינימלי, מתמקד בחיפוש באגים אמיתיים (`no-unused-vars`, `no-undef`, `no-redeclare`, `eqeqeq`); לא אכפתי לסגנון בכוונה כי הקוד דחוס במכוון.

</details>

צפיר נקרא קודם "מפת אזעקות ישראל". הוא נבנה בעזרת AI ונבדק בידי המפתח. הטקסטים באמהרית ובתיגרינית באפליקציה הם מיטב המאמץ, ועוד צריכים בדיקה של דוברי השפה.

## תרומה לקוד ואבטחה

- [CONTRIBUTING.md](.github/CONTRIBUTING.md): הכנת הסביבה, בדיקות וסגנון. [ROADMAP.md](ROADMAP.md): מה מתוכנן. [CHANGELOG.md](CHANGELOG.md): מה השתנה.
- [SECURITY.md](.github/SECURITY.md): איך מדווחים על בעיה, ורשימת בדיקה לשרת ציבורי.

## רישיון

[MIT](LICENSE). נתונים: [פיקוד העורף](https://www.oref.org.il/). מפה: [Leaflet](https://leafletjs.com/) ו־[CARTO](https://carto.com/).

</div>

<!-- solvaris-links:start -->

---

<p align="center" dir="rtl">
  <b>נוצר על ידי Solvaris</b><br>
  <a href="https://solvaris-website.pages.dev/he/projects/tzafir/">דף הפרויקט</a> · <a href="https://solvaris-website.pages.dev/he/">עוד אפליקציות, משחקים ותוספים</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/@solvaris-studio"><img src="https://img.shields.io/badge/YouTube-FF0000?logo=youtube&amp;logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/sol.varis/"><img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&amp;logoColor=white" alt="Instagram"></a>
  <a href="https://www.tiktok.com/@solvaris1"><img src="https://img.shields.io/badge/TikTok-000000?logo=tiktok&amp;logoColor=white" alt="TikTok"></a>
</p>

<p align="center" dir="rtl">
  הפרויקט חינמי. אם הוא עוזר לכם, אפשר לתמוך בפיתוח שלו:
</p>

<p align="center">
  <a href="https://ko-fi.com/solvaris1"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://buymeacoffee.com/solvaris"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&amp;logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://www.patreon.com/c/Solvaris"><img src="https://img.shields.io/badge/Patreon-FF424D?logo=patreon&amp;logoColor=white" alt="Patreon"></a>
</p>

<!-- solvaris-links:end -->
