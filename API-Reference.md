# API Reference

Base URL（ローカル）: `http://localhost:8080`

セクター名や旧語（visites など）は [[Glossary]] の正式語表を見てください。人口フィールドの JSON キーは契約どおり `pop` のままです。

---

## GET /api/health

ヘルスチェック。

**Response 200**
```json
{"status": "ok"}
```

---

## POST /api/cities

都市を新規作成する。

**Request Body**
```json
{
  "name": "Tokyo",
  "slug": "tokyo",
  "country_code": "JP"
}
```

| フィールド | 型 | 制約 |
|-----------|-----|------|
| `name` | string | 2〜40 文字 |
| `slug` | string | 2〜40 文字、小文字英数字とハイフンのみ、一意 |
| `country_code` | string | ISO 3166-1 alpha-2（大文字 2 文字） |

**Response 201**
```json
{
  "slug": "tokyo",
  "name": "Tokyo",
  "country_code": "JP",
  "pop": 1,
  "ind": 0,
  "tra": 0,
  "sec": 0,
  "env": 0,
  "com": 0,
  "created_at": "2026-08-19T13:19:31.603151Z"
}
```

**Errors**
- `400` — バリデーションエラー
- `409` — slug が既に使用されている

---

## GET /api/cities/:slug

都市の現在の状態を取得する。

**Response 200**
```json
{
  "slug": "tokyo",
  "name": "Tokyo",
  "country_code": "JP",
  "pop": 42,
  "ind": 10,
  "tra": 5,
  "sec": 0,
  "env": 0,
  "com": 0,
  "created_at": "2026-08-19T13:19:31.603151Z"
}
```

**Errors**
- `404` — 都市が存在しない

---

## POST /api/cities/:slug/support

都市に visites を送る（1 訪問者 1 都市 1 日 1 回）。

**Request Body**
```json
{
  "sector": "pop"
}
```

| sector 値 | 解放 pop | 説明 |
|-----------|---------|------|
| `pop` | 0 | 人口（デフォルト） |
| `ind` | 50 | 産業 |
| `tra` | 100 | 交通 |
| `sec` | 300 | 治安 |
| `env` | 500 | 環境 |
| `com` | 1000 | 商業 |

詳細（地図への効き方・folder unlock との違い）: [[Sectors]]

**Response 200**（初回）
```json
{
  "city": { "slug": "tokyo", "pop": 43, ... },
  "message": "+1 pop!"
}
```

**Response 409**（当日済み）
```json
{
  "already_voted": true,
  "message": "You already supported this city today"
}
```

**Errors**
- `400` — 無効な sector
- `403` — sector がまだ解放されていない（pop が閾値未満）
- `404` — 都市が存在しない

---

## GET /api/rankings

都市ランキング（人口順）。

**Query Parameters**

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `country` | string | ISO 3166-1 alpha-2 で絞り込み（省略時: 全世界） |

**Response 200**
```json
[
  { "slug": "tokyo", "name": "Tokyo", "country_code": "JP", "pop": 9999, ... },
  ...
]
```

最大 20 件。

---

## GET /api/cities/:slug/map.png

アイソメ地図 PNG（2484×1776）。ETag 付き。  
`Cache-Control: public, max-age=300`（通常）。

地図の幾何・配置・道路仕様は [[Map-Rendering]] / [[Roads]] / [[Placement]] / [[Growth-and-Catalog]]。

**Errors**
- `404` — 都市が存在しない

### デバッグ上書き（DEBUG_MODE のみ）

```text
GET /api/cities/:slug/map.png?pop=460&ind=130&com=150&env=110&sec=100&tra=0
```

| クエリ | 意味 |
|--------|------|
| `pop` `ind` `tra` `sec` `env` `com` | セクター一時上書き |

レイアウト乱数のシードは **パスの `:slug`**（クエリに `slug=` を付けても無視される）。同一パラメータで別レイアウトを見るときは別都市（例: `testcity1` / `testcity2`）を使う。`make seed` で 1〜10 を用意できる（[[Local-Dev]]）。

デバッグ時は `Cache-Control: no-store` と `X-Bitown-Map-Debug: 1`。本番では無視される。

---

## GET /badge/:slug.svg

shields.io 風の SVG バッジ。GitHub README や blog に `<img>` タグで埋め込める。

**Response 200** — `image/svg+xml`  
`Cache-Control: public, max-age=7200`（CDN で 2h キャッシュ）

**使い方（Markdown）**
```markdown
[![bitown](https://bitown.dev/badge/tokyo.svg)](https://bitown.dev/city/tokyo)
```
