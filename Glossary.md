# ユビキタス言語（用語集）

開発・issue・レビューで使う名前の正本。地図の詳細は [[Map-Rendering]] / [[Placement]] / [[Roads]] / [[Growth-and-Catalog]] / [[Sectors]]。

**書き方の約束**

- コード識別子（`` `peonClip` ``、`` `lotFarm` ``）を正とし、日本語は括弧で併記する。
- 同じ英単語が別レイヤで別物なら、必ずレイヤを付ける（例: セクター `pop`、密度定数 `csPopPeon`、成長段階 peon）。
- 原作 Flash / Townzzy のフランス語は別名として残し、新規コードでは bitown 側の識別子を優先する。

---

## 最初に覚える同名語

ここを外すと会話がすれ違う。

### `pop` は 3 つある

| 呼び方 | 正体 | 典型値 | 正本 |
|--------|------|--------|------|
| **セクター `pop`** | 都市の人口スコア。support で +1。地図密度・解放・tier の入力 | 作成時 1、育ちで数十〜数百 | [[Sectors]] |
| **`csPopPeon` など（Cs.hx `POP_*`）** | **1 スクエア／ミニの局所密度**の分岐。都市 pop ではない | 3 / 2 / 20 / 200 | [[Placement]] |
| **成長段階 peon** | 都市 `pop < 40` の **建物 tier 天井** | `< 40` | [[Growth-and-Catalog]] |

「pop が 3」は畑ゲート（都市 pop）のこともあれば、ミニ密度 hut 閾値（`csPopPeon`）のこともある。必ずどちら側か書く。

### peon は 2 つある

| 呼び方 | 正体 | 条件 |
|--------|------|------|
| **peon（地図モード）** | **道路なし**の初期タウン。中央 dalle 島だけ描く | `tra == 0` かつ都市 `pop < 80` |
| **peon（成長段階）** | 低層寄り。landmark 禁止 | 都市 `pop < 40` |

地図モード peon でも都市 pop は 40 を超えうる（40…79 は道路なし＋中層解禁）。「peon だから小屋だけ」は成長段階の話。

使わない訳: 「農民」「貧民」。語源は Game.hx の極低密度ラベル。bitown では **道路なしタウン** または **低 pop 成長段階** と書く。

### ダイヤモンド（ダイア / mond）は大きさが違う

アイソメのひし形を「ダイア」「mond」と略してきたが、**何マス分か**を付けないと配置の話が壊れる。

| 呼び方 | マス | ピクセル目安 | 何に使う |
|--------|-----:|-------------:|----------|
| **アイソメタイル**（1 ダイヤモンド） | ミニセル 1 | 24×12（`isoTileW`×`isoTileH`） | グリッド 1 マスの上面 |
| **小ダイアモンド** | ミニセル **2×2** | 48×24 | peon の家の足。`genMiniSquare` のサブセル。中央 1 マスへスナップしない |
| **ミニ（象限）** | ミニセル **5×5** | 台座の 1/4 | スクエアを NW/NE/SW/SE に割った配置単位 |
| **dalle / 台地**（プレート） | ミニセル **10×10** = 1 スクエア | `mcDalle` 1 枚 | 地面スタンプ。家の足ではない |

「小ダイアに家を置く」＝ 2×2 サブセル上。**dalle 中央に 1 軒**ではない。

```text
スクエア（dalle 1 枚 = 10×10 ミニセル）
├── ミニ（象限）×4 …… 各 5×5
│     └── 小ダイアモンド（2×2）× 最大 4 …… 家の足
└── ミニセル ×100 …… グリッドの最小単位
```

---

## 地図の入れ子（幾何）

```mermaid
flowchart TB
  png["map.png crop<br/>displaySide=6 スクエア = 60×60 ミニセル"]
  flash["仮想 Flash 格子<br/>Cs.SIDE=30 = 300×300 ミニセル<br/>密度だけここで作って中央 crop"]
  sq["スクエア 1<br/>squareSide=10 / mcDalle 1 枚"]
  mini["ミニ（象限）1<br/>5×5"]
  cell["ミニセル 1<br/>iso 24×12"]

  flash --> png
  png --> sq
  sq --> mini
  mini --> cell
```

| 用語 | コード | 意味 |
|------|--------|------|
| **ミニセル** | グリッド座標 `(x,y)` | 最小の論理マス。1 マス = アイソメタイル 1 枚 |
| **スクエア** | `squareSide = 10` | 原作 `Cs.SQUARE_SIDE`。地面はスクエアごとに `mcDalle` 1 枚 |
| **ミニ / 象限** | `genMiniSquare` | スクエアを 4 分割した 5×5。家・ミニ畑の単位 |
| **displaySide** | `6` | PNG に載せるスクエア数（API サイズのため SIDE=30 全体は描かない） |
| **activeSquareSide** | `flashDisplaySide` を 6 でキャップ | 実際に生きているスクエア数。pop=1 → 6、pop=0 → 4 |
| **crop** | 中央 6×6 | 仮想 30×30 密度場から切り出す窓 |
| **SE 足元** | スクエアの南東西ミニセル | dalle / 幹線スタンプのアンカー |

