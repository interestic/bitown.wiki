# Glossary

**Language:** English · [[Glossary-ja|日本語]]

Canonical names for bitown. Use these words in docs, issues, and discussion. One meaning, one word.

Detail specs: [[Map-Rendering]] · [[Placement]] · [[Roads]] · [[Growth-and-Catalog]] · [[Sectors]]

---

## City and sectors

| Term | Meaning |
|------|---------|
| **city** | One town, identified by `slug` |
| **slug** | Short id (`tokyo`). Lowercase letters, digits, hyphens; 2–40 chars |
| **sector** | One of six growth axes: `pop`, `ind`, `tra`, `sec`, `env`, `com` |
| **population** | The `pop` sector. +1 on support. New cities usually start at 1 |
| **support** | One +1 to a sector per visitor per city per day |
| **sector unlock** | Visitor may support a sector only after population reaches its threshold |
| **folder unlock** | A catalog folder may appear on the map only after min population / industry / … gates. Not the same as sector unlock |
| **metrics** | Display-only scores (income, unemployment, road capacity, …) |

| Sector key | Name | Main map effect |
|------------|------|-----------------|
| `pop` | population | density, roadless vs arterial, building band, farms |
| `ind` | industry | industrial zone on the rim |
| `tra` | transport | arterial roads |
| `sec` | security | slight landmark boost |
| `env` | environment | parks and trees (not in the building pool) |
| `com` | commerce | commercial zone near center |

---

## Map grid

The PNG is a center crop of a larger virtual grid. Density is computed on 30×30 squares; the image shows 6×6 squares (60×60 cells).

| Term | Meaning |
|------|---------|
| **cell** | Smallest logical grid unit `(x, y)`. Drawn as one **iso tile** (24×12 px) |
| **square** | 10×10 cells. One **plate** stamp per square |
| **quadrant** | One 5×5 quarter of a square (NW / NE / SW / SE). Placement unit for houses and small farms |
| **hut foot** | 2×2 cells inside a quadrant. Footprint for houses in a roadless town (not snapped to plate center) |
| **display side** | Number of squares on the PNG edge (currently 6) |
| **crop** | Center window cut from the virtual density grid for the PNG |
| **SE foot** | Southeast cell of a square; anchor for plate and arterial stamps |

```text
plate / square (10×10 cells)
├── quadrant ×4 …… 5×5 each
│     └── hut foot (2×2) × up to 4 …… house feet
└── cell ×100
```

---

## Roadless town and arterial town

| Term | When | Look |
|------|------|------|
| **roadless town** | `tra == 0` and population &lt; 80 | No roads. Centered plate island. Bluish sky |
| **arterial town** | `tra > 0` or population ≥ 80 | Sparse road grid. Yellow-green sky |
| **plate island** | Extent of plates in a roadless town | Fills the PNG crop when population ≥ 1 |
| **grass top** | Green top face of a plate | Where house, tree, and farm feet sit |
| **soil rim** | Brown sides of a plate | No building feet |
| **lift** | Vertical pixel offset onto the grass top | Keeps sprites off the soil rim |

---

## Ground and sprites

| Term | Meaning |
|------|---------|
| **plate** | Raised grass + soil for one square (`DefineSprite_707_mcDalle` in assets) |
| **farm** | Field stamp: full-square or quadrant-sized |
| **stamp** | One sprite drawn at a foot (not cell autotile) |
| **atlas** | Packed sprite sheet + frame metadata |
| **clip** | One extracted sprite part (DefineSprite id in filenames) |
| **foot** | Ground contact point (anchor) |
| **grass lift** | Lift amount onto the grass top |

Farms and trees are exclusive: no parks or scatter trees on farm cover.

---

## Placement

| Term | Meaning |
|------|---------|
| **lot** | One placement decision for a cell |
| **occupancy** | Lot use: empty, farm, park, or building |
| **road cell / lot cell** | Grid kind for road planning. No buildings on road cells |
| **curb** | Cell next to a road. No buildings; trees allowed off farm cover |
| **zone** | residential / industrial / commercial belt on the map |
| **tag** | Catalog class (`residential`, `tree`, `ground`, …) |
| **square density** | Softened “how crowded is this square/quadrant” field used for placement. Not population |
| **density threshold** | Cutoffs on square density (hut / normal / mid / huge). Not population |
| **Chebyshev distance** | Diagonal neighbors count as distance 1 (same-folder spacing) |

Zones: center + commerce → commercial; rim + industry → industrial; else residential; park lots → tree (not buildings).

---

## Building band and catalog

**Building band** is the city-wide ceiling on building size from population (not square density).

| Term | Population | Max tier |
|------|----------:|---------:|
| **hut band** | &lt; 40 | 1 |
| **house band** | 40–119 | 2 |
| **city band** | ≥ 120 | 3 |

| Term | Meaning |
|------|---------|
| **tier** | Building size step (0 hut … 3 landmark-scale) |
| **folder** | Catalog group for one building look |
| **pool** | Frames eligible for random pick (primaries only) |
| **house library** | Size libraries mcHouse1–3 unlocked as the city grows |
| **landmark** | Rare standout building; none in hut band |
| **exclude** | UI scraps; not used as city buildings |
| **module** | Part of a primary; usually not placed alone |

---

## Index

| Term | Section |
|------|---------|
| arterial town | Roadless town and arterial town |
| atlas / stamp / clip | Ground and sprites |
| building band / hut band / house band / city band | Building band and catalog |
| cell / square / quadrant / hut foot | Map grid |
| city / slug / sector / population / support | City and sectors |
| farm / plate / grass top / soil rim / lift | Ground and sprites; roadless |
| folder unlock / sector unlock | City and sectors |
| lot / occupancy / zone / tag / square density | Placement |
| roadless town / plate island | Roadless town and arterial town |
| tier / landmark / pool | Building band and catalog |
