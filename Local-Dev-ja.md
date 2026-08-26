# ローカル開発

**言語:** [[Local-Dev|English]] · 日本語

用語: [[Glossary-ja]]

## 必要なもの

- Docker Desktop
- Go 1.25+（ローカルビルド用）
- make

---

## セットアップ

```bash
git clone https://github.com/interestic/bitown.git
cd bitown
cp .env.example .env
make up
```

初回はイメージビルドで数分かかります。`make logs` でログをフォローできます。

---

## Makefile

| コマンド | 内容 |
|---------|------|
| `make up` | コンテナ起動（ビルド込み） |
| `make down` | 停止・削除 |
| `make logs` | 全ログ |
| `make logs-api` | API ログ |
| `make ps` | 稼働状態 |
| `make db` | psql |
| `make redis` | valkey-cli |
| `make migrate` | マイグレーション |
| `make build` | Go バイナリ（linux/amd64） |
| `make test` | テスト |
| `make lint` | golangci-lint |
| `make seed` | `testcity1`〜`10` 作成 |
| `make health` | ヘルスチェック |
| `make city-create` | テスト都市作成 |
| `make city-get` | 既定 slug 取得 |
| `make city-support` | `pop` に support |
| `make badge` | SVG バッジ取得 |

`make seed` は同じ育成パラメータで **slug 違いの地図**を比較するためです。レイアウト乱数はパスの `{slug}` 由来で、`?slug=` は効きません。

```bash
open "http://localhost:8080/api/cities/testcity1/map.png?pop=40&ind=130&com=150&env=110&sec=100"
open "http://localhost:8080/api/cities/testcity2/map.png?pop=40&ind=130&com=150&env=110&sec=100"
```

---

## Next.js

Docker 外起動を推奨（HMR が速い）:

```bash
make frontend-dev
# → http://localhost:3000
```

---

## DB

```bash
make db
\dt
SELECT slug, name, pop FROM cities ORDER BY pop DESC;
SELECT * FROM visites_log ORDER BY created_at DESC LIMIT 20;
```

---

## トラブル

**API が起動しない** → `make logs-api`

**DB 未初期化**

```bash
make down
docker volume rm bitown_pg_data
make up
```

**ポート競合:** 5432 / 6379 / 8080