実装: `api/internal/render/map.go`

---

## ドメイン（都市・支援）

| 用語 | コード / API | 意味 |
|------|----------------|------|
| **都市** | `City` | slug で一意の街 |
| **slug** | `citycore.ParseSlug` | 2–40 文字、小文字 `[a-z0-9]`、ハイフン可 |
| **セクター** | `pop` `ind` `tra` `sec` `env` `com` | 成長の 6 軸。support でどれかを +1 |
| **support** | `POST …/support` | 訪問者が 1 日 1 回セクターを押す操作 |
| **visites** | `visites_log` | 原作の「訪問」に相当。bitown では support が操作名、visites はログ／歴史語 |
| **セクター解放** | `IsUnlocked` | 都市 `pop` が閾値以上ならそのセクターを support できる。地図の folder unlock とは別 |
| **メトリクス** | `ComputeMetrics` | 所得・失業・道路容量・汚染・犯罪（表示用。配置そのものではない） |

セクターの地図への効き方は [[Sectors]]。

| セクター | 日本語 | 地図での主な効き |
|----------|--------|------------------|
| `pop` | 人口 | 密度・peon/幹線・tier・畑ゲート |
| `ind` | 産業 | 外周 industrial ゾーン |
| `tra` | 交通 | 幹線オン、CROSS スコア |
| `sec` | 治安 | landmark 出現の弱いブースト |
| `env` | 環境 | 公園数・木の散布。建物プールには混ぜない |
| `com` | 商業 | 中心 commercial ゾーン |

---

## 地図モード（peon / 幹線）

| 用語 | 条件 | 見た目 |
|------|------|--------|
| **peon（地図モード）** | `tra == 0` かつ `pop < 80` | 道路なし。中央 dalle 島。キャンバス `#BADCEB` |
| **幹線 / arterial** | `tra > 0` **または** `pop ≥ 80` | 疎な道路格子。キャンバス `#98CF54` |
| **peon 島** | `peonExtentCells` | 島の大きさ。pop≥1 なら PNG いっぱい（60×60） |
| **芝上面** | `peonGrassTopCell` | dalle 緑の上面。家・木・畑の足を置く場所 |
| **土縁** | 島外周 `peonGrassRimInset=2` | 茶色い側面。建物の足は置かない |
| **リフト** | `dalleGrassLift=20` など | スプライトを芝上面へ持ち上げる px。土縁の高さ補正 |

詳細: [[Map-Rendering]] · [[Roads]]

---

## 地面・スタンプ

| 用語 | 別名 | 意味 |
|------|------|------|
| **dalle** | `mcDalle`、台地、プレート | スクエア 1 枚分の盛り土＋芝。`DefineSprite_707` |
| **champs** | 畑、`lotFarm` | 原作フランス語。全面畑は `DefineSprite_401`、ミニ畑は `521` / `503` |
| **stamp** | スタンプ | 1 クリップを足元座標に焼くこと（セル単位 autotile ではない） |
| **atlas** | `sprites_v1_atlas.png` | 全クリップを詰めた PNG + フレームメタ |
| **clip / DefineSprite** | SWF 由来 ID | 抽出スプライト。例: `DefineSprite_707_mcDalle` |
| **foot / 足元** | anchor | アイソメで地面に接する点（画像下辺中央が正規化キャンバスの足） |
| **grass lift** | `dalleGrassLift` / `roadGrassLift` / `farmGrassLift` | 芝上面への縦ずらし |

**畑 XOR 木**: `lotFarm` の上に公園・散布木を置かない。原作 type 15（畑）と type 14（森）と同じ排他。

詳細: [[Placement]] の Champs

---

## 配置（ロット・ゾーン）

| 用語 | コード | 意味 |
|------|--------|------|
| **ロット** | `lotCell` | 「ここに何を置くか」の 1 マス分の決定 |
| **occupancy** | `lotEmpty` / `lotFarm` / `lotPark` / `lotBuilding` | ロットの用途 |
| **グリッドセル種別** | `cellLot` / `cellRoad` | 道路計画上のマス。道路には建物を置かない |
| **curb** | 道路 8 近傍 | 建物禁止。木は可（畑カバー上は不可） |
| **ゾーン** | `zoneTag` | 地図上の帯: residential / industrial / commercial |
| **タグ** | `buildings.json` の tag | カタログ分類。ゾーンと一致させつつ tree / ground / exclude などもある |
| **getBatType** | 原作 type 0…4 | 同一ゾーン内の建物種の重み。ゾーン契約を上書きしない |
| **密度場** | `genMapPop` / `bmpPop` | 仮想 30×30 に pop を撒き blur した場。crop して配置に使う |
| **chebyshev** | チェビシェフ距離 | 8 近傍が距離 1。同一フォルダ避けの半径 |

