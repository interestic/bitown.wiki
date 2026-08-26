# 成長とカタログ（Growth and Catalog）

**言語:** [[Growth-and-Catalog|English]] · 日本語

建物プール、building band / tier、folder unlock、依存グラフ。

関連: [[Glossary-ja]] · [[Placement-ja]] · [[Sectors-ja]] · [[Map-Rendering-ja]]

---

## カタログタグ

| タグ | 役割 | 概数 |
|------|------|-----:|
| residential | 住宅 | 6 |
| industrial | 工業 | 1 |
| commercial | 商業 | 4 |
| landmark | landmark | 4 |
| road | 道路 | 5 |
| tree | 木 | 2 |
| ground | plate / farm | 18 |
| exclude | 配置禁止 | 212 |

---

## building band（都市全体）

| Band | population | Max tier |
|------|----------:|---------:|
| hut band | &lt; 40 | 1 |
| house band | 40 … 119 | 2 |
| city band | ≥ 120 | 3 |

局所密度の目安: `&lt;3`→0 / `&lt;20`→1 / `&lt;200`→2 / else 3。landmark は population &lt; 120 で 0。

| tier | 意味 |
|-----:|------|
| 0 | hut / 低層 |
| 1 | 普通住宅 |
| 2 | 中高層 / 倉庫 |
| 3 | landmark |

---

## house library

| id | 名前 | ゲート |
|---:|------|--------|
| 411 | mcHouse1 | 常時 |
| 522 | mcHouse2 | densityMax ≥ 20 または population ≥ 120 |
| 693 | mcHouse3 | densityMax ≥ 200 または population ≥ 350 |

---

## folder unlock

`min_pop` / `min_ind` など。**sector unlock**（[[Sectors-ja]]）とは別。

例: landmark は `min_pop=350` かつ `min_sec=300`。

---

## エンティティ

`pool_eligible=true` の primary のみプール（現行 15）。`707` = plate、`401`/`521` = farm（プール外）。

---

## 参照実装

`growth_pool.go` · `unlock.go` · `atlas_catalog.go` · `buildings.json`
