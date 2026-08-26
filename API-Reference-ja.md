# API リファレンス

**言語:** [[API-Reference|English]] · 日本語

Base URL（ローカル）: `http://localhost:8080`

セクター名: [[Glossary-ja]]。**population** の JSON キーは `pop` のままです。

---

## GET /api/health

ヘルスチェック。**200** `{"status":"ok"}`

---

## POST /api/cities

都市を作成。

| フィールド | 型 | 制約 |
|-----------|-----|------|
| `name` | string | 2〜40 文字 |
| `slug` | string | 2〜40、小文字英数字とハイフン、一意 |
| `country_code` | string | ISO 3166-1 alpha-2 |

**201** 都市 JSON（新規はだいたい `pop: 1`）  
**400** バリデーション · **409** slug 使用中

---

## GET /api/cities/:slug

都市の現在状態。**404** なし

---

## POST /api/cities/:slug/support

**support**（1 訪問者・1 都市・1 日 1 回）。

| sector | 解放 population | Name |
|--------|----------------:|------|
| `pop` | 0 | population |
| `ind` | 50 | industry |
| `tra` | 100 | transport |
| `sec` | 300 | security |
| `env` | 500 | environment |
| `com` | 1000 | commerce |

地図への効き・folder unlock: [[Sectors-ja]]

**200** 初回 · **409** 当日済み · **400** 無効 · **403** 未解放 · **404** なし

---

## GET /api/rankings

population 順（最大 20）。`?country=` で ISO 絞り込み可。

---

## GET /api/cities/:slug/map.png

アイソメ PNG（2484×1776）。ETag、`max-age=300`。

仕様: [[Map-Rendering-ja]] · [[Roads-ja]] · [[Placement-ja]] · [[Growth-and-Catalog-ja]]

### デバッグ上書き（`DEBUG_MODE` のみ）

```text
GET /api/cities/:slug/map.png?pop=460&ind=130&com=150&env=110&sec=100&tra=0
```

シードはパスの `:slug`。別レイアウトは別都市（[[Local-Dev-ja]]）。`no-store` + `X-Bitown-Map-Debug: 1`。

---

## GET /badge/:slug.svg

SVG バッジ。`max-age=7200`。