ゾーン契約（壊さない）:

- 中心 + `com > 0` → commercial
- 外周 + `ind > 0` → industrial
- それ以外 → residential
- 公園ロット → `tree`（建物ではない）

詳細: [[Placement]]

---

## 成長・カタログ

| 用語 | 意味 |
|------|------|
| **tier** | 建物の大きさ段階 0 小屋 … 3 landmark。都市 pop と局所密度で天井が決まる |
| **folder** | カタログ上の建物フォルダ（同一見た目のフレーム群） |
| **folder unlock** | `min_pop` / `min_ind` など。**support のセクター解放とは別レイヤ** |
| **pool / `pool_eligible`** | 抽選に載る主物だけ true（現行は mcHouse1/2/3 の primary 15 件） |
| **library / mcHouse1–3** | 原作 `updateLib` のサイズ枠。密度または都市 pop で解禁 |
| **landmark** | 高 pop・条件付きで混ざる目立つ建物。peon 成長段階では禁止 |
| **exclude** | UI 断片など。建物プールに入れない |
| **module / deco** | 主物の部品。単体置きしない（`placeable_hint=false` が多い） |

成長段階（都市 `pop`）:

| 段階 | pop | 最大 tier |
|------|----:|----------:|
| peon | `< 40` | 1 |
| normal | `40 … 119` | 2 |
| big+ | `≥ 120` | 3 |

詳細: [[Growth-and-Catalog]]

---

## 原作・参照実装

| 用語 | 役割 |
|------|------|
| **Miniville / MyMiniCity** | Motion Twin の Flash 原作（2007–2022） |
| **Game.hx / Cs.hx** | 配置・定数の正本（WebGamesArchives） |
| **Townzzy** | 原作に近い参照クライアント。見た目合わせの観測源。bitown のコード識別子にはしない |
| **bat** | 原作フランス語で建物。`getBatType` / `addBat`。新規コードでは building / lot |
| **type 14 / 15 / 2** | 原作オブジェクト種。森・全面畑・ミニ畑。bitown では tag `tree` / `ground` と occupancy |
| **WW / HH** | `Cs.WW=24` `Cs.HH=12` → `isoTileW` / `isoTileH` |

実装の正本はリポジトリの `api/internal/render/` と `assets/sprites-v1/buildings.json`。原作は写像の根拠。Townzzy は見た目の照合。

---

## 推奨する言い方

| 使う | 使わない / 曖昧 |
|------|-----------------|
| セクター `pop` / 都市 pop | 裸の「pop=3」（密度か都市か不明） |
| peon 地図 / peon 段階 | 裸の「peon」 |
| ミニセル / スクエア / ミニ / 小ダイアモンド | 裸の「ダイア」「マス」「セル」 |
| dalle / 台地 | 「大きなダイア」（小ダイアと混同） |
| champs / 畑 / `lotFarm` | 裸の「farm」（unlock やメトリクスと紛らわしい） |
| 幹線 / arterial | 「道路がある街」（peon にも dalle の縁はある） |
| support | 訪問とだけ言う（visites はログ側） |
| folder unlock / セクター解放 | 裸の「unlock」 |

---

## 索引

| 用語 | 節 |
|------|----|
| arterial / 幹線 | 地図モード |
| atlas / stamp / clip | 地面・スタンプ |
| bat / type 14・15 | 原作 |
| champs / 畑 / `lotFarm` | 地面・スタンプ |
| chebyshev | 配置 |
| CROSS | [[Roads]] |
| crop / displaySide | 地図の入れ子 |
| curb | 配置 |
| dalle / mcDalle / 台地 | 地面・スタンプ |
| diamond / ダイア / mond | 同名語 |
| env / 公園 / 木 | ドメイン、配置 |
| folder / library / mcHouse | 成長・カタログ |
| landmark | 成長・カタログ |
| lot / occupancy | 配置 |
| ミニ / 象限 / `genMiniSquare` | 地図の入れ子 |
| ミニセル | 地図の入れ子 |
| peon | 同名語、地図モード |
| pop | 同名語 |
| セクター / support / visites | ドメイン |
| 小ダイアモンド | 同名語 |
| スクエア | 地図の入れ子 |
| tier / unlock | 成長・カタログ |
| Townzzy / Game.hx | 原作 |
| ゾーン / タグ | 配置 |
| 芝上面 / 土縁 / リフト | 地図モード |
