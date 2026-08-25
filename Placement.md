# Placement

建物・木・公園の配置。密度場 → ロット → ゾーン → 抽選。

関連: [[Map-Rendering]] · [[Growth-and-Catalog]] · [[Sectors]]

---

## 密度場

`genMapPop`（`api/internal/render/density.go`）:

1. Flash 相当の 30×30 に点を撒く
2. 3-tap Blur
3. 中央 `displaySide×displaySide`（6×6）を crop

`pop > 50` のとき inc=5。`densityMax` は後段の house ライブラリ解禁にも使う。

原作ミニセル定数（配置分岐）:

| 定数 | 値 | 意味 |
|------|---:|------|
| `csPopPeon` | 3 | 極低密度 hut |
| `csPopNormal` | 2 | `rep > 2` で `getBatType` |
| `csPopBig` | 20 | ミニセル 1 lot / house2 寄り |
| `csPopHuge` | 200 | スクエア全体 1 lot / house3 寄り |

---

## ロット充填

`lotOccupancyWithDensity` → `fillLotsFromDensity`

| ステップ | 規則 |
|----------|------|
| 候補 | `cellLot` のみ。中心からの距離² 昇順 + jitter |
| curb | 道路 8 近傍 → 建物なし（木のみ可。畑カバー上は不可） |
| スクエア | `sqPop ≤ 0` skip / `≥ 200` でスクエア 1 lot / それ以外は 4 ミニ分割 |
| ミニ | `≥ 20` → 1 lot / else 2×2 / `< 3` → hut residential |
| Peon clip | 島外不可。`snapPeonOnePerPlate`（plate 1 建物、anchor へ寄せ） |
| 畑カバー | 建物のあと `markFarmLots` → `lotFarm`（全面畑スクエア／ミニ畑があるスクエアの空きセル＋縁 1 セル） |
| 公園 | `parkN = env/40`（上限 `len(inner)/3`）。**空き芝**へ `TagTree`（畑カバー外） |
| 木散布 | 空き + 芝上面。確率 `env/2`（curb は `env*3/2`）、cap **750**/1000。畑セルは対象外 |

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

## Champs（畑）

| 項目 | 規則 |
|------|------|
| ゲート | `pop ≥ 3` |
| タイミング | dalle のあと、道路・建物の前 |
| Arterial / Peon | 密度あり空きミニ → `DefineSprite_521` 1–5 + `503/1`。密度 0 フリンジ → `DefineSprite_401` 1–6 |
| カタログタグ | どちらも **`ground`**（建物プール外） |
| リフト | peon big は `farmGrassLift = 20` |
| **木との排他** | Game.hx どおり畑 XOR 木。`lotFarm` カバー上に公園・散布木を置かない。木は空き芝のみ |

---

## 制約まとめ

| 制約 | 内容 |
|------|------|
| 道路セルに建物なし | `cellRoad` は lot 候補外 |
| Peon | plate あたり最大 1 建物 |
| 公園は建物を減らす | `env` で公園枠が増えると同 pop の建物枠が減りうる |
| 木は建物プールに混ぜない | `TagTree` 専用経路 |
| 木は畑の上に乗せない | `lotFarm` と `lotPark` は排他（#110） |

---

## 参照実装

| 話題 | パス |
|------|------|
| 密度 | `api/internal/render/density.go` |
| ゾーン / ロット | `api/internal/render/zone.go`, `zone_density.go` |
| 畑 | `api/internal/render/map_farm.go` |
