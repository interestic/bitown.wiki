# Map Rendering

**Language:** English · [[Map-Rendering-ja|日本語]]

`GET /api/cities/{slug}/map.png`. Source of truth: `api/internal/render/`.

Related: [[Glossary]] · [[Roads]] · [[Placement]] · [[Growth-and-Catalog]] · [[Sectors]]

---

## Geometry

| Constant | Value | Meaning |
|----------|------:|---------|
| `displaySide` | 6 | Squares on the PNG (center crop of Flash `SIDE=30`) |
| `squareSide` | 10 | Cells per square (`Cs.SQUARE_SIDE`) |
| `mapCols` / `mapRows` | 60 | `displaySide × squareSide` |
| `isoTileW` / `isoTileH` | 24 / 12 | 2:1 iso tile |
| `isoPad` | 528 | Pad for tall towers |
| `groundBlock` | 10 | One **plate** = one square |
| PNG size | 2484 × 1776 | `mapWidth` × `mapHeight` |

Virtual grid is `SIDE=30` (300×300 cells). Density is built there; only the center 6×6 squares are drawn.

| Function | Behavior |
|----------|----------|
| `flashDisplaySide(pop)` | pop=0 → 4, pop=1 → 6, … (`Std.int`) |
| `activeSquareSide(pop)` | `min(flashDisplaySide, displaySide)` (cap 6) |

Density radius: `getRayMax(n) = 1 + n^0.6 * 0.15`

---

## roadless town and arterial town

Terms: [[Glossary]].

| Mode | When | Look |
|------|------|------|
| **roadless town** | `tra == 0` and population &lt; 80 | No roads. Center **plate island**. Houses: 4 **quadrant** + **hut foot** (max 4/quadrant, **grass top**). **farm** on empty quadrants. Same-folder avoid Chebyshev ≤ 2. Neighbor farms from **square density** (no carpet) |
| **arterial town** | `tra > 0` or population ≥ 80 | Sparse roads. Full crop. Dirt / asphalt |

| Helper | Behavior |
|--------|----------|
| `peonExtentCells` | `activeSquareSide(pop) × squareSide` → plate island size |
| `peonIslandOrigin` | `(mapCols - extent) / 2` |
| population ≥ 1 | full crop 60×60 |
| population = 0 | 40×40 center island |
| `peonGrassRimInset` | 2 cells (grass top vs soil rim) |

Canvas: roadless `#BADCEB`, arterial `#98CF54`

---

## Draw pipeline

Back to front:

1. Canvas fill
2. Iso grass diamonds (`depth = x+y`)
3. **plate** (`DefineSprite_707`)
4. **farm** stamps — population ≥ 3; matches `lotFarm` (decorated frames out of pool)
5. Arterial roads (axis → CROSS) — arterial town only
6. Optional ground shade
7. Objects (buildings, trees, parks) — trees only on grass top off farm cover; roadless trees use `farmGrassLift`

Object sort: `depth=x+y`, kind **road &lt; park &lt; building**, then height ascending.

No lot-column cut of buildings; only ground-band road spill is removed. Farm XOR trees and roadless foot spacing: [[Placement]] / [[Growth-and-Catalog]].

---

## Lift (onto grass top)

| Constant | Value | Meaning |
|----------|------:|---------|
| `dalleGrassLift` | 20 | Plate soil-side height (px) |
| `roadGrassLift` | 8 | `20 − isoTileH`; arterial onto grass top |
| `farmGrassLift` | 20 | Roadless farm **and** trees |

Arterial foot = square **SE** cell (same as plate). Stamps clip to the plate diamond (expand 0.22 / CROSS 0.12).

---

## Assets

| Path | Role |
|------|------|
| `assets/sprites-v1/atlas/` | Packed PNG + frames |
| `assets/sprites-v1/buildings.json` | tags, tier, unlock, graph |
| `assets/sprites-v1/sprite_tag_overrides.json` | Manual overrides |
| `assets/sprites-v1/swf_character_graph.json` | Needed / Dependent |

Production (`ENV=production` or `BITOWN_ATLAS_REQUIRED=true`) requires atlas; otherwise fallback fills.

---

## Code

| Topic | Path |
|-------|------|
| Geometry / PNG | `map.go`, `map_ground.go` |
| Pipeline | `map_pipeline.go`, `draw_order.go` |
| Density | `density.go` |
