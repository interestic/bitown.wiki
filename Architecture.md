# Architecture

## 全体構成

```
訪問者（ブログ / GitHub README / 都市ページ）
       │ iframe embed / <img> badge      │ 都市ページ
       ▼                                 ▼
┌─────────────────────────────────────────────┐
│            CloudFront（CDN）                 │
│  - バッジ SVG / OG 画像: TTL 2h             │
│  - 静的アセット（JS/CSS/スプライト）: 長期  │
│  - Next.js 静的出力: S3 Origin              │
└────────────────────┬────────────────────────┘
                     │ API miss
                     ▼
┌─────────────────────────────────────────────┐
│        Lightsail インスタンス × 1            │
│        ($5/月 · 1 vCPU · 1 GB RAM)          │
│                                              │
│  Go API :8080  PostgreSQL 16  Valkey 8       │
│  (systemd)     (apt)          (apt)          │
│  Caddy（リバースプロキシ + TLS）             │
└─────────────────────────────────────────────┘

認証: Supabase Auth (Free) — JWT 検証のみ Go 側で実施
```

---

## スタック選定

| 判断 | 理由 |
|------|------|
| **Lightsail 1 台** | $5/月。Go + PG + Redis が 1 GB で余裕。書き込みは 1 都市 1 日数件 |
| **Go** | 学習したい + シングルバイナリで `scp` デプロイが楽 + メモリ効率 |
| **PostgreSQL（Lightsail 内蔵）** | Aurora Serverless は $15〜で過剰。自前なら追加コスト $0 |
| **Valkey（Redis 互換）** | 日次ハッシュの KV + ランキングキャッシュだけ。外部サービス不要 |
| **Supabase Free** | Auth（OAuth）だけ借りる。DB は使わない |
| **CloudFront** | バッジ・OG 画像のキャッシュで Lightsail のトラフィック上限を回避 |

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

```
ウィジェット内でクリック
  → POST /api/cities/{slug}/support  {"sector": "pop"}
    → Redis SETNX "visit:{date}:{city}:{hash(salt+IP+UA)}"  TTL=翌UTC0時まで
        すでに存在 → 409
        SET 成功  → UPDATE cities SET pop = pop + 1
                  → INSERT INTO visites_log
                  → 200 + 新しい都市ステート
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
