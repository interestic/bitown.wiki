# Architecture

**Language:** English · [[Architecture-ja|日本語]]

Related: [[Home]] · [[Sectors]] · [[API-Reference]]

---

## Overview

```mermaid
flowchart TD
    subgraph Visitors["Visitors"]
        Blog["Blog / personal site\n(iframe embed)"]
        README["GitHub README\n(&lt;img&gt; badge)"]
        CityPage["City page"]
    end

    subgraph CDN["CloudFront (CDN)"]
        CF["Badge SVG / OG: TTL 2h\nStatic assets: long\nNext.js static ← S3"]
    end

    subgraph Lightsail["Lightsail $5/mo (Ubuntu 24.04)"]
        Caddy["Caddy\nreverse proxy + TLS"]
        GoAPI["Go API :8080\n(systemd)"]
        PG["PostgreSQL 16\n(apt)"]
        Valkey["Valkey 8\n(apt, Redis-compatible)"]
    end

    Auth["Supabase Auth (Free)\nJWT verify only"]

    Blog -->|"iframe"| CF
    README -->|"&lt;img&gt;"| CF
    CityPage --> CF
    CF -->|"API miss"| Caddy
    Caddy --> GoAPI
    GoAPI --> PG
    GoAPI --> Valkey
    GoAPI -.->|"JWT verify"| Auth
```

---

## Stack choices

| Choice | Why |
|--------|-----|
| **One Lightsail box** | $5/mo. Go + PG + Redis fit in 1 GB. Few writes per city per day |
| **Go** | Single binary `scp` deploy; small footprint; rich stdlib |
| **PostgreSQL on Lightsail** | Aurora Serverless exceeds budget; apt install is $0 extra |
| **Valkey (Redis-compatible)** | Daily visit hash KV + ranking cache only |
| **Supabase Free** | OAuth + JWT only; Postgres stays on Lightsail |
| **CloudFront** | Cache badges/OG within Lightsail transfer limits |

---

## Cost (approx.)

| Item | / month |
|------|--------:|
| Lightsail $5 | $5 |
| CloudFront | $0 (free tier) |
| S3 | $0 |
| Supabase Auth | $0 |
| Route 53 | $0.50 |
| Domain | ~$1 |
| **Total** | **≈ $7** |

---

## Repository layout

```
bitown/
├── api/                     # Go backend
│   ├── cmd/bitown/main.go
│   ├── internal/
│   │   ├── city/            # city CRUD, support, badge
│   │   ├── store/           # PostgreSQL + Valkey
│   │   └── middleware/      # CORS
│   ├── migrations/
│   └── …
├── frontend/                # Next.js city page
├── embed/                   # blog widget
├── web/                     # Storybook catalog
├── assets/sprites-v1/
├── docker-compose.yml
├── Makefile
└── …
```

---

## Support flow

```mermaid
sequenceDiagram
    actor V as Visitor
    participant W as Widget
    participant API as Go API
    participant Redis as Valkey
    participant DB as PostgreSQL

    V->>W: click city
    W->>API: POST /api/cities/{slug}/support<br/>{"sector": "pop"}
    API->>Redis: SETNX visit:{date}:{city}:{hash}<br/>TTL until next UTC midnight
    alt already set today
        Redis-->>API: 0
        API-->>W: 409 already supported today
    else new
        Redis-->>API: 1
        API->>DB: UPDATE cities SET pop = pop + 1
        API->>DB: INSERT INTO visites_log
        DB-->>API: ok
        API-->>W: 200 + city state
        W-->>V: animation + population update
    end
```

Stored key is only `SHA-256(IP + UA + date + server secret)`. Raw IP is not stored.

---

## Sector unlock (by population)

| Sector | Unlock at population | Name |
|--------|---------------------:|------|
| `pop` | 0 | population (always) |
| `ind` | 50 | industry |
| `tra` | 100 | transport |
| `sec` | 300 | security |
| `env` | 500 | environment |
| `com` | 1000 | commerce |

See [[Sectors]].

---

## Phases

| Phase | Assets | License | Repo |
|-------|--------|---------|------|
| Phase 1 (now) | Extracted PNGs + recolor | Code MIT / assets CC BY-NC-SA | public |
| Phase 3 (commercial) | Original MagicaVoxel | All owned | private |
