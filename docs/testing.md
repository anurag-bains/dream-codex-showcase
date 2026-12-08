# Testing

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#28224E','primaryTextColor':'#FAF7F2','primaryBorderColor':'#A788F0','lineColor':'#A788F0','textColor':'#7E6BD8'}}}%%
flowchart TB
  E2E[Automated screen tour<br/>every screen, phone + foldable] --> INT[Database checks<br/>migrations on a local database]
  INT --> UNIT[117 unit tests · 17 suites<br/>domain, storage, hooks]
  style UNIT fill:#A788F0,color:#0D0921,stroke:#C4B5FD
```

| Level | Tooling | What it covers |
|---|---|---|
| Unit | Vitest in Node, no UI imports | Stats, streaks, badges, moods, symbols, limits, reminders, sync, zodiac, the yearly recap |
| Static | `tsc --noEmit` in strict mode | Every file, every push |
| Database | Migrations applied to a local database before production | Row level security, triggers, the word filter |
| End to end | A scripted QA mode that tours every screen on the iPhone simulator, open and closed foldable layouts | Layout, navigation, empty and full states |
| Store readiness | A pre-flight script for store policy checks | Permissions, data safety answers, required links |

**Budget.** The whole unit suite runs in about three seconds, so it runs on every push without slowing anyone down.

**Demo data.** Screenshots and the end-to-end tour use a seeded demo account with fictional dreams. Production data is never used for testing.

**Coverage.** 75% of lines in the domain layer, where the business rules live. Across all app source, including screens, it is 12%: screens are checked by the scripted tour above rather than by unit tests.
