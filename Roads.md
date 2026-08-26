# Roads

幹線道路（arterial）の計画とスタンプ。Game.hx `genSquare` の BIG ROADS / CROSS ROADS に寄せた実装。

前提: [[Map-Rendering]] の arterial ゲート（`tra > 0`、または population ≥ 80）。**roadless town** には道路を置かない。Terms: [[Glossary]]。

---

## 軸とスタイル

各ライブスクエアについて、方向 `dir ∈ {0,1}` ごとに最大 1 スタンプ。

| 項目 | 規則 |
|------|------|
| 存在 | 局所スコア `c ≥ 1` |
| スタイル | `c ≥ 1` → 細暗（0） / `≥ 1.5` → 土（1） / `≥ 5` → アスファルト（2） |
| グリッド印 | dir0: スクエア**北辺**の横列 / dir1: **西辺**の縦列 |
| ライブ範囲 | `activeSquareSide(pop)` の中央寄せ origin から |

スタイル判定は **局所 `c`**（`c * roadCoef` ではない）。PNG は SIDE=30 の中央 crop なので、都市全体の `roadCoef` だと中心まで土のままになりやすい。

| 定数 | 値 | 意味 |
|------|---:|------|
| `roadStyleThin` | 0 | 細暗 |
| `roadStyleDirt` | 1 | 土 |
| `roadStylePave` | 2 | アスファルト |
| `roadDir0` | bit0 | mcRoad フレーム 1–3 |
| `roadDir1` | bit1 | mcRoad フレーム 4–6 |

`cityRoadCoef = min((tra*5+100)/pop, 1)` は **CROSS スコア**用（舗装スタイル判定には使わない）。

---

## CROSS（交差）

条件: スクエア pop が `0 < pop < 200`（`csPopHuge`）かつ

```text
score = pop * (0.1 + roadCoef * 0.9)
```

| score | 結果 |
|------:|------|
| > 6 | CROSS（土寄りフレーム） |
| > 9 | CROSS（アスファルトフレーム） |

---

## スプライト

| アセット | フレーム |
|----------|----------|
| `DefineSprite_702_mcRoad` | `frame = dir*3 + style + 1`（1–6） |
| `DefineSprite_705` | CROSS: 土=`1_v00` / 舗装=`2_v00` |

描画:

- **1 スクエア辺 = 1 スタンプ**（セル単位 autotile ではない）
- 足元: スクエア SE + `roadGrassLift`（8px）
- 隣接同軸への `axisOverlapNudge`（pull=0.1）
- 台地ダイヤモンドへ clip（道路 expand 0.22 / CROSS 0.12）

Storybook ラベル: `web/src/catalog/roadDiamondLayouts.ts`

---

## 制約・既知の見た目

| 制約 | 内容 |
|------|------|
| Peon | 道路なし |
| 軸の非対称 | 北／西辺に印を付けるため、島の南端・東端には論理道路セルが付きにくい（原作と同じ） |
| 北はみ出し | 未 clip の 702 は空へ伸びうる → **台地 clip 必須** |
| ファサード | 道路は floor パス（建物より先）。胴を横切らない |

---

## 参照実装

| 話題 | パス |
|------|------|
| 計画 | `api/internal/render/layout.go` |
| 描画 | `api/internal/render/map_pipeline.go` |
| ピック | `api/internal/render/atlas.go`（`PickRoadKey` / `PickRoadCrossKey`） |
