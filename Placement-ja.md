# 配置（Placement）

**言語:** [[Placement|English]] · 日本語

建物・木・公園: square density → lot → zone → 抽選。

関連: [[Glossary-ja]] · [[Map-Rendering-ja]] · [[Growth-and-Catalog-ja]] · [[Sectors-ja]]

---

## square density

`genMapPop`（`density.go`）: 30×30 に撒く → blur → 中央 6×6 crop。

**density threshold**（population ではない）:

| 定数 | 値 | 意味 |
|------|---:|------|
| `csPopPeon` | 3 | hut 級 |
| `csPopNormal` | 2 | `getBatType` 判定 |
| `csPopBig` | 20 | house2 寄り |
| `csPopHuge` | 200 | square 全体 lot |

---

## ロット充填

| ステップ | 規則 |
|----------|------|
| 候補 | `cellLot`、dist² + jitter |
| curb | 道路 8 近傍 → 建物なし（farm 外なら木可） |
| square | ≤0 skip / ≥200 で 1 lot / 他は 4 quadrant |
| quadrant | ≥20 → 1 lot / else hut foot / &lt;3 → hut |
| roadless clip | plate island + grass top。quadrant + hut foot（最大 4）。Chebyshev ≤ 2 |
| farm カバー | `lotFarm` |
| 公園 | `env/40`、grass top・farm 外 → `TagTree` |
| 木散布 | grass top、farm セル除外 |
| 後処理 | farm 近傍公園クリア |

---

## ゾーン

| zone | 条件 |
|------|------|
| commercial | dist² ≤ 109 かつ `com > 0` |
| industrial | 外周幅 6 かつ `ind > 0` |
| residential | それ以外 |

---

## farm

| 項目 | 規則 |
|------|------|
| ゲート | population ≥ 3 |
| タイミング | plate のあと |
| タグ | `ground` |
| lift | `farmGrassLift = 20` |
| 木 | farm XOR 木 |

---

## 制約

道路に建物なし。roadless は 4 quadrant。公園増で建物減りうる。木は建物プール外。farm 上に木なし。

---

## 参照実装

`density.go` · `zone.go` · `zone_density.go` · `map_farm.go` · `map_ground.go`
