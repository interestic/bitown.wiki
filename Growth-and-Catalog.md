# Growth and Catalog

**Language:** English · [[Growth-and-Catalog-ja|日本語]]

Building pool, building band / tier, folder unlock, entity graph.

Related: [[Glossary]] · [[Placement]] · [[Sectors]] · [[Map-Rendering]]

---

## Catalog tags

`buildings.json` + `sprite_tag_overrides.json`

| Tag | Role | Approx count |
|-----|------|-------------:|
| residential | housing | 6 |
| industrial | industry | 1 |
| commercial | commerce | 4 |
| landmark | landmarks | 4 |
| road | road sprites | 5 |
| tree | trees | 2 |
| ground | plate / farm | 18 |
| exclude | banned (UI scraps, …) | 212 |
| park / water | unused in M1 | 0 |

Deny substrings: `mcLoading`, `mcAnti`, `mcDalle`, `mcRoad`, `brushWood`, …

---

## Building band (city-wide)

`maxTierForPop` (`growth_pool.go`):

| Band | population | Max tier |
|------|----------:|---------:|
| hut band | &lt; 40 | 1 |
| house band | 40 … 119 | 2 |
| city band | ≥ 120 | 3 |

Local density → tier hint: `<3`→0 / `<20`→1 / `<200`→2 / else 3; floored up by city population.

| Other | Value |
|-------|------|
| Outer dist² | `outerLotDist2 = (mapCols/2)²/2` = **450** |
| Far rim | `≥ 2×outer` → max tier **1** (except industrial) |
| `sectorMid` | **50** (ind/com tier≥2 gate) |
| landmark mix | population `&lt;120` → 0; else up to **120**/1000 (`sec`/`com` boost) |
| Neighbor avoid | Chebyshev ≤ 1 same folder (roadless mid-rise clones) |

| tier | Meaning |
|-----:|---------|
| 0 | hut / low |
| 1 | normal house / low shop |
| 2 | mid-rise / warehouse |
| 3 | landmark / tall |

---

## House library unlock

| Library | Name | Gate |
|--------:|------|------|
| 411 | mcHouse1 | always |
| 522 | mcHouse2 | `densityMax ≥ 20` or population ≥ 120 |
| 693 | mcHouse3 | `densityMax ≥ 200` or population ≥ 350 |

---

## Folder unlock (map)

`buildings.json` `unlock` (`min_pop` / `min_ind` / …). Zero = free.

| Base | Tag | tier | Condition |
|------|-----|-----:|-----------|
| `307`, `358` | commercial | 0 | `min_com = 1` |
| `269` | residential | 1 | `min_pop = 40` |
| `267` | residential | 2 | `min_pop = 120` |
| `295` | industrial | 2 | `min_pop = 120`, `min_ind = 50` |
| `320` | commercial | 2 | `min_pop = 120`, `min_com = 50` |
| `217`, `299`, `501`, `692` | landmark | 3 | `min_pop = 350`, `min_sec = 300` |
| `493` | commercial | 3 | `min_pop = 350`, `min_com = 50` |
| `361` | tree | — | `min_env = 80` (module) |

Separate from **sector unlock** ([[Sectors]]). Map filters with `FolderUnlock.satisfied(city)`.

---

## Entity graph

| Field | Meaning |
|-------|---------|
| `role` | `spawn_library` / `library_primary` / `building_module` / … |
| `pool_eligible` | **true** only for building pool (15 primaries = mcHouse1/2/3) |
| `library_ref` | `{ library_id, library_name, frame }` |
| `needed_characters` | children (FFDec Needed) |
| `dependent_characters` | parents (Dependent) |
| `placeable_hint` | false for child-only parts |
| `parent_primaries` | which primary owns the part |

```text
library_primary (pool_eligible=true)
  └── needed_characters → building_module / deco
        └── placeable_hint=false often
```

| Base | role / tag | Note |
|------|------------|------|
| `707` mcDalle | ground / spawn | **plate** stamp |
| `702` mcRoad | road | road stamp |
| `401` / `521` | ground | **farm**; out of building pool |

---

## Not in the pool

- `exclude`
- `pool_eligible=false`
- deny substrings
- unmet folder unlock
- filtered by band / zone / house library

---

## Code

| Topic | Path |
|-------|------|
| Growth pool | `growth_pool.go` |
| Unlock filter | `unlock.go` |
| Manifest | `atlas_catalog.go` |
| Data | `buildings.json`, `sprite_tag_overrides.json`, `swf_character_graph.json` |
