<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/hero/hero-main-light.png">
    <img src="assets/hero/hero-main-dark.png" width="100%" alt="Dream Codex: a dream journal for iOS, Android, web and desktop, shown on three phone screens with the journal, a dream entry and the sleep sounds screen">
  </picture>
</p>

<p align="center">
  <img alt="Status: live" src="https://img.shields.io/badge/status-live%20on%20web%20%26%20Google%20Play-A788F0?style=flat-square&labelColor=0D0921">
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-iOS%20%C2%B7%20Android%20%C2%B7%20Web%20%C2%B7%20Desktop-7CB2E9?style=flat-square&labelColor=0D0921">
  <img alt="Version 1.0.0" src="https://img.shields.io/badge/version-1.0.0-C4B5FD?style=flat-square&labelColor=0D0921">
  <a href=".github/workflows/docs-quality.yml"><img alt="Docs CI" src="https://img.shields.io/github/actions/workflow/status/anurag-bains/dream-codex-showcase/docs-quality.yml?label=docs%20CI&style=flat-square&labelColor=0D0921"></a>
  <img alt="License: all rights reserved" src="https://img.shields.io/badge/license-all%20rights%20reserved-E892A6?style=flat-square&labelColor=0D0921">
</p>

# Dream Codex

**Catch dreams before they fade.**

> **The 30-second version**
>
> - **Built and shipped solo:** live on the web and Google Play, in review on the App Store.
> - **Full stack:** React Native and Expo on four platforms, Supabase Postgres with row level security, edge functions, payments and CI/CD.
> - **Built to be trusted:** 117 unit tests, paid features and daily limits enforced in the database, and dream text never sent to analytics.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/readme/stats-light.png">
    <img src="assets/readme/stats-dark.png" width="100%" alt="Key numbers: 4 platforms from one TypeScript codebase, 117 unit tests, 7 edge functions, 15 Postgres tables with row level security, 20 migrations">
  </picture>
</p>

<p align="center">
  <img src="assets/readme/demo-loop.webp" width="100%" alt="A short loop through four real screens: the searchable journal, a dream entry with its painting, the sleep sounds mixer, and the privacy settings">
</p>

You wake up from the wildest dream and a minute later it is gone. Dream Codex is a dream journal built for that minute: speak or type the dream half asleep, read a plain-language reading of what it might mean, and watch the people, places, moods and symbols that keep coming back. It runs on iPhone, Android, the web and the desktop from one codebase, syncs between them, and works offline.

<p align="center">
  <a href="https://labs.codexcorp.ca/dream-codex-app/"><b>🌐 Website</b></a> ·
  <a href="https://labs.codexcorp.ca/dream-codex-app/app/"><b>Open the web app</b></a> ·
  <a href="https://labs.codexcorp.ca/dream-codex-app/"><b>Get it on Google Play</b></a> ·
  <b>App Store (in review)</b>
</p>

---

## 🌙 What it does

| | | |
|:--|:--|:--|
| **Capture by voice or text**<br>Speak and it transcribes, or jot a few lines. A title is suggested for you. | **Read what it might mean**<br>A calm, structured reading with the symbols and themes pulled out. | **Dream art**<br>Each dream can get its own painting, stored privately and shown through short-lived links. |
| **A journal you can search**<br>List, tiles or calendar. Sort by date, rating, mood or genre. | **See your patterns**<br>Totals, lucid count, mood trends, recurring symbols, badges and a yearly recap. | **Wind down**<br>Ambient loops and brain-wave frequencies, single or mixed, with favourites. |
| **Private by design**<br>A passcode and biometric vault for sensitive dreams, a 30 day recycle bin, export and full account deletion. | **Share with friends**<br>Share a dream to a friends-only wall, with likes, threaded comments, report and block. | **Gentle reminders**<br>A nudge with its own chime, plus home-screen widgets on iPhone and Android. |

## 📱 In the app

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/readme/screens-light.png">
    <img src="assets/readme/screens-dark.png" width="100%" alt="Four app screens side by side: the journal, a dream entry titled The endless library with its painting, the sleep sounds mixer, and settings with the secure vault">
  </picture>
</p>

