# bitown Wiki

**bitown** は、ブログやサイトのサイドバーに置くアイソメの小さな街。訪問者がクリックするたびに街が育つ。Flash 時代の [MyMiniCity / Miniville](http://miniville.fr/) を、Flash なしの現代 Web として再発明するプロジェクト。

---

## ページ一覧

| ページ | 内容 |
|--------|------|
| [[Home]] | このページ |
| [[Architecture]] | スタック・アーキテクチャ・ディレクトリ構成 |
| [[Local-Dev]] | ローカル開発環境のセットアップ・Makefile コマンド |
| [[API-Reference]] | REST API エンドポイント一覧 |

---

## ステータス

🚧 **Phase 1 — プロトタイプ開発中**（2026-08-19〜）

| | |
|---|---|
| コードライセンス | MIT |
| アセットライセンス (`assets/sprites-v1/`) | CC BY-NC-SA 4.0（Motion Twin 公式アーカイブ由来） |
| スタック | Go · PostgreSQL 16 · Valkey · Next.js · PixiJS |
| インフラ | AWS Lightsail $5/mo + CloudFront + S3 |

---

## クイックスタート

```bash
git clone https://github.com/interestic/bitown.git
cd bitown
cp .env.example .env
make up
```

API: http://localhost:8080  
ヘルスチェック: http://localhost:8080/api/health

---

## 仕組み

```mermaid
flowchart LR
    Owner["街のオーナー"] -->|"埋め込みコードを\nブログに設置"| Blog["ブログ / サイト"]
    Visitor["訪問者"] -->|"1日1回\n街をクリック"| Widget["埋め込みウィジェット"]
    Visitor --> CityPage["都市ページ"]
    Widget --> API["都市 API"]
    CityPage --> API
    API --> Render["アイソメレンダラ"]
    API --> Rank["ランキング"]
    Render --> Widget
    Render --> CityPage
```
