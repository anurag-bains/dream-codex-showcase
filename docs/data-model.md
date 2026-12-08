# Data model

A simplified public version of the schema. Names are generalised and internal columns are left out; the shape and the rules are real.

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

  DREAM {
    uuid id PK
    uuid owner FK
    jsonb data "title, text, mood, rating, tags, reading, art"
    timestamptz updated_at "client-authored, newest wins"
  }
  PROFILE {
    uuid owner PK
    jsonb data "display name, birth date, sign"
    timestamptz updated_at
  }
  PREFERENCES {
    uuid owner PK
    jsonb data "theme, reminders, vault, entitlement"
    timestamptz updated_at
  }
  PUBLIC_PROFILE {
    uuid owner PK
    text username UK
    text bio
    text avatar_path
  }
  FRIENDSHIP {
    uuid requester FK
    uuid addressee FK
    text status "pending, accepted, blocked"
  }
  SHARED_DREAM {
    uuid id PK
    uuid owner FK
    text caption
    timestamptz shared_at
  }
  COMMENT {
    uuid id PK
    uuid post FK
    uuid parent FK
    text body
  }
  REPORT {
    uuid id PK
    text target_type
    uuid target_id
    text reason
  }
```

## Table dictionary

| Entity | Purpose | Access rule |
|---|---|---|
| DREAM | One document per dream. The body is JSON so the client can add fields without a migration. | Owner only |
| PROFILE | Private profile details used for the daily reading. | Owner only |
| PREFERENCES | Theme, reminders, vault settings and the subscription entitlement. | Owner may write everything except the entitlement, which a trigger pins to the server's value |
| PUBLIC_PROFILE | Username, bio and pictures visible to friends. | Readable by signed-in users, writable by owner; text passes a word filter |
| FRIENDSHIP | Requests, accepted friends and blocks. | Either side can read; only the right side can accept |
| SHARED_DREAM | A dream a user chose to show on the friends wall. | Friends can read, owner can delete |
| COMMENT / LIKE | Reactions on a shared dream; comments thread one level. | Friends can write; filter and report apply |
| REPORT | User reports on posts, comments and profiles. | Write-only for users; the team is emailed |
| TRIAL | When the free trial began, anchored on the server. | Server-set |

## Rules enforced in the database

- Row level security on every table; no table is readable without a session.
- A daily dream limit that depends on the user's plan, counted in Postgres so a modified client cannot skip it. Edits do not count against it.
- A word filter that refuses objectionable comments, captions and profile text.
- Lifecycle email is queued by triggers, with a log that stops a message going out twice.

Twenty versioned migrations build this schema from empty. Sample rows that match it are in [`demo-data/`](../demo-data/).
