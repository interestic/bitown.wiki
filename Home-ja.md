# bitown Wiki

**bitown** は、ブログやサイトのサイドバーに置くアイソメの小さな街です。訪問者がクリックするたびに街が育ちます。Flash 時代の [MyMiniCity / Miniville](http://miniville.fr/) を、Flash なしの現代 Web として再発明するプロジェクトです。

**言語:** [[Home|English]] · 日本語

用語の正は英語の [[Glossary]] / [[Glossary-ja]] に揃えます（例: **population**, **roadless town**, **hut foot**）。

---

## ページ（日本語）

| ページ | 内容 |
|--------|------|
| [[Home-ja]] | このページ |
| [[Glossary-ja]] | 用語集（英単語が正） |
| [[Architecture-ja]] | スタック・構成・コスト |
| [[Local-Dev-ja]] | ローカルセットアップ・Makefile |
| [[API-Reference-ja]] | REST エンドポイント |
| [[Map-Rendering-ja]] | 幾何・roadless / arterial・パイプライン・lift |
| [[Roads-ja]] | arterial 計画・スタイル・CROSS |
| [[Placement-ja]] | square density・ロット・ゾーン・farm |
| [[Growth-and-Catalog-ja]] | building band・tier・unlock・カタログ |
| [[Sectors-ja]] | sector unlock・support・地図への効き |

## Pages (English)

| Page | Contents |
|------|----------|
| [[Home]] | Top |
| [[Glossary]] | Glossary |
| [[Architecture]] | Architecture |
| [[Local-Dev]] | Local Dev |
| [[API-Reference]] | API Reference |
| [[Map-Rendering]] | Map Rendering |
| [[Roads]] | Roads |
| [[Placement]] | Placement |
| [[Growth-and-Catalog]] | Growth and Catalog |
| [[Sectors]] | Sectors |

---

## 仕様の読み方

地図まわりは次の順です。

1. 幾何・パイプライン → [[Map-Rendering-ja]]
2. 道路 → [[Roads-ja]]
3. 配置 → [[Placement-ja]]
4. カタログ・成長 → [[Growth-and-Catalog-ja]]
5. sector unlock → [[Sectors-ja]]

数値の参照先は `api/internal/render/` と `assets/sprites-v1/buildings.json` です。Wiki は要約です。

---

## ステータス

🚧 **Phase 1 — プロトタイプ**

| | |
|---|---|
| コードライセンス | MIT |
| アセットライセンス (`assets/sprites-v1/`) | CC BY-NC-SA 4.0（Motion Twin 公式アーカイブ） |
| スタック | Go · PostgreSQL 16 · Valkey · Next.js · PixiJS |
| インフラ | AWS Lightsail $5/mo + CloudFront + S3 |
| リポジトリ | https://github.com/interestic/bitown |
