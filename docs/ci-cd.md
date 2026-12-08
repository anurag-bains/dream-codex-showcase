# CI/CD

Four GitHub Actions workflows, one shared gate. Nothing reaches a user unless `tsc --noEmit` and the full test suite pass.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#28224E','primaryTextColor':'#FAF7F2','primaryBorderColor':'#A788F0','lineColor':'#A788F0','textColor':'#7E6BD8','edgeLabelBackground':'#1F1A3E'}}}%%
flowchart LR
  subgraph Gate[Quality gate]
    I[npm ci] --> T[Type check] --> U[Unit tests]
  end
  PR[Pull request] --> Gate
  MAIN[Push to main] --> Gate --> OTA[Over-the-air update<br/>preview channel]
  TAG[Tag v*] --> Gate2[Gate] --> BUILD[Cloud build<br/>iOS + Android] --> SUB[Optional store submit]
  WEB[Tag web-v*] --> Gate3[Gate] --> CHECK[All build-time values set?] --> EXP[Static web export] --> REL[GitHub Release zip]
  REL --> PIN[Website pins the tag<br/>and deploys]
  MAN[Manual run] --> DESK[Desktop installers<br/>mac · win · linux in parallel] --> DRAFT[Draft GitHub Release]
  style OTA fill:#A788F0,color:#0D0921,stroke:#C4B5FD
```

| Workflow | Trigger | What it does |
|---|---|---|
| CI and OTA | Pull request, push to `main` | Type check, tests, then an over-the-air update for JS-only changes |
| Store build | `v*` tag or manual | Cloud build for iOS and Android, optional submission to the stores |
| Web release | `web-v*` tag or manual | Refuses to build unless every build-time value is present, then exports the web app and attaches it to a release |
| Desktop | Manual only | Builds macOS, Windows and Linux installers in parallel and drafts one release |

## Decisions

- **OTA for JS, builds for native.** Most fixes reach installed phones within minutes. Anything that changes native code bumps the runtime version so an old install never receives code it cannot run.
- **The website pins a web release.** The live web app is a specific release tag, not whatever is on `main`. Rolling back is putting the previous tag back.
- **Desktop builds are manual.** macOS runners cost ten times a Linux minute, so they run on purpose, not on every push.
- **Secrets stay in the platform.** Build values live in repository and build-service secrets. No `.env` file is committed and the web workflow fails loudly if one is missing instead of shipping a broken build.

## Environments

| Environment | Mobile | Web | Backend |
|---|---|---|---|
| Preview | Preview channel, internal builds | Local export | Local database for migration tests |
| Production | Store builds + production channel | Pinned release on the CDN | Production project |
