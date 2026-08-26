# Sectors

セクター（pop / ind / tra / sec / env / com）の解放・支援・地図への効き方。

関連: [[Glossary]] · [[Growth-and-Catalog]] · [[Placement]] · [[API-Reference]]

---

## セクター解放（support ゲート）

訪問者が `POST /api/cities/{slug}/support` で選べるセクターは、都市の **pop** が閾値以上のときだけ。

| sector | 解放に必要な pop | 意味 |
|--------|----------------:|------|
| `pop` | 0 | 人口（常時） |
| `ind` | 50 | 産業 |
| `tra` | 100 | 交通 |
| `sec` | 300 | 治安 |
| `env` | 500 | 環境 |
| `com` | 1000 | 商業 |

実装: `api/internal/citycore/sector.go` の `unlockThresholds` / `IsUnlocked`。

未解放セクターへの support は **403**。

---

## 値の制約

| 項目 | 規則 |
|------|------|
| `SectorValue` | **≥ 0**（負数は拒否）。ハード上限なし |
| support | **+1 / 訪問者 / 都市 / 日**（同一日の再送は 409） |
| 作成時 | 通常 `pop=1`、他セクター 0 |

---

## 地図・ゲームへの効き方（レイヤ別）

同じセクター値でも、用途がレイヤで分かれる。

### 1. Arterial / 道路

| 入力 | 効果 |
|------|------|
| `tra > 0` または `pop ≥ 80` | 幹線道路オン |
| `tra`, `pop` | `roadCoef = min((tra*5+100)/pop, 1)` → CROSS 出現 |

詳細: [[Roads]]

### 2. ゾーン・配置

| 入力 | 効果 |
|------|------|
| `com > 0` | 中心が commercial ゾーンになりうる |
| `ind > 0` | 外周が industrial ゾーンになりうる |
| `env` | 公園数 `env/40`、木の散布確率 |
| `pop` (population) | square density・ロット数・roadless / arterial |

詳細: [[Placement]]

### 3. 建物プール（folder unlock）

例: landmark は `min_pop=350` かつ `min_sec=300`。industrial 中級は `min_ind=50`。

詳細: [[Growth-and-Catalog]]

### 4. 表示メトリクス（JSON）

都市 GET に付く派生指標（道路容量 % など）も `tra`/`pop` と同系統の係数を使う。地図ゲートと表示がずれないように揃えてある。

---

## デバッグ上書き

`DEBUG_MODE=true` のときだけ:

```text
GET /api/cities/{slug}/map.png?pop=460&ind=130&com=150&env=110&sec=100
```

クエリでセクターを一時上書き。応答は `Cache-Control: no-store` と `X-Bitown-Map-Debug: 1`。  
シードはパスの `{slug}`（[[API-Reference]] / [[Local-Dev]]）。

本番では無効。

---

## 参照実装

| 話題 | パス |
|------|------|
| 解放閾値 | `api/internal/citycore/sector.go` |
| SectorValue | `api/internal/citycore/sector_value.go` |
| support ハンドラ | `api/internal/city/handler.go` |
| メトリクス | `api/internal/citycore/metrics.go` |
