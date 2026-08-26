# Placement

**Language:** English · [[Placement-ja|日本語]]

Buildings, trees, parks: square density → lots → zones → pick.

Related: [[Glossary]] · [[Map-Rendering]] · [[Growth-and-Catalog]] · [[Sectors]]

---

## Square density

`genMapPop` (`density.go`):

1. Scatter on Flash-sized 30×30
2. 3-tap blur
3. Crop center `displaySide×displaySide` (6×6)

When population > 50, inc=5. `densityMax` also gates house libraries.

**Density thresholds** (not population):

| Constant | Value | Meaning |
|----------|------:|---------|
| `csPopPeon` | 3 | hut-level density |
| `csPopNormal` | 2 | `rep > 2` → `getBatType` |
| `csPopBig` | 20 | one lot / house2-ish |
| `csPopHuge` | 200 | whole-square lot / house3-ish |

---

## Lot fill

`lotOccupancyWithDensity` → `fillLotsFromDensity`

| Step | Rule |
|------|------|
| Candidates | `cellLot` only; sort by dist² + jitter |
| curb | 8-neighborhood of road → no buildings (trees OK off farm) |
| square | `sqPop ≤ 0` skip / `≥ 200` one lot / else 4 quadrants |
| quadrant | `≥ 20` → 1 lot / else hut foot 2×2 / `< 3` → hut residential |
| roadless clip | inside plate island + grass top; feet = quadrant + hut foot (max 4); no center snap; same-folder Chebyshev ≤ 2 |
| farm cover | after buildings: `markFarmLots` → `expandFarmMargins` → `lotFarm` |
| parks | `parkN = env/40` (cap `len/3`) on grass top off farm → `TagTree` |
| tree scatter | empty + grass top; `env/2` (curb `env*3/2`), cap 750/1000; no farm cells |
| cleanup | `clearParksOffGrass` → `clearParksNearFarms` (Chebyshev ≤ 1) |

---

## Zones

On 60×60:

| Zone | Condition |
|------|-----------|
| commercial | `dist² ≤ mapCols²/33` (= **109**) and `com > 0` |
| industrial | rim width `max(mapCols/10, 2)` (= **6**) and `ind > 0` |
| residential | otherwise |

`getBatType` weights inside a zone: pop / ind×coef / env / sec / com.

`coef = dist / (getRayMax(pop) * squareSide)`

---

## Farm

| Item | Rule |
|------|------|
| Gate | population ≥ 3 |
| Timing | after plate, before roads/buildings |
| arterial / roadless | density + empty quadrant → `521` 1–4 + `503/1` (exclude **521/5**); density 0 fringe → `401` 2–6 (exclude **401/1**) |
| Catalog tag | `ground` (out of building pool) |
| lift | roadless farm/trees: `farmGrassLift = 20` |
| Trees | farm XOR trees; no parks/scatter on `lotFarm` |

---

## Constraints

| Constraint | Detail |
|------------|--------|
| No buildings on roads | `cellRoad` out of lot candidates |
| roadless town | 4 quadrants; empty → farm; density → hut feet 1–4; CROSS when arterial and `scoreRoad>6` ([[Roads]]) |
| Parks reduce buildings | higher `env` can lower building count at same population |
| Trees not in building pool | `TagTree` path only |
| No trees on farm | `lotFarm` XOR `lotPark` |

---

## Code

| Topic | Path |
|-------|------|
| square density | `density.go` |
| zone / lots | `zone.go`, `zone_density.go` |
| farm | `map_farm.go` |
| plate island / grass top | `map_ground.go` |
