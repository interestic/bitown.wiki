# Architecture

## 全体構成

```mermaid
flowchart TD
    subgraph Visitors["訪問者"]
        Blog["ブログ / 個人サイト\n(iframe embed)"]
        README["GitHub README\n(&lt;img&gt; badge)"]
        CityPage["都市ページ"]
    end

    subgraph CDN["CloudFront (CDN)"]
        CF["バッジ SVG / OG 画像: TTL 2h\n静的アセット: 長期\nNext.js 静的出力 ← S3"]
    end

    subgraph Lightsail["Lightsail $5/月 (Ubuntu 24.04)"]
        Caddy["Caddy\nリバースプロキシ + TLS"]
        GoAPI["Go API :8080\n(systemd)"]
        PG["PostgreSQL 16\n(apt)"]
        Valkey["Valkey 8\n(apt, Redis 互換)"]
    end

    Auth["Supabase Auth (Free)\nJWT 検証のみ"]

    Blog -->|"iframe"| CF
    README -->|"&lt;img&gt;"| CF
    CityPage --> CF
    CF -->|"API miss"| Caddy
    Caddy --> GoAPI
    GoAPI --> PG
    GoAPI --> Valkey
    GoAPI -.->|"JWT 検証"| Auth
```

---

## スタック選定

| 判断 | 理由 |
|------|------|
| **Lightsail 1 台** | $5/月。Go + PG + Redis が 1 GB で余裕。書き込みは 1 都市 1 日数件。Docker 不要でメモリ効率が高い |
| **Go** | シングルバイナリで `scp` デプロイが完結する。メモリフットプリントが小さく Lightsail $5 プランに収まる。標準ライブラリが充実しており外部フレームワーク依存を最小化できる |
| **PostgreSQL（Lightsail 内蔵）** | Aurora Serverless は $15〜で予算超過。Lightsail インスタンス上に直接インストールすれば追加コスト $0 |
| **Valkey（Redis 互換）** | 日次ハッシュの KV + ランキングキャッシュのみ。外部マネージドサービス不要で構成をシンプルに保てる |
| **Supabase Free** | OAuth + JWT 発行だけ借り、DB は自前 PostgreSQL を正本とする。Free プランで 50,000 MAU まで対応 |
| **CloudFront** | バッジ・OG 画像を CDN でキャッシュし、Lightsail の 2 TB/月転送上限内に収める |

---

## コスト概算

| 項目 | 月額 |
|------|------|
| Lightsail $5 プラン | $5 |
| CloudFront | $0（無料枠 1 TB 内） |
| S3 | $0（数 MB） |
| Supabase Auth | $0（Free） |
| Route 53 | $0.50 |
| ドメイン | $1（年 $12） |
| **合計** | **≈ $7 / 月** |

---

## ディレクトリ構成

```
bitown/
├── api/                     # Go バックエンド
│   ├── cmd/bitown/main.go   # エントリポイント
│   ├── internal/
│   │   ├── city/            # 都市 CRUD・visites・バッジ生成
│   │   ├── store/           # PostgreSQL + Redis 接続
│   │   └── middleware/      # CORS
│   ├── migrations/          # SQL マイグレーション
│   ├── go.mod / go.sum
│   ├── Dockerfile.dev       # air ホットリロード用
│   └── .air.toml
├── web/                     # Next.js フロントエンド（今後）
├── widget/                  # 埋め込み Vanilla JS（今後）
├── assets/
│   └── sprites-v1/          # Phase 1: 公式 PNG 色替え（CC BY-NC-SA）
├── infra/                   # Terraform（Lightsail + S3 + CloudFront）
├── .github/workflows/       # GitHub Actions CI/CD
├── docker-compose.yml       # ローカル開発
├── Makefile                 # 開発コマンド集
├── .env.example
└── LICENSE                  # MIT（コード）+ CC BY-NC-SA（アセット）
```

---

## visites の処理フロー

```mermaid
sequenceDiagram
    actor V as 訪問者
    participant W as ウィジェット
    participant API as Go API
    participant Redis as Valkey (Redis)
    participant DB as PostgreSQL

    V->>W: 街をクリック
    W->>API: POST /api/cities/{slug}/support<br/>{"sector": "pop"}
    API->>Redis: SETNX visit:{date}:{city}:{hash}<br/>TTL = 翌UTC 0:00 まで
    alt すでに存在（当日済み）
        Redis-->>API: 0 (already set)
        API-->>W: 409 already voted today
    else 新規
        Redis-->>API: 1 (set ok)
        API->>DB: UPDATE cities SET pop = pop + 1
        API->>DB: INSERT INTO visites_log
        DB-->>API: ok
        API-->>W: 200 + 新しい都市ステート
        W-->>V: アニメーション + pop 更新
    end
```

ユニークキーは `SHA-256(IP + UA + 日付 + サーバーサイドシークレット)` のハッシュのみ保存。生 IP は保存しない。

---

## セクター解放閾値（pop）

| セクター | 解放 pop | 説明 |
|---------|---------|------|
| 人口 (pop) | 0 | 常に有効 |
| 産業 (ind) | 50 | |
| 交通 (tra) | 100 | |
| 治安 (sec) | 300 | |
| 環境 (env) | 500 | |
| 商業 (com) | 1000 | |

---

## フェーズ戦略

| フェーズ | アセット | ライセンス | リポジトリ |
|---------|---------|-----------|-----------|
| Phase 1（現在） | 公式 PNG 抽出 + 色替え | コード MIT / アセット CC BY-NC-SA | public |
| Phase 3（商用） | MagicaVoxel オリジナル | 全自前 | private |
