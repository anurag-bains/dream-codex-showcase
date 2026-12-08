# Technical decisions

Short records of the choices that shaped the product: what was picked, what was considered, and why.

## 1. React Native with Expo over separate native apps

**Context.** Four platforms, one developer.
**Decision.** One TypeScript codebase on Expo, with the web build reused for desktop.
**Why.** Shared domain logic and screens, over-the-air updates, and cloud builds for iOS without keeping a fleet of Macs in sync.
**Trade-off.** Native features such as widgets need native modules and a full store build.

## 2. Local-first storage with last-write-wins sync

**Context.** Dreams are captured the moment someone wakes up, often offline.
**Decision.** Write to a local cache first, sync in the background, resolve conflicts by the newest client timestamp.
**Why.** A dream journal has one author, so true merge conflicts are rare and the simple rule is predictable.
**Trade-off.** Two devices editing the same dream at once keep the later edit only.

## 3. Security in the database, not the client

**Context.** A client can always be modified.
**Decision.** Row level security on every table, a trigger that pins the subscription entitlement, the daily limit counted in Postgres, and a word filter on shared text.
**Why.** Rules that live in the database hold no matter which client calls.

## 4. Server functions as the only path to paid services

**Decision.** Readings, titles and art are generated only inside edge functions that verify the session and MFA level, apply a rate limit and run a safety screen first.
**Why.** No third-party key ships in an app, and cost is capped per user.

## 5. Electron over a lighter desktop shell

**Context.** The first desktop shell used the system WebKit view.
**Decision.** Switched to Electron.
**Why.** The WebKit view hung on local storage at start-up. Electron ships its own Chromium, so the desktop app behaves exactly like the tested web build.
**Trade-off.** Larger installers.

## 6. Hosted open models over a single vendor

**Decision.** Text, image and safety models run on a pay-per-call inference platform.
**Why.** No GPUs to run, one bill, and models can be swapped behind the function without an app release.

## 7. Store purchases on mobile, card checkout on web and desktop

**Decision.** In-app purchases on iOS and Android, card checkout elsewhere; both report through signed webhooks to one entitlement.
**Why.** Store rules require in-app purchase on mobile; web avoids the store fee. One entitlement means the plan follows the user everywhere.
