<div align="center">
  <img src="assets/banner.png" alt="Ahmed Algabri — Mobile Developer (Flutter)" width="100%" />
  <br /><br />
  <p>
    <a href="https://www.ahmedalgabri.com/"><img src="https://img.shields.io/badge/Portfolio-ahmedalgabri.com-0F172A?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Portfolio"/></a>
    <a href="https://www.linkedin.com/in/ahmed-algabri/"><img src="https://img.shields.io/badge/LinkedIn-ahmed--algabri-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
    <a href="mailto:eng.ahmed.algabri@gmail.com"><img src="https://img.shields.io/badge/Email-eng.ahmed.algabri%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  </p>
</div>

## Hi, I'm Ahmed 👋

**Mobile Developer (Flutter) in Riyadh.** I build complete products: the mobile app, the backend, and the admin tools that run it.

- 🚚 **Now:** full-time at **Talabak Al Tayir**, a Saudi platform for delivery, rides, freight, and bookings. I built its support center and payments, and I'm building its Android and iOS apps in Flutter.
- 🤖 **Kromiqa:** an AI photo editor in Flutter with its own GPU backend (FastAPI + LaMa on RunPod, behind Cloudflare Workers) that handles 60-megapixel images.
- 📒 **Algabri ERP / POS:** offline accounting and point-of-sale apps for Saudi businesses, with ZATCA QR invoices and Arabic PDF reports.
- 🌐 **Before:** sole developer of 4 live product websites for Manazel Al-Musk (Makkah), with an anti-counterfeit code check.

Native Arabic speaker, so Arabic-first and RTL apps are home ground. **Open to Flutter / Mobile Developer roles in Riyadh or remote.**

---

## 👨‍💻 Experience

