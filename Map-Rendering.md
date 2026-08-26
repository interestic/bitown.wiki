# Map Rendering

`GET /api/cities/{slug}/map.png` の描画仕様。実装の正本は `api/internal/render/`。

関連: [[Glossary]] · [[Roads]] · [[Placement]] · [[Growth-and-Catalog]] · [[Sectors]]

---

## 幾何

| 定数 | 値 | 意味 |
|------|---:|------|
| `displaySide` | 6 | PNG に載せるスクエア数（Flash `SIDE=30` の中央 crop） |
| `squareSide` | 10 | 1 スクエアあたりのミニセル（`Cs.SQUARE_SIDE`） |
| `mapCols` / `mapRows` | 60 | `displaySide × squareSide` |
| `isoTileW` / `isoTileH` | 24 / 12 | 2:1 アイソメダイヤモンド |
| `isoPad` | 528 | 高層のはみ出し用パッド |
| `groundBlock` | 10 | 1 plate = 1 square |
| PNG サイズ | 2484 × 1776 | `mapWidth` × `mapHeight` |

Flash 側の仮想格子は `SIDE=30`（300×300 ミニセル）。密度はそこで生成し、中央 6×6 スクエアだけを PNG に載せる。

### 可視スクエア数

| 関数 | 挙動 |
|------|------|
| `flashDisplaySide(pop)` | pop=0 → 4、pop=1 → 6、…（原作 `Std.int` 切捨て） |
| `activeSquareSide(pop)` | `min(flashDisplaySide, displaySide)`（上限 6） |

密度半径: `getRayMax(n) = 1 + n^0.6 * 0.15`

---

## roadless town と arterial town

Terms: [[Glossary]].

| モード | 条件 | 見た目 |
|--------|------|--------|
| **roadless town** | `tra == 0` かつ population &lt; 80 | 道路なし。中央の plate island。家は 4 quadrant + hut foot（最大 4/quadrant、grass top）。farm は空き quadrant。同一フォルダ避け chebyshev≤2。square density の隣接地に farm（カーペットしない） |
| **arterial town** | `tra > 0` **または** population ≥ 80 | 疎な道路格子。フル crop。アスファルト／土 |

| ヘルパ | 挙動 |
|--------|------|
| `peonExtentCells` | `activeSquareSide(pop) × squareSide` → plate island の大きさ |
| `peonIslandOrigin` | `(mapCols - extent) / 2` で中央寄せ |
| population ≥ 1 | flashSide ≥ 6 → **全 crop 60×60** |
| population = 0 | flashSide = 4 → **40×40** 中央島 |
| `peonGrassRimInset` | 2 cell（grass top vs soil rim） |

キャンバス色: roadless town `#BADCEB`、arterial town `#98CF54`

---

## 描画パイプライン

背面 → 手前の順:

1. キャンバス塗り
2. アイソメ芝ダイヤモンド（depth `x+y`）
3. plate（`DefineSprite_707`）
4. farm stamp — population ≥ 3。occupancy の `lotFarm` と一致（デコ入りフレームはプール外）
5. arterial 道路（軸スタンプ → CROSS）— arterial town のみ
6. （任意）地面シェード
7. オブジェクト（建物・木・公園）— **木は farm カバー外の grass top のみ**。roadless town の木も `farmGrassLift` で芝に載せる

オブジェクトのソート: depth=`x+y`、種別順 **road < park < building**、同 depth は高さ昇順。

建物は lot-column で切らない。足元付近の道路はみ出しだけ除去する。farm と木の排他・roadless town の足間隔は [[Placement]] / [[Growth-and-Catalog]] を参照。

---

## lift（grass top への載せ方）

| 定数 | 値 | 意味 |
|------|---:|------|
| `dalleGrassLift` | 20 | plate 土側面の高さ（px） |
| `roadGrassLift` | 8 | `20 − isoTileH`。arterial スタンプを grass top へ |
| `farmGrassLift` | 20 | roadless town の farm **および** 木（farm と平面を揃える） |

arterial 道路の足元はスクエア **SE** cell（plate と同じ）。スタンプは plate のひし形に clip する（expand: 道路 0.22 / CROSS 0.12）。

---

## アセット前提

| パス | 役割 |
|------|------|
| `assets/sprites-v1/atlas/` | 結合 PNG + frames メタ |
| `assets/sprites-v1/buildings.json` | タグ・tier・unlock・依存グラフ |
| `assets/sprites-v1/sprite_tag_overrides.json` | 人手タグ上書き |
| `assets/sprites-v1/swf_character_graph.json` | Needed / Dependent Characters |

本番（`ENV=production` または `BITOWN_ATLAS_REQUIRED=true`）では atlas 必須。無い場合はフォールバック塗りの地図になる。

---

## 参照実装

| 話題 | パス |
|------|------|
| 幾何 / PNG | `api/internal/render/map.go`, `map_ground.go` |
| パイプライン | `api/internal/render/map_pipeline.go`, `draw_order.go` |
| 密度 | `api/internal/render/density.go` |
