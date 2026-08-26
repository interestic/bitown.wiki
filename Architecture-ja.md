# アーキテクチャ

**言語:** [[Architecture|English]] · 日本語

関連: [[Home-ja]] · [[Sectors-ja]] · [[API-Reference-ja]]

---

## 全体構成

```mermaid
flowchart TD
    subgraph Visitors["訪問者"]
        Blog["ブログ / 個人サイト\n(iframe embed)"]
        README["GitHub README\n(&lt;img&gt; badge)"]
        CityPage["都市ページ"]
    end

    subgraph CDN["CloudFront (CDN)"]
        CF["バッジ SVG / OG: TTL 2h\n静的アセット: 長期\nNext.js 静的 ← S3"]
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
| **Lightsail 1 台** | $5/月。Go + PG + Redis が 1 GB で余裕 |
| **Go** | シングルバイナリで `scp` デプロイ |
| **PostgreSQL（Lightsail）** | マネージド DB は予算超過しやすい |
| **Valkey** | 日次ハッシュ KV + ランキングキャッシュ |
| **Supabase Free** | OAuth + JWT のみ。DB は自前 |
| **CloudFront** | バッジ・OG を CDN キャッシュ |

---

## コスト概算

| 項目 | 月額 |
|------|-----:|
| Lightsail $5 | $5 |
| CloudFront | $0 |
| S3 | $0 |
| Supabase Auth | $0 |
| Route 53 | $0.50 |
| ドメイン | ~$1 |
| **合計** | **≈ $7** |

---

## ディレクトリ構成

```
bitown/
├── api/          # Go バックエンド
├── frontend/     # Next.js 都市ページ
├── embed/        # 埋め込みウィジェット
├── web/          # Storybook カタログ
├── assets/sprites-v1/
├── docker-compose.yml
├── Makefile
└── …
```

---

## support の流れ

```mermaid
sequenceDiagram
    actor V as 訪問者
    participant W as ウィジェット
    participant API as Go API
    participant Redis as Valkey
    participant DB as PostgreSQL

    V->>W: 街をクリック
    W->>API: POST /api/cities/{slug}/support<br/>{"sector": "pop"}
    API->>Redis: SETNX visit:{date}:{city}:{hash}
    alt 当日済み
        Redis-->>API: 0
        API-->>W: 409
    else 新規
        Redis-->>API: 1
        API->>DB: UPDATE cities SET pop = pop + 1
        API->>DB: INSERT INTO visites_log
        API-->>W: 200 + city
    end
```

保存するのは `SHA-256(IP + UA + 日付 + シークレット)` のみ。生 IP は保存しません。

---

## sector unlock（population）

| Sector | 解放 population | Name |
|--------|----------------:|------|
| `pop` | 0 | population |
| `ind` | 50 | industry |
| `tra` | 100 | transport |
| `sec` | 300 | security |
| `env` | 500 | environment |
| `com` | 1000 | commerce |

詳細: [[Sectors-ja]]

---

## フェーズ

| フェーズ | アセット | ライセンス | リポジトリ |
|---------|---------|-----------|-----------|
| Phase 1（現在） | 公式 PNG 抽出 + 色替え | コード MIT / アセット CC BY-NC-SA | public |
| Phase 3（商用） | MagicaVoxel オリジナル | 全自前 | private |
