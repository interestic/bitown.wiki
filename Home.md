# bitown Wiki

**bitown** is an embeddable isometric city for blogs and sidebars. Each visitor click helps the city grow. A modern, Flash-free revival of [MyMiniCity / Miniville](http://miniville.fr/).

**Language:** English · [[Home-ja|日本語]]

---

## Pages (English)

| Page | Contents |
|------|----------|
| [[Home]] | This page |
| [[Glossary]] | Canonical terms (one meaning per word) |
| [[Architecture]] | Stack, layout, cost |
| [[Local-Dev]] | Local setup and Makefile |
| [[API-Reference]] | REST endpoints |
| [[Map-Rendering]] | Geometry, roadless / arterial, pipeline, lift |
| [[Roads]] | Arterial planning, styles, CROSS |
| [[Placement]] | Square density, lots, zones, farm |
| [[Growth-and-Catalog]] | Building band, tier, unlock, catalog |
| [[Sectors]] | Sector unlock, support, map effects |

## Pages (日本語)

| ページ | 内容 |
|--------|------|
| [[Home-ja]] | トップ |
| [[Glossary-ja]] | 用語集 |
| [[Architecture-ja]] | アーキテクチャ |
| [[Local-Dev-ja]] | ローカル開発 |
| [[API-Reference-ja]] | API リファレンス |
| [[Map-Rendering-ja]] | 地図描画 |
| [[Roads-ja]] | 道路 |
| [[Placement-ja]] | 配置 |
| [[Growth-and-Catalog-ja]] | 成長とカタログ |
| [[Sectors-ja]] | セクター |

---

## How to read the map specs

Use [[Glossary]] names in discussion. Map layers:

1. Geometry / pipeline → [[Map-Rendering]]
2. Roads → [[Roads]]
3. Placement → [[Placement]]
4. Catalog / growth → [[Growth-and-Catalog]]
5. Sector unlock → [[Sectors]]

Source of truth for numbers: `api/internal/render/` and `assets/sprites-v1/buildings.json`. The wiki is a summary.

---

## Status

🚧 **Phase 1 — prototype**

| | |
|---|---|
| Code license | MIT |
| Asset license (`assets/sprites-v1/`) | CC BY-NC-SA 4.0 (Motion Twin archive) |
| Stack | Go · PostgreSQL 16 · Valkey · Next.js · PixiJS |
| Infra | AWS Lightsail $5/mo + CloudFront + S3 |
| Repository | https://github.com/interestic/bitown |