<sub>All screens use a demo account with fictional dreams. No real user data appears anywhere in this repository. Shot list for the full demo video: <a href="docs/media-shot-list.md">docs/media-shot-list.md</a>.</sub>

## 🧭 How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#28224E','primaryTextColor':'#FAF7F2','primaryBorderColor':'#A788F0','lineColor':'#A788F0','textColor':'#7E6BD8','edgeLabelBackground':'#1F1A3E'}}}%%
flowchart LR
  A[Install] --> B[Onboarding<br/>pick a theme]
  B --> C[Free trial<br/>starts]
  C --> D[Wake up and<br/>capture a dream]
  D --> E[Reading, title<br/>and art]
  E --> F[Journal and<br/>Insights]
  F --> G[Reminder the<br/>next morning]
  G --> D
  F --> H[Share to the<br/>friends wall]
```

## 🏗️ Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/readme/architecture-light.png">
    <img src="assets/readme/architecture-dark.png" width="100%" alt="Architecture: iOS, Android, web and desktop clients talk to Supabase, where auth, private storage, edge functions and Postgres live. Edge functions call Workers AI; RevenueCat and Stripe update entitlements through signed webhooks; Postgres queues email through Resend">
  </picture>
</p>

<details>
<summary><b>How each layer works</b></summary>

- **Clients.** One TypeScript codebase renders the iPhone, Android and web apps. The desktop app is the web build inside an Electron shell for macOS, Windows and Linux.
- **Data.** Every dream is written to a local cache first, then mirrored to Postgres. Conflicts resolve by last write wins on a client-authored timestamp, so the app works fully offline. Row level security limits every row to its owner.
- **Edge functions.** The only path to the paid services. Each call checks the session token and MFA level, screens the text with a safety model, then runs the text or image model. Dream art lands in a private bucket and is served through signed URLs that expire.
- **Billing.** In-app purchases on the stores and card checkout on web and desktop. Only verified webhooks can grant access; the client never writes its own entitlement.
- **Email.** Welcome and lifecycle email is queued by database triggers and sent in the background, with a log that prevents duplicates.

</details>

Five diagrams (context, containers, a request sequence, deployment and sync): [docs/architecture.md](docs/architecture.md)

## 🧰 Tech stack

**React Native · Expo · TypeScript · Electron · Supabase (Postgres, Auth, Storage, Edge Functions) · Cloudflare Workers AI · RevenueCat · Stripe · Resend · PostHog · Vitest · GitHub Actions · EAS**

<details>
<summary><b>Full stack with the reason for each choice</b></summary>

| Area | Tools | Why |
|---|---|---|
| Mobile and web | React Native 0.88, Expo SDK 58, Expo Router, TypeScript (strict) | One codebase for four platforms, typed routes, over-the-air updates for JS-only fixes |
| Desktop | Electron | Wraps the web build; replaced an earlier shell whose WebKit storage hung on start-up |
| Backend | Supabase: Postgres with row level security, Auth, Storage, Deno Edge Functions | Security lives in the database, not in client code |
| Inference | Cloudflare Workers AI: Llama 3.3 (text), FLUX.1-schnell (images), Llama Guard (safety) | Pay per call, no GPU to run, all behind the server |
| Payments | RevenueCat (App Store, Google Play) and Stripe Checkout (web, desktop), both via signed webhooks | Store rules on mobile, lower fees on web |
| Email | Postgres triggers, pg_cron and pg_net calling Resend | Email works even when no app is open |
| Analytics | PostHog | Usage events only, never dream content |
| Quality | Vitest, `tsc --noEmit`, GitHub Actions, EAS Build and Update | Every push is type-checked and tested before it ships |

</details>

## 🗂️ Data model

15 tables, each with owner-only row level security. Paid status, daily limits and the word filter are enforced in Postgres, not by app code.

<details>
<summary><b>Entity relationship diagram</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#28224E','primaryTextColor':'#FAF7F2','primaryBorderColor':'#A788F0','lineColor':'#A788F0','textColor':'#7E6BD8'}}}%%
erDiagram
  USER ||--|| PROFILE : has
  USER ||--|| PREFERENCES : has
  USER ||--o{ DREAM : writes
  USER ||--o| PUBLIC_PROFILE : shows
  USER ||--o{ FRIENDSHIP : "requests / accepts"
  DREAM ||--o| SHARED_DREAM : "may be shared as"
  SHARED_DREAM ||--o{ COMMENT : receives
  SHARED_DREAM ||--o{ LIKE : receives
  COMMENT ||--o{ COMMENT : "replies to"
  USER ||--o{ REPORT : files
  USER ||--o| TRIAL : starts
```

