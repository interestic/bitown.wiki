# セクター（Sectors）

**言語:** [[Sectors|English]] · 日本語

`pop` / `ind` / `tra` / `sec` / `env` / `com` の sector unlock・support・地図への効き。

関連: [[Glossary-ja]] · [[Growth-and-Catalog-ja]] · [[Placement-ja]] · [[API-Reference-ja]]

---

## sector unlock（support ゲート）

`POST …/support` できるのは、都市の **population** が閾値以上のセクターだけ。

| sector | 解放 population | Name |
|--------|----------------:|------|
| `pop` | 0 | population（常時） |
| `ind` | 50 | industry |
| `tra` | 100 | transport |
| `sec` | 300 | security |
| `env` | 500 | environment |
| `com` | 1000 | commerce |

未解放 → **403**。実装: `citycore/sector.go`

---

## 値の制約

| 項目 | 規則 |
|------|------|
| `SectorValue` | ≥ 0 |
| support | +1 / 訪問者 / 都市 / 日（再送 409） |
| 作成時 | だいたい `pop=1`、他 0 |

---

## 地図への効き

### 1. arterial / 道路

`tra > 0` または population ≥ 80 で arterial。詳細 [[Roads-ja]]

### 2. ゾーン・配置

`com` / `ind` / `env` / population → [[Placement-ja]]

### 3. 建物プール（folder unlock）

例: landmark は `min_pop=350` かつ `min_sec=300`。[[Growth-and-Catalog-ja]]

### 4. 表示メトリクス

道路容量 % など。地図ゲートと同系統の係数。

---

## デバッグ上書き

`DEBUG_MODE=true` のときだけクエリでセクター一時上書き。シードはパス `{slug}`（[[API-Reference-ja]] / [[Local-Dev-ja]]）。

---

## 参照実装

`sector.go` · `sector_value.go` · `handler.go` · `metrics.go`
