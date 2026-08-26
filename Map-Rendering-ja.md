# 地図描画（Map Rendering）

**言語:** [[Map-Rendering|English]] · 日本語

`GET /api/cities/{slug}/map.png`。実装の正本は `api/internal/render/`。

関連: [[Glossary-ja]] · [[Roads-ja]] · [[Placement-ja]] · [[Growth-and-Catalog-ja]] · [[Sectors-ja]]

---

## 幾何

| 定数 | 値 | 意味 |
|------|---:|------|
| `displaySide` | 6 | PNG の square 数（Flash `SIDE=30` の中央 crop） |
| `squareSide` | 10 | square あたりの cell |
| `mapCols` / `mapRows` | 60 | `displaySide × squareSide` |
| `isoTileW` / `isoTileH` | 24 / 12 | 2:1 iso tile |
| `isoPad` | 528 | 高層パッド |
| `groundBlock` | 10 | plate 1 枚 = square 1 |
| PNG | 2484 × 1776 | |

仮想格子 `SIDE=30`。密度はそこで作り、中央 6×6 だけ描画。

| 関数 | 挙動 |
|------|------|
| `flashDisplaySide(pop)` | 0→4、1→6、… |
| `activeSquareSide(pop)` | `min(..., displaySide)` 上限 6 |

`getRayMax(n) = 1 + n^0.6 * 0.15`

---

## roadless town と arterial town

用語: [[Glossary-ja]]

| モード | 条件 | 見た目 |
|--------|------|--------|
| **roadless town** | `tra == 0` かつ population &lt; 80 | 道路なし。中央 **plate island**。家は 4 **quadrant** + **hut foot**（最大 4/quadrant、**grass top**）。空き quadrant に **farm**。同一 folder 避け Chebyshev ≤ 2 |
| **arterial town** | `tra > 0` または population ≥ 80 | 疎な道路。フル crop |

| ヘルパ | 挙動 |
|--------|------|
| `peonExtentCells` | plate island の大きさ |
| `peonIslandOrigin` | 中央寄せ |
| population ≥ 1 | 60×60 |
| population = 0 | 40×40 |
| `peonGrassRimInset` | 2 cell（grass top / soil rim） |

キャンバス: roadless `#BADCEB`、arterial `#98CF54`

---

## 描画パイプライン

1. キャンバス
2. 芝のひし形（`depth=x+y`）
3. **plate**
4. **farm**（population ≥ 3、`lotFarm`）
5. arterial（軸 → CROSS）— arterial town のみ
6. （任意）シェード
7. オブジェクト — 木は farm 外の grass top のみ

ソート: depth、種別 road &lt; park &lt; building、高さ昇順。

詳細: [[Placement-ja]] / [[Growth-and-Catalog-ja]]

---

## lift

| 定数 | 値 | 意味 |
|------|---:|------|
| `dalleGrassLift` | 20 | plate 土側面 |
| `roadGrassLift` | 8 | arterial → grass top |
| `farmGrassLift` | 20 | roadless の farm と木 |

足元は square **SE** cell。plate ひし形へ clip。

---

## アセット

| パス | 役割 |
|------|------|
| `assets/sprites-v1/atlas/` | 結合 PNG |
| `buildings.json` | tag / tier / unlock |
| `sprite_tag_overrides.json` | 人手上書き |
| `swf_character_graph.json` | 依存グラフ |

本番は atlas 必須。

---

## 参照実装

`map.go` · `map_ground.go` · `map_pipeline.go` · `draw_order.go` · `density.go`
