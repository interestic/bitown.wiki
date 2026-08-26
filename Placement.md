# Placement

建物・木・公園の配置。密度場 → ロット → ゾーン → 抽選。

関連: [[Glossary]] · [[Map-Rendering]] · [[Growth-and-Catalog]] · [[Sectors]]

---

## 密度場

`genMapPop`（`api/internal/render/density.go`）:

1. Flash 相当の 30×30 に点を撒く
2. 3-tap Blur
3. 中央 `displaySide×displaySide`（6×6）を crop

`pop > 50` のとき inc=5。`densityMax` は後段の house ライブラリ解禁にも使う。

原作ミニセル定数（**density threshold**。population ではない）:

| 定数 | 値 | 意味 |
|------|---:|------|
| `csPopPeon` | 3 | 極低密度 hut |
| `csPopNormal` | 2 | `rep > 2` で `getBatType` |
| `csPopBig` | 20 | quadrant 1 lot / house2 寄り |
| `csPopHuge` | 200 | square 全体 1 lot / house3 寄り |

---

## ロット充填

`lotOccupancyWithDensity` → `fillLotsFromDensity`

| ステップ | 規則 |
|----------|------|
| 候補 | `cellLot` のみ。中心からの距離² 昇順 + jitter |
| curb | 道路 8 近傍 → 建物なし（木のみ可。farm カバー上は不可） |
| square | `sqPop ≤ 0` skip / `≥ 200` で square 1 lot / それ以外は 4 quadrant 分割 |
| quadrant | `≥ 20` → 1 lot / else hut foot 2×2 / `< 3` → hut residential |
| roadless clip | plate island 外は不可＋grass top のみ。家の足は **Game.hx `genMiniSquare` の quadrant + hut foot（2×2）**（最大 4/quadrant）。中央スナップなし。同一フォルダ避けは roadless town で chebyshev≤2 |
| farm カバー | 建物のあと `markFarmLots` → `expandFarmMargins` → `lotFarm`（全面 farm square／小 farm がある square の空き＋縁） |
| 公園 | `parkN = env/40`（上限 `len(inner)/3`）。**grass top** へ `TagTree`（farm カバー外） |
| 木散布 | 空き + grass top。確率 `env/2`（curb は `env*3/2`）、cap **750**/1000。farm セルは対象外 |
| 後処理 | `clearParksOffGrass` → `clearParksNearFarms`（farm chebyshev≤1 の公園を落とし、樹冠のはみ出しを抑える） |

---

## ゾーン契約

60×60 グリッド上:

| ゾーン | 条件 |
|--------|------|
| commercial | `dist² ≤ mapCols²/33`（= **109**）かつ `com > 0` |
| industrial | 外周幅 `rim = max(mapCols/10, 2)`（= **6**）かつ `ind > 0` |
| residential | それ以外 |

同一ゾーン内の建物タイプ絞り（`getBatType` 重み）:

| index | 重み | 意味 |
|------:|------|------|
| 0 | `pop` | 住宅寄り |
| 1 | `ind * (coef * 5)` | 産業（外周ほど強い） |
| 2 | `env * 2` | 環境 |
| 3 | `sec * 0.2` | 治安 |
| 4 | `com * 0.75` | 商業 |

`coef = dist / (getRayMax(pop) * squareSide)`（セル中心からの正規化距離）。

---

## Farm

| 項目 | 規則 |
|------|------|
| ゲート | population ≥ 3 |
| タイミング | plate のあと、道路・建物の前 |
| arterial / roadless | square density あり空き quadrant → `DefineSprite_521` 1–4 + `503/1`（**521/5 は除外**: 小屋・木が絵に焼き付いている）。密度 0 フリンジ → `DefineSprite_401` 2–6（**401/1 除外**: 同様） |
| カタログタグ | どちらも **`ground`**（建物プール外） |
| lift | roadless town の farm・木は `farmGrassLift = 20`（grass top に揃える） |
| **木との排他** | farm XOR 木。`lotFarm` 上に公園・散布木を置かない。配置後も farm 近傍の公園を落とす |

---

## 制約まとめ

| 制約 | 内容 |
|------|------|
| 道路セルに建物なし | `cellRoad` は lot 候補外 |
| roadless town | plate を 4 quadrant に分割。空き quadrant→farm、密度あり quadrant→hut foot で 1〜4 軒。十字道は arterial town 時 `scoreRoad>6`（[[Roads]]） |
| 公園は建物を減らす | `env` で公園枠が増えると同 population の建物枠が減りうる |
| 木は建物プールに混ぜない | `TagTree` 専用経路 |
| 木は farm の上に乗せない | `lotFarm` と `lotPark` は排他。近傍クリア＋デコ無し farm フレーム |

---

## 参照実装

| 話題 | パス |
|------|------|
| square density | `api/internal/render/density.go` |
| ゾーン / ロット | `api/internal/render/zone.go`, `zone_density.go` |
| farm | `api/internal/render/map_farm.go` |
| plate island / grass top | `api/internal/render/map_ground.go` |
