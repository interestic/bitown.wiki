# 用語集（Glossary）

**言語:** [[Glossary|English]] · 日本語

bitown で使う名前の正本です。**語そのものは英語**（population, roadless town, hut foot など）に揃えます。ここは日本語での説明です。1 意味 = 1 語。

詳細仕様: [[Map-Rendering-ja]] · [[Placement-ja]] · [[Roads-ja]] · [[Growth-and-Catalog-ja]] · [[Sectors-ja]]

---

## City and sectors

| Term | 意味 |
|------|------|
| **city** | slug で一意な街 |
| **slug** | 短い ID（`tokyo`）。小文字英数字とハイフン、2〜40 文字 |
| **sector** | 成長の 6 軸: `pop`, `ind`, `tra`, `sec`, `env`, `com` |
| **population** | セクター `pop`。support で +1。新規都市はだいたい 1 |
| **support** | 1 訪問者・1 都市・1 日にセクターを +1 |
| **sector unlock** | population が閾値に達するまでそのセクターを support できない |
| **folder unlock** | カタログ folder が地図に出る最小条件。sector unlock とは別 |
| **metrics** | 表示用指標（所得・失業・道路容量など） |

| Sector key | Name | 地図での主な効き |
|------------|------|------------------|
| `pop` | population | density、roadless / arterial、building band、farm |
| `ind` | industry | 外周の industrial zone |
| `tra` | transport | arterial roads |
| `sec` | security | landmark の弱いブースト |
| `env` | environment | 公園と木（建物プールには混ぜない） |
| `com` | commerce | 中心の commercial zone |

---

## Map grid

PNG は大きな仮想格子の中央 crop です。密度は 30×30 square で計算し、画像は 6×6 square（60×60 cell）です。

| Term | 意味 |
|------|------|
| **cell** | 最小の論理マス `(x, y)`。描画は **iso tile**（24×12 px） |
| **square** | 10×10 cell。**plate** スタンプ 1 枚 |
| **quadrant** | square の 5×5 四分割（NW / NE / SW / SE）。家・小 farm の単位 |
| **hut foot** | quadrant 内の 2×2。roadless town の家の足（plate 中央スナップなし） |
| **display side** | PNG 辺の square 数（いま 6） |
| **crop** | 仮想密度格子から PNG 用に切り出す窓 |
| **SE foot** | square 南東 cell。plate / arterial スタンプの基準 |

```text
plate / square (10×10 cells)
├── quadrant ×4 …… 各 5×5
│     └── hut foot (2×2) × 最大 4 …… 家の足
└── cell ×100
```

---

## Roadless town and arterial town

| Term | 条件 | 見た目 |
|------|------|--------|
| **roadless town** | `tra == 0` かつ population &lt; 80 | 道路なし。中央 plate island。青みの空 |
| **arterial town** | `tra > 0` または population ≥ 80 | 疎な道路。黄緑の空 |
| **plate island** | roadless town の plate 範囲 | population ≥ 1 なら PNG crop いっぱい |
| **grass top** | plate の緑上面 | 家・木・farm の足 |
| **soil rim** | plate の茶色側面 | 建物の足は置かない |
| **lift** | grass top への縦ずらし | 土縁に埋まらないようにする |

---

## Ground and sprites

| Term | 意味 |
|------|------|
| **plate** | square 1 枚分の盛り土＋芝（アセット `DefineSprite_707_mcDalle`） |
| **farm** | 畑スタンプ（全面または quadrant サイズ） |
| **stamp** | 足元にスプライトを 1 枚焼く（オートタイルではない） |
| **atlas** | 詰めたスプライトシート＋フレームメタ |
| **clip** | 抽出した 1 パーツ（ファイル名の DefineSprite） |
| **foot** | 地面接点（anchor） |
| **grass lift** | grass top までの lift 量 |

farm と木は排他（farm カバー上に公園・散布木なし）。

---

## Placement

| Term | 意味 |
|------|------|
| **lot** | 1 cell 分の配置決定 |
| **occupancy** | empty / farm / park / building |
| **road cell / lot cell** | 道路計画上の種別。road cell に建物なし |
| **curb** | 道路隣。建物禁止。farm 外なら木可 |
| **zone** | residential / industrial / commercial |
| **tag** | カタログ分類（`residential`, `tree`, `ground`, …） |
| **square density** | square / quadrant の混み具合。population ではない |
| **density threshold** | square density の区切り（hut / normal / mid / huge）。population ではない |
| **Chebyshev distance** | 斜め隣も距離 1（同一 folder 間隔） |

ゾーン: 中心＋commerce → commercial、外周＋industry → industrial、他 → residential、公園 lot → tree。

---

## Building band and catalog

**building band** は population による都市全体の建物サイズ天井（square density ではない）。

| Term | Population | Max tier |
|------|----------:|---------:|
| **hut band** | &lt; 40 | 1 |
| **house band** | 40–119 | 2 |
| **city band** | ≥ 120 | 3 |

| Term | 意味 |
|------|------|
| **tier** | 建物サイズ段階（0 hut … 3 landmark 級） |
| **folder** | 同じ見た目のカタロググループ |
| **pool** | 抽選に載るフレーム（primary のみ） |
| **house library** | mcHouse1–3。成長で 2・3 が開く |
| **landmark** | 希少な目立ち建物。hut band では出ない |
| **exclude** | UI 断片。街の建物に使わない |
| **module** | primary の部品。単体置きしないことが多い |

---

## Index

| Term | 節 |
|------|----|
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
