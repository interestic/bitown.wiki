# Sectors

**Language:** English · [[Sectors-ja|日本語]]

Sector unlock, support, and map effects for `pop` / `ind` / `tra` / `sec` / `env` / `com`.

Related: [[Glossary]] · [[Growth-and-Catalog]] · [[Placement]] · [[API-Reference]]

---

## Sector unlock (support gate)

Visitors may `POST …/support` only for sectors unlocked by city **population**.

| sector | Unlock population | Name |
|--------|------------------:|------|
| `pop` | 0 | population (always) |
| `ind` | 50 | industry |
| `tra` | 100 | transport |
| `sec` | 300 | security |
| `env` | 500 | environment |
| `com` | 1000 | commerce |

Code: `citycore/sector.go` (`unlockThresholds` / `IsUnlocked`). Locked support → **403**.

---

## Value rules

| Item | Rule |
|------|------|
| `SectorValue` | ≥ 0 (no hard cap) |
| support | +1 / visitor / city / day (repeat → 409) |
| Create | usually `pop=1`, others 0 |

---

## Map effects by layer

### 1. Arterial / roads

| Input | Effect |
|-------|--------|
| `tra > 0` or population ≥ 80 | arterial on |
| `tra`, `pop` | `roadCoef` → CROSS |

See [[Roads]].

### 2. Zones / placement

| Input | Effect |
|-------|--------|
| `com > 0` | commercial center possible |
| `ind > 0` | industrial rim possible |
| `env` | park count `env/40`, tree scatter |
| `pop` (population) | square density, lots, roadless / arterial |

See [[Placement]].

### 3. Building pool (folder unlock)

Example: landmark needs `min_pop=350` and `min_sec=300`. Mid industrial needs `min_ind=50`.

See [[Growth-and-Catalog]].

### 4. Display metrics

Derived JSON metrics (road capacity %, …) use the same `tra`/`pop` style coefficients as map gates.

---

## Debug overrides

`DEBUG_MODE=true` only:

```text
GET /api/cities/{slug}/map.png?pop=460&ind=130&com=150&env=110&sec=100
```

Temporary sector override; `Cache-Control: no-store`, `X-Bitown-Map-Debug: 1`. Seed = path `{slug}` ([[API-Reference]] / [[Local-Dev]]). Off in production.

---

## Code

| Topic | Path |
|-------|------|
| Unlock thresholds | `citycore/sector.go` |
| SectorValue | `citycore/sector_value.go` |
| support handler | `city/handler.go` |
| metrics | `citycore/metrics.go` |
