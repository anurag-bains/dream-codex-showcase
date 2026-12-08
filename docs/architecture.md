# Architecture

Dream Codex is one TypeScript codebase that ships to iPhone, Android, the web and the desktop, backed by a managed Postgres platform and a small set of server functions. This page walks through each layer and the reasons behind it.

## System context

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#28224E','primaryTextColor':'#FAF7F2','primaryBorderColor':'#A788F0','lineColor':'#A788F0','textColor':'#7E6BD8','edgeLabelBackground':'#1F1A3E'}}}%%
flowchart LR
  U((Dreamer)) --> APP[Dream Codex<br/>phone · web · desktop]
  APP --> BE[Backend<br/>auth · data · functions]
  BE --> AI[Inference API]
  BE --> MAIL[Email delivery]
  STORES[App stores and<br/>card checkout] --> BE
  CI[GitHub Actions<br/>and build service] --> APP
```

## Containers

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#28224E','primaryTextColor':'#FAF7F2','primaryBorderColor':'#A788F0','lineColor':'#A788F0','textColor':'#7E6BD8','edgeLabelBackground':'#1F1A3E'}}}%%
flowchart TB
  subgraph Client[Client app]
    UI[Screens<br/>Expo Router]
    ST[State providers<br/>auth · dreams · social]
    DOM[Domain logic<br/>pure TypeScript]
    REPO[Repository]
    CACHE[(Local cache)]
  end
  subgraph Server[Backend]
    AUTH[Auth]
    PG[(Postgres + RLS)]
    FN[Edge functions]
    OBJ[(Private storage)]
  end
  UI --> ST --> REPO
  ST --> DOM
  REPO --> CACHE
  REPO -- background sync --> PG
  UI -- reading · art --> FN
  FN --> OBJ
  style DOM fill:#A788F0,color:#0D0921,stroke:#C4B5FD
```

## Layers

**Screens and navigation.** File-based routes with typed links. Five tabs (Tonight, Journal, Sleep, Insights, Profile) and stack screens for the vault, recycle bin, reminders, horoscope, friends and settings. Layouts adapt from a phone to a foldable to a desktop window with a sidebar.

**State.** Three providers hold the session, the dream collection and the social graph. Screens read from them and never talk to the network directly.

**Domain logic.** Stats, streaks, badges, moods, symbols, frequency, zodiac, reminders, limits and the yearly recap are pure functions with no UI imports. That keeps them fast to test and identical on every platform.

**Repository and sync.** Data is a keyed collection: one document per dream plus two singletons, the profile and preferences. Writes land in the local cache immediately and are mirrored to Postgres in the background. Each write carries a client timestamp and the newest write wins, which is the right trade for a single-author journal and keeps the app usable offline.

**Edge functions.** Eight server functions cover the reading and title, dream art, account deletion, checkout sessions, the billing portal and two billing webhooks. Functions are the only place that holds third-party keys.

**Desktop.** An Electron shell loads the web build from a custom protocol, adds native notifications and builds installers for macOS, Windows and Linux.

## Key flow: a dream gets its reading

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#28224E','primaryTextColor':'#FAF7F2','primaryBorderColor':'#A788F0','lineColor':'#A788F0','textColor':'#7E6BD8','actorBkg':'#28224E','actorTextColor':'#FAF7F2','signalColor':'#A788F0','signalTextColor':'#7E6BD8','noteBkgColor':'#1F1A3E','noteTextColor':'#FAF7F2'}}}%%
sequenceDiagram
  actor U as Dreamer
  participant A as App
  participant C as Local cache
  participant F as Edge function
  participant M as Inference API
  participant D as Postgres
  U->>A: Speak the dream
  A->>C: Save draft instantly
  A-->>D: Background sync
  U->>A: Ask for a reading
  A->>F: Request + session token
  F->>F: Check token, MFA level, rate limit
  F->>M: Safety screen
  F->>M: Generate reading
  M-->>F: Structured text
  F-->>A: Reading
  A->>C: Save reading on the dream
  A-->>D: Background sync
```

## Deployment map

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#28224E','primaryTextColor':'#FAF7F2','primaryBorderColor':'#A788F0','lineColor':'#A788F0','textColor':'#7E6BD8','edgeLabelBackground':'#1F1A3E'}}}%%
flowchart LR
  GH[GitHub Actions] --> EAS[Cloud build<br/>and OTA service]
  EAS --> AS[App Store]
  EAS --> GP[Google Play]
  EAS -. OTA .-> PH[Installed apps]
  GH --> REL[GitHub Release<br/>web zip · installers]
  REL --> CDN[Static hosting<br/>on a global CDN]
  REL --> DESK[Desktop downloads]
  PH & CDN & DESK --> BE[Managed backend<br/>single region]
```

The web app and landing page are static files on a global CDN. The backend runs in one region with managed backups. Analytics and error reports never include dream text.

## State and sync model

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#28224E','primaryTextColor':'#FAF7F2','primaryBorderColor':'#A788F0','lineColor':'#A788F0','textColor':'#7E6BD8'}}}%%
stateDiagram-v2
  [*] --> Local: write
  Local --> Pending: queued
  Pending --> Synced: upload ok
  Pending --> Pending: offline, retry later
  Synced --> Local: edited again
  Synced --> Merged: newer copy from another device
  Merged --> Synced: newest timestamp wins
```
