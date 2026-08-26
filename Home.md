# bitown Wiki

**bitown** は、ブログやサイトのサイドバーに置くアイソメの小さな街。訪問者がクリックするたびに街が育つ。Flash 時代の [MyMiniCity / Miniville](http://miniville.fr/) を、Flash なしの現代 Web として再発明するプロジェクト。

---

## ページ一覧

| ページ | 内容 |
|--------|------|
| [[Home]] | このページ |
| [[Glossary]] | **ユビキタス言語**（peon / pop / 小ダイアモンドなど） |
| [[Architecture]] | スタック・アーキテクチャ・ディレクトリ構成 |
| [[Local-Dev]] | ローカル開発環境のセットアップ・Makefile コマンド |
| [[API-Reference]] | REST API エンドポイント一覧 |
| [[Map-Rendering]] | 地図幾何・peon/幹線・描画パイプライン・リフト |
| [[Roads]] | 疎な道路計画・スタイル・CROSS・スタンプ制約 |
| [[Placement]] | 密度・ロット・ゾーン・champs |
| [[Growth-and-Catalog]] | tier・unlock・カタログタグ・エンティティ依存 |
| [[Sectors]] | セクター解放閾値・support・地図への効き方 |

---

## 仕様の読み方

用語（peon、セクター `pop`、小ダイアモンドなど）は [[Glossary]] を正とする。同じ英単語がレイヤごとに別物なので、地図仕様の前に同名語だけ目を通す。

地図まわりはレイヤが分かれている。

1. **幾何・パイプライン** → [[Map-Rendering]]
2. **道路の有無と見た目** → [[Roads]]
3. **どこに何を置くか** → [[Placement]]
4. **どのスプライトが候補か** → [[Growth-and-Catalog]]
5. **プレイヤーが触れるセクター解放** → [[Sectors]]

実装の正本はリポジトリの `api/internal/render/` と `assets/sprites-v1/buildings.json`。Wiki は要約。

---

## ステータス

🚧 **Phase 1 — プロトタイプ開発中**

| | |
|---|---|
| コードライセンス | MIT |
| アセットライセンス (`assets/sprites-v1/`) | CC BY-NC-SA 4.0（Motion Twin 公式アーカイブ由来） |
| スタック | Go · PostgreSQL 16 · Valkey · Next.js · PixiJS |
| インフラ | AWS Lightsail $5/mo + CloudFront + S3 |
| リポジトリ | https://github.com/interestic/bitown |
