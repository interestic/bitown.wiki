# Growth and Catalog

建物プール・成長 tier・フォルダ unlock・エンティティ依存関係。

関連: [[Glossary]] · [[Placement]] · [[Sectors]] · [[Map-Rendering]]

---

## カタログタグ

`assets/sprites-v1/buildings.json` + `sprite_tag_overrides.json`

| タグ | 役割 | 概数（現行 manifest） |
|------|------|----------------------:|
| residential | 住宅 | 6 |
| industrial | 工業 | 1 |
| commercial | 商業 | 4 |
| landmark | ランドマーク | 4 |
| road | 道路スプライト | 5 |
| tree | 木 | 2 |
| ground | plate / farm | 18 |
| exclude | 配置禁止（UI 断片など） | 212 |
| park / water | M1 未使用 | 0 |

Deny 部分文字列（manifest が古くても排除）: `mcLoading`, `mcAnti`, `mcDalle`, `mcRoad`, `brushWood`, …

---

## 成長 tier（都市全体）

`maxTierForPop`（`growth_pool.go`）:

| 段階 | pop | 最大 tier |
|------|----:|----------:|
| hut band | < 40 | 1 |
| house band | 40 … 119 | 2 |
| city band | ≥ 120 | 3 |

局所密度 → tier の目安: `<3`→0 / `<20`→1 / `<200`→2 / else 3。都市 pop で底上げ。

| その他 | 値 |
|--------|---|
| 外周距離² | `outerLotDist2 = (mapCols/2)²/2` = **450** |
| 遠外周 | `≥ 2×outer` は max tier **1**（工業除く） |
| `sectorMid` | **50**（ind/com ゾーンの tier≥2 ゲート） |
| landmark 混入 | pop`<120` → 0；else 最大 **120**/1000（`sec`/`com` でブースト） |
| 近傍回避 | **chebyshev≤1**（8 近傍）で既に置いた同一 folder を避ける（tier 問わず。roadless town の中層クローン対策） |

カタログ tier 意味:

| tier | 意味 |
|-----:|------|
| 0 | 小屋・低層 |
| 1 | 普通住宅・低層店舗 |
| 2 | 中高層・倉庫 |
| 3 | landmark / 突出高層 |

---

## House ライブラリ解禁（updateLib 相当）

| Library | 名前 | ゲート |
|--------:|------|--------|
| 411 | mcHouse1 | 常時 |
| 522 | mcHouse2 | `densityMax ≥ 20` または `pop ≥ 120` |
| 693 | mcHouse3 | `densityMax ≥ 200` または `pop ≥ 350` |

---

## フォルダ unlock（地図配置）

`buildings.json` の `unlock`（`min_pop` / `min_ind` / …）。ゼロは無条件。

| Base | タグ | tier | 条件 |
|------|------|-----:|------|
| `307`, `358` | commercial | 0 | `min_com = 1` |
| `269` | residential | 1 | `min_pop = 40` |
| `267` | residential | 2 | `min_pop = 120` |
| `295` | industrial | 2 | `min_pop = 120`, `min_ind = 50` |
| `320` | commercial | 2 | `min_pop = 120`, `min_com = 50` |
| `217`, `299`, `501`, `692` | landmark | 3 | `min_pop = 350`, `min_sec = 300` |
| `493` | commercial | 3 | `min_pop = 350`, `min_com = 50` |
| `361` | tree | — | `min_env = 80`（モジュール） |

これは **support のセクター解放**（[[Sectors]]）とは別レイヤ。地図は `FolderUnlock.satisfied(city)` でフィルタする。

---

## エンティティ依存関係

manifest フィールド:

| フィールド | 意味 |
|------------|------|
| `role` | `spawn_library` / `library_primary` / `building_module` / `deco_subpart` / `standalone` / `ui` / … |
| `pool_eligible` | **true のときだけ**建物抽選プールに入る（現行 **15** 件 = mcHouse1/2/3 の primary） |
| `library_ref` | `{ library_id, library_name, frame }` |
| `needed_characters` | このクリップが必要とする子キャラ（FFDec Needed、推移閉包） |
| `dependent_characters` | このクリップを参照する親（Dependent） |
| `placeable_hint` | 他から依存される子は `false`（単体置きしない） |
| `parent_primaries` | どの primary の部品か |

### 依存の読み方

```text
library_primary (pool_eligible=true)
  └── needed_characters → building_module / deco（木・部品など）
        └── placeable_hint=false が多い（親経由でのみ地図に出る）
```

例（概数）:

| Primary | library | needed 数 | dependent 数 |
|---------|---------|----------:|-------------:|
| `200` … `382` など | mcHouse1 (411) | 7–55 | 2–3 |
| `493`, `501` | mcHouse2 (522) | 29–115 | 2 |
| `692` | mcHouse3 (693) | ~199 | 2 |

インフラ系:

| Base | role / tag | 備考 |
|------|------------|------|
| `707` mcDalle | ground / spawn | 地面スタンプ |
| `702` mcRoad | road | 道路スタンプ |
| `401` / `521` farm | ground（override） | farm。**建物プール外** |

UI・断片は `exclude`。overrides の notes（例: `champs_farm_89`）で意図を残す。

---

## プールに入れないもの

- `exclude` タグ
- `pool_eligible=false`（モジュール・UI・spawn_library の多く）
- deny 部分文字列に当たるキー
- unlock 未達の folder
- 現在の都市 tier / ゾーン / house ライブラリで弾かれたもの

---

## 参照実装

| 話題 | パス |
|------|------|
| 成長プール | `api/internal/render/growth_pool.go` |
| unlock フィルタ | `api/internal/render/unlock.go` |
| マニフェスト読込 | `api/internal/render/atlas_catalog.go` |
| 正本データ | `assets/sprites-v1/buildings.json` |
| 上書き | `assets/sprites-v1/sprite_tag_overrides.json` |
| グラフ | `assets/sprites-v1/swf_character_graph.json` |
