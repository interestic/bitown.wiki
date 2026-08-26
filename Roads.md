# Roads

**Language:** English · [[Roads-ja|日本語]]

Arterial road planning and stamps (Game.hx BIG ROADS / CROSS).

Gate: [[Map-Rendering]] — `tra > 0` or population ≥ 80. No roads in a **roadless town**. Terms: [[Glossary]].

---

## Axes and styles

Per live square, at most one stamp per direction `dir ∈ {0,1}`.

| Item | Rule |
|------|------|
| Presence | local score `c ≥ 1` |
| Style | `c ≥ 1` thin dark (0) / `≥ 1.5` dirt (1) / `≥ 5` asphalt (2) |
| Grid mark | dir0: north edge row / dir1: west edge column |
| Live range | centered from `activeSquareSide(pop)` |

Style uses local `c` (not `c * roadCoef`). PNG is a center crop of SIDE=30; city-wide `roadCoef` would leave dirt too far into the center.

| Constant | Value | Meaning |
|----------|------:|---------|
| `roadStyleThin` | 0 | thin dark |
| `roadStyleDirt` | 1 | dirt |
| `roadStylePave` | 2 | asphalt |
| `roadDir0` | bit0 | mcRoad frames 1–3 |
| `roadDir1` | bit1 | mcRoad frames 4–6 |

`cityRoadCoef = min((tra*5+100)/pop, 1)` is for **CROSS score** only (not pavement style).

---

## CROSS

When square density `0 < pop < 200` (`csPopHuge`) and

```text
score = pop * (0.1 + roadCoef * 0.9)
```

| score | Result |
|------:|--------|
| > 6 | CROSS (dirt frame) |
| > 9 | CROSS (asphalt frame) |

---

## Sprites

| Asset | Frames |
|-------|--------|
| `DefineSprite_702_mcRoad` | `frame = dir*3 + style + 1` (1–6) |
| `DefineSprite_705` | CROSS dirt=`1_v00` / pave=`2_v00` |

Draw:

- One stamp per square edge (not per-cell autotile)
- Foot: square SE + `roadGrassLift` (8px)
- `axisOverlapNudge` toward neighbor same-axis (pull=0.1)
- Clip to plate diamond (expand 0.22 / CROSS 0.12)

Storybook: `web/src/catalog/roadDiamondLayouts.ts`

---

## Constraints

| Constraint | Detail |
|------------|--------|
| roadless town | no roads |
| Axis asymmetry | north/west marks → south/east rim often lacks logical road cells (same as original) |
| North overhang | unclipped 702 can spill into sky → plate clip required |
| Facade | roads on floor pass (before buildings); do not cross mid-body |

---

## Code

| Topic | Path |
|-------|------|
| Plan | `layout.go` |
| Draw | `map_pipeline.go` |
| Pick | `atlas.go` (`PickRoadKey` / `PickRoadCrossKey`) |
