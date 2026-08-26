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
| `groundBlock` | 10 | 1 枚の `mcDalle` = 1 スクエア |
| PNG サイズ | 2484 × 1776 | `mapWidth` × `mapHeight` |

Flash 側の仮想格子は `SIDE=30`（300×300 ミニセル）。密度はそこで生成し、中央 6×6 スクエアだけを PNG に載せる。

### 可視スクエア数

| 関数 | 挙動 |
|------|------|
| `flashDisplaySide(pop)` | pop=0 → 4、pop=1 → 6、…（原作 `Std.int` 切捨て） |
| `activeSquareSide(pop)` | `min(flashDisplaySide, displaySide)`（上限 6） |

密度半径: `getRayMax(n) = 1 + n^0.6 * 0.15`

---

## Peon（非幹線）と幹線

| モード | 条件 | 見た目 |
|--------|------|--------|
| **Peon** | `tra == 0` かつ `pop < 80` | 道路なし。中央 dalle 島。家は 4 象限＋2×2（最大 4/ミニ、芝上面）。畑は空き象限。同一フォルダ避け chebyshev≤2。密度隣接地 champs（カーペットしない） |
| **幹線** | `tra > 0` **または** `pop ≥ 80` | 疎な道路格子。フル crop。アスファルト／土 |

| Peon ヘルパ | 挙動 |
|-------------|------|
| `peonExtentCells` | `activeSquareSide(pop) × squareSide` |
| `peonIslandOrigin` | `(mapCols - extent) / 2` で中央寄せ |
| pop ≥ 1 | flashSide ≥ 6 → **全 crop 60×60** |
| pop = 0 | flashSide = 4 → **40×40** 中央島 |
| `peonGrassRimInset` | 2 ミニセル（芝上面 vs 土縁） |

キャンバス色: peon `#BADCEB`、幹線都市 `#98CF54`

---

## 描画パイプライン

背面 → 手前の順:

1. キャンバス塗り
2. アイソメ芝ダイヤモンド（depth `x+y`）
3. `mcDalle`（`DefineSprite_707`）
4. champs（畑スタンプ）— `pop ≥ 3`。occupancy の `lotFarm` と一致（デコ入りフレームはプール外）
5. 幹線道路（軸スタンプ → CROSS）— arterial のみ
6. （任意）地面シェード
7. オブジェクト（建物・木・公園）— **木は畑カバー外の空き芝のみ**。peon の木も `farmGrassLift` で芝に載せる

オブジェクトのソート: depth=`x+y`、種別順 **road < park < building**、同 depth は高さ昇順。

建物は lot-column で切らない。足元付近の道路はみ出しだけ除去する。畑と木の排他・peon の足間隔は [[Placement]] / [[Growth-and-Catalog]] を参照。

---

## リフト定数（芝上面への載せ方）

| 定数 | 値 | 意味 |
|------|---:|------|
| `dalleGrassLift` | 20 | `mcDalle` 土側面の高さ（px） |
| `roadGrassLift` | 8 | `20 − isoTileH`。幹線スタンプを芝上面へ |
| `farmGrassLift` | 20 | peon の champs **および** 木（畑と平面を揃える） |

幹線道路の足元はスクエア **SE** ミニセル（dalle と同じ）。スタンプは台地ダイヤモンドに clip する（expand: 道路 0.22 / CROSS 0.12）。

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
