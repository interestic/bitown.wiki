# API Reference

**Language:** English · [[API-Reference-ja|日本語]]

Base URL (local): `http://localhost:8080`

Sector names: [[Glossary]]. JSON key for **population** remains `pop`.

---

## GET /api/health

Health check.

**Response 200**
```json
{"status": "ok"}
```

---

## POST /api/cities

Create a city.

**Request body**
```json
{
  "name": "Tokyo",
  "slug": "tokyo",
  "country_code": "JP"
}
```

| Field | Type | Rules |
|-------|------|-------|
| `name` | string | 2–40 chars |
| `slug` | string | 2–40 chars, lowercase alnum + hyphen, unique |
| `country_code` | string | ISO 3166-1 alpha-2 (uppercase) |

**Response 201** — city JSON including `pop`…`com` (new city usually `pop: 1`).

**Errors:** `400` validation · `409` slug taken

---

## GET /api/cities/:slug

Current city state.

**Errors:** `404` missing city

---

## POST /api/cities/:slug/support

Send **support** once per visitor per city per day.

**Request body**
```json
{ "sector": "pop" }
```

| sector | Unlock population | Name |
|--------|------------------:|------|
| `pop` | 0 | population |
| `ind` | 50 | industry |
| `tra` | 100 | transport |
| `sec` | 300 | security |
| `env` | 500 | environment |
| `com` | 1000 | commerce |

Map effects vs folder unlock: [[Sectors]]

**200** first support · **409** already today · **400** bad sector · **403** sector locked · **404** missing city

---

## GET /api/rankings

Cities by population (max 20).

| Query | Type | Meaning |
|-------|------|---------|
| `country` | string | ISO 3166-1 alpha-2 filter (optional) |

---

## GET /api/cities/:slug/map.png

Isometric map PNG (2484×1776), ETag, `Cache-Control: public, max-age=300`.

Specs: [[Map-Rendering]] · [[Roads]] · [[Placement]] · [[Growth-and-Catalog]]

**Errors:** `404`

### Debug overrides (`DEBUG_MODE` only)

```text
GET /api/cities/:slug/map.png?pop=460&ind=130&com=150&env=110&sec=100&tra=0
```

Layout seed is the path `:slug` (query `slug=` ignored). Use different cities (`testcity1` / `testcity2`) for different layouts — [[Local-Dev]]. Response: `Cache-Control: no-store`, `X-Bitown-Map-Debug: 1`.

---

## GET /badge/:slug.svg

shields.io-style SVG badge. `Cache-Control: public, max-age=7200`.

```markdown
[![bitown](https://bitown.dev/badge/tokyo.svg)](https://bitown.dev/city/tokyo)
```