A simplified public version of the schema. Field-level detail: [docs/data-model.md](docs/data-model.md)

</details>

## 🚀 CI/CD

Four GitHub Actions workflows behind one gate: nothing ships unless the type check and all 117 tests pass.

<details>
<summary><b>Pipeline diagram and how releases ship</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#28224E','primaryTextColor':'#FAF7F2','primaryBorderColor':'#A788F0','lineColor':'#A788F0','textColor':'#7E6BD8','edgeLabelBackground':'#1F1A3E'}}}%%
flowchart LR
  P[Push or PR] --> T[Type check] --> U[117 unit tests]
  U -->|main| O[Over-the-air<br/>update]
  U -->|version tag| B[Store builds<br/>iOS + Android] --> S[Store submit]
  U -->|web tag| R[Web release<br/>zip] --> L[Pinned and<br/>deployed]
  U -->|manual| E[Desktop installers<br/>mac · win · linux]
```

Four workflows, one gate: nothing ships unless the type check and the test suite pass. JS-only fixes reach phones in minutes as an over-the-air update; anything native waits for a store build. The web app ships as a versioned release that the website pins, so a rollback is changing one tag. More: [docs/ci-cd.md](docs/ci-cd.md)

</details>

## 🔧 Engineering highlights

| Problem | Approach | Result |
|---|---|---|
| Dreams are captured half asleep, often with no signal | Local-first cache with background sync and last-write-wins on a client timestamp | Capture never waits on the network; the same journal appears on every device |
| Paid models must not be callable from a client | Every call goes through edge functions that check the session and MFA level, apply a per-user rate limit and a safety screen, with a daily dream limit enforced in Postgres | No model key ever ships in an app; use is capped per user |
| Users could grant themselves a subscription | A database trigger pins the entitlement field for every caller except the server; only signed store and checkout webhooks change it | A modified client cannot unlock paid features |
| A social wall invites abuse | Report and block on posts, comments and profiles, plus a word filter enforced by Postgres | Meets store rules for user-generated content |
| One codebase, five targets, small team | Pure domain logic kept free of UI imports and unit-tested in Node | 117 tests run in about 3 seconds on every push |

## 🔐 Security and privacy

Auth uses PKCE with email, Google and Apple sign-in, optional passkeys and server-checked MFA. Every table has owner-only row level security. Sensitive dreams can be locked in a vault behind a salted passcode hash or biometrics. Traffic is HTTPS only. Dream text goes to the inference service only when the user asks for a reading, and analytics never include dream content. Users can export everything or delete their account from inside the app. Details: [docs/security-privacy.md](docs/security-privacy.md)

## ✅ Quality

117 unit tests across 17 suites cover the domain layer (stats, streaks, badges, limits, reminders, sync, zodiac and more), with 75% line coverage there. Every screen has been run through an automated tour on the iPhone simulator, including the foldable layout. Strategy and tooling: [docs/testing.md](docs/testing.md)

## 🗺️ Roadmap

- **Shipped:** 1.0.0 on the web and Google Play; desktop installers; widgets; reminders; friends wall.
- **Next:** App Store release (in review); a redesigned set of screens.

See [docs/roadmap.md](docs/roadmap.md)

## 👋 About the developer

Built end to end by **Anurag Bains** under Codex Labs, a Codex Corp company: design, app, backend, CI/CD and store release.
[Portfolio](https://anuragbains.com) · [GitHub](https://github.com/anurag-bains) · [LinkedIn](https://www.linkedin.com/in/anuragbains/)

---

<sub>Source code is proprietary and not included in this repository. Documentation, images and media © 2026 Codex Corp. All rights reserved. See <a href="LICENSE">LICENSE</a>.</sub>
