# 道路（Roads）

**言語:** [[Roads|English]] · 日本語

arterial 道路の計画とスタンプ（Game.hx BIG ROADS / CROSS）。

ゲート: [[Map-Rendering-ja]] — `tra > 0` または population ≥ 80。**roadless town** に道路なし。用語: [[Glossary-ja]]

---

## 軸とスタイル

ライブ square ごと、方向 `dir ∈ {0,1}` に最大 1 スタンプ。

| 項目 | 規則 |
|------|------|
| 存在 | 局所 `c ≥ 1` |
| スタイル | `≥ 1` 細暗 / `≥ 1.5` 土 / `≥ 5` アスファルト |
| グリッド印 | dir0 北辺 / dir1 西辺 |
| ライブ範囲 | `activeSquareSide(pop)` 中央寄せ |

スタイルは局所 `c`（`c * roadCoef` ではない）。

| 定数 | 値 | 意味 |
|------|---:|------|
| `roadStyleThin` | 0 | 細暗 |
| `roadStyleDirt` | 1 | 土 |
| `roadStylePave` | 2 | アスファルト |

`cityRoadCoef` は **CROSS スコア**専用。

---

## CROSS

square density が `0 < pop < 200` のとき `score = pop * (0.1 + roadCoef * 0.9)`。

| score | 結果 |
|------:|------|
| > 6 | CROSS（土） |
| > 9 | CROSS（アスファルト） |

---

## スプライト

| アセット | フレーム |
|----------|----------|
| `DefineSprite_702_mcRoad` | `dir*3 + style + 1`（1–6） |
| `DefineSprite_705` | CROSS 土 / 舗装 |

1 square 辺 = 1 スタンプ。足元 SE + `roadGrassLift`。plate ひし形へ clip。

---

## 制約

| 制約 | 内容 |
|------|------|
| roadless town | 道路なし |
| 軸の非対称 | 北／西印のため南端・東端は道路セルが付きにくい |
| 北はみ出し | plate clip 必須 |
| ファサード | 道路は floor パス（建物より先） |

---

## 参照実装

`layout.go` · `map_pipeline.go` · `atlas.go`