| Period | Role | Company | What I did |
| :--- | :--- | :--- | :--- |
| **Nov 2026 – Present** | Software & Systems Developer *(Full-time, remote)* | **[Talabak Al Tayir](https://altayirr.com/)** | 7 role-based portals (React, TypeScript, Node.js), support center with SLA tickets and Twilio calls/WhatsApp, Telr payments, Gemini support assistant; now building the Flutter apps |
| **Feb 2026 – Jul 2026** | Software Developer *(Part-time)* | **RichMaal** | Pages and modules for a business platform in React and Node.js; Odoo Sales workflows |
| **Dec 2024 – Nov 2025** | Web & Systems Developer *(Contract)* | **Manazel Al-Musk** | 4 live product websites and their shared admin dashboard, plus one-time 12-digit authenticity codes *(client code private)* |

---

## 📱 Featured Projects

### 🤖 [Kromiqa](https://github.com/AhmedAljbry/Kromiqa) — AI Photo Editor *(QA build · Google Play release in preparation)*

A bilingual Flutter photo editor: object removal, background blur, subject cut-out, filters, and perspective tools.

- **App:** Flutter, BLoC, go_router, on-device ML Kit segmentation, Google Play Billing, AdMob, Firebase (Auth, Firestore, Remote Config, Crashlytics, FCM).
- **Backend:** FastAPI running the LaMa model on RunPod serverless GPUs, behind a Cloudflare Workers gateway (HMAC auth, rate limiting, R2). Handles 60-megapixel images without downscaling.
- **Admin:** a separate Flutter operations console with MFA for GPU queues, users, subscriptions, and revenue.

[Repository](https://github.com/AhmedAljbry/Kromiqa) · [⬇ Download Android APK](https://github.com/AhmedAljbry/Kromiqa/releases/latest) · App source is private, demo on request

---

### 📒 [Algabri ERP](https://github.com/AhmedAljbry/Algabri-ERP) — Offline Accounting & Inventory

Double-entry accounting for several companies in one app, fully offline: 19 modules, a 30-table SQLite schema, and 12+ financial reports exported as Arabic PDFs. Money is stored as integers (no rounding errors), posted entries are locked by database triggers, and on-device integration tests caught and fixed deadlocks in 4 operations.

`Flutter` · `Dart` · `SQLite` · `Material 3` — [Source](https://github.com/AhmedAljbry/Algabri-ERP) · [⬇ Download Android APK](https://github.com/AhmedAljbry/Algabri-ERP/releases/latest)

<p align="center">
  <img src="https://raw.githubusercontent.com/AhmedAljbry/Algabri-ERP/main/screenshots/mockups/cinematic-phone.png" width="620" alt="Algabri ERP" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/AhmedAljbry/Algabri-ERP/main/screenshots/android/dashboard.jpg" width="200" alt="Algabri ERP dashboard" />
  <img src="https://raw.githubusercontent.com/AhmedAljbry/Algabri-ERP/main/screenshots/android/accounts-tree.jpg" width="200" alt="Algabri ERP chart of accounts" />
  <img src="https://raw.githubusercontent.com/AhmedAljbry/Algabri-ERP/main/screenshots/android/reports-overview.jpg" width="200" alt="Algabri ERP reports" />
</p>

---

### 🧾 [Algabri POS](https://github.com/AhmedAljbry/Algabri-POS) — Offline Point of Sale for Saudi Retail

Started from the open-source Nexus-POS and rebuilt it as an offline-first suite for 5 business types: grocery, shop, restaurant (tables), pharmacy (prescriptions), and lab (test panels). ZATCA QR invoices on thermal and A4 paper, camera and HID barcode scanning, and PBKDF2 + AES-GCM encrypted backups. Removed N+1 queries and added indexes so reports and search stay fast with 10,000 products and 3,000 invoices.

`Flutter` · `Drift (SQLite)` · `Riverpod` · `GoRouter` · `Kotlin` — [Source](https://github.com/AhmedAljbry/Algabri-POS) · [⬇ Download Android APK](https://github.com/AhmedAljbry/Algabri-POS/releases/latest)

<p align="center">
  <img src="assets/screenshots/algabri_pos/day1_offline.png" width="200" alt="Algabri POS keeps selling offline" />
  <img src="assets/screenshots/algabri_pos/day4_each_business.png" width="200" alt="Each business type sees its own catalog" />
  <img src="assets/screenshots/algabri_pos/day5_performance.png" width="200" alt="Tested with 10,000 products and 3,000 invoices" />
  <img src="assets/screenshots/algabri_pos/day2_one_tap.png" width="200" alt="One tap to record an exact cash sale" />
</p>

---

### ⚖️ [Mahokame](https://github.com/AhmedAljbry/mahokame_app) — Digital Court System *(graduation project, team lead)*

Connected Flutter apps for citizens, lawyers, and court staff on one Firebase backend: case filing, a lawyer directory, chat, and remote video hearings through ZEGOCLOUD, with FCM and SMS alerts.

`Flutter` · `Firebase` · `BLoC / Cubit` · `GetX` · `ZEGOCLOUD`

<p align="center">
  <img src="assets/screenshots/mahokame/screen-23.png" width="170" alt="Mahokame home" />
  <img src="assets/screenshots/mahokame/screen-39.png" width="170" alt="Mahokame services" />
  <img src="assets/screenshots/system_mohkema/screen-07.jpg" width="170" alt="Court admin dashboard" />
  <img src="assets/screenshots/system_mohkema/screen-19.jpg" width="170" alt="Court sessions" />
</p>

---

### 🕌 [Sirate Mustaqeem](https://github.com/AhmedAljbry/Sirate-Mustaqeem) — Quran & Prayer Companion

Built on an MIT-licensed base: a bilingual Arabic/English app with an offline Uthmani Quran reader, recitations, prayer times, Khatmah planner, and daily reminders. Cut the APK from 101.4 MB to 42.3 MB. Available on Uptodown.

`Flutter` · `BLoC / HydratedBloc` · `SQLite` — [Source](https://github.com/AhmedAljbry/Sirate-Mustaqeem) · [⬇ Download Android APK](https://github.com/AhmedAljbry/Sirate-Mustaqeem/releases/latest)

<p align="center">
  <img src="assets/screenshots/sirate/day1_offline.png" width="200" alt="Sirate Mustaqeem works offline" />
  <img src="assets/screenshots/sirate/day4_khatmah.png" width="200" alt="Khatmah planner" />
  <img src="assets/screenshots/sirate/w2_14_full_map.png" width="200" alt="Sirate Mustaqeem feature map" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/AhmedAljbry/Sirate-Mustaqeem/main/docs/reference-screenshots/2026-11-27/Screenshot_20261127_153005.jpg" width="160" alt="Sirate Mustaqeem home" />
  <img src="https://raw.githubusercontent.com/AhmedAljbry/Sirate-Mustaqeem/main/docs/reference-screenshots/2026-11-27/Screenshot_20261127_153020.jpg" width="160" alt="Khatmah progress" />
  <img src="https://raw.githubusercontent.com/AhmedAljbry/Sirate-Mustaqeem/main/docs/reference-screenshots/2026-11-27/Screenshot_20261127_153044.jpg" width="160" alt="Recitation" />
</p>

---

### More

- **[OneSport](https://github.com/AhmedAljbry/one-sport)** — live-sports Flutter app with an [admin dashboard](https://github.com/AhmedAljbry/dasbord-onesport) and a secure HLS player ([OneTV](https://github.com/AhmedAljbry/one-tv)).
- **[Sumifun](https://github.com/AhmedAljbry/sumifun)** — multilingual Flutter Web product-verification site (one of the Manazel Al-Musk websites).
- **[Portfolio](https://www.ahmedalgabri.com/)** — bilingual portfolio built with React, TypeScript, Vite, and Tailwind.

---

## 🛠️ Stack

- **Mobile:** Flutter · Dart · BLoC · Riverpod · go_router · Firebase · ML Kit · Google Play Billing · AdMob
- **Backend & Web:** Node.js · TypeScript · React · Python (FastAPI) · MySQL · PostgreSQL · SQLite/Drift
- **Cloud & Tools:** Cloudflare Workers · RunPod · Docker · Twilio · Git

<div align="center">
  <br />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=AhmedAljbry&layout=compact&theme=tokyonight&hide_border=true&bg_color=0b1324&title_color=38bdf8&text_color=e2e8f0" alt="Top languages" />
  <br /><br />
  <a href="https://www.linkedin.com/in/ahmed-algabri/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:eng.ahmed.algabri@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://www.ahmedalgabri.com/">Portfolio</a>
</div>
