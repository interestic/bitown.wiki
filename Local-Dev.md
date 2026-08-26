# Local Dev

**Language:** English · [[Local-Dev-ja|日本語]]

Canonical names: [[Glossary]].

## Requirements

- Docker Desktop
- Go 1.25+ (local builds)
- make

---

## Setup

```bash
git clone https://github.com/interestic/bitown.git
cd bitown
cp .env.example .env
make up
```

First run builds images (a few minutes). Use `make logs` to follow container logs.

---

## Makefile

| Command | What it does |
|---------|--------------|
| `make up` | Start containers (with build) |
| `make down` | Stop and remove containers |
| `make logs` | Follow all logs |
| `make logs-api` | Follow Go API logs |
| `make ps` | Container status |
| `make db` | psql |
| `make redis` | valkey-cli |
| `make migrate` | Run migrations |
| `make build` | Local Go binary (linux/amd64) |
| `make test` | Go tests |
| `make lint` | golangci-lint |
| `make seed` | Create `testcity1`…`testcity10` for layout compares |
| `make health` | Health check |
| `make city-create` | Create a test city |
| `make city-get` | Get default slug (`TEST_SLUG=testcity1`) |
| `make city-support` | Send support to `pop` |
| `make badge` | Fetch SVG badge |

`make seed` creates cities so you can compare maps with the same growth params but different `slug` seeds. Layout RNG comes from the path `{slug}`; query `?slug=` is ignored.

```bash
# Same pop/ind/…, different slug (DEBUG_MODE=true)
open "http://localhost:8080/api/cities/testcity1/map.png?pop=40&ind=130&com=150&env=110&sec=100"
open "http://localhost:8080/api/cities/testcity2/map.png?pop=40&ind=130&com=150&env=110&sec=100"
```

---

## Next.js frontend

Prefer running Next.js outside Docker (faster HMR):

```bash
make frontend-dev
# → http://localhost:3000
# → http://localhost:3000/cities/testcity1
```

---

## Database

```bash
make db

\dt
SELECT slug, name, pop FROM cities ORDER BY pop DESC;
SELECT * FROM visites_log ORDER BY created_at DESC LIMIT 20;
```

---

## Troubleshooting

**API will not start**

```bash
make logs-api
```

**DB not initialized**

```bash
make down
docker volume rm bitown_pg_data
make up
```

**Port conflict:** 5432 PostgreSQL, 6379 Valkey, 8080 Go API — free the port, then `make up`.
