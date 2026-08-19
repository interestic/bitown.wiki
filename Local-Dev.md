# Local Dev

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

初回は Docker イメージのビルドがあるため数分かかる。  
`make logs` でコンテナのログをリアルタイム確認できる。

---

## Makefile コマンド一覧

| コマンド | 内容 |
|---------|------|
| `make up` | コンテナを起動（ビルド込み） |
| `make down` | コンテナを停止・削除 |
| `make logs` | 全コンテナのログをフォロー |
| `make logs-api` | Go API のログのみフォロー |
| `make ps` | コンテナの稼働状態を確認 |
| `make db` | psql で PostgreSQL に接続 |
| `make redis` | valkey-cli で Redis に接続 |
| `make migrate` | マイグレーションを手動実行 |
| `make build` | Go バイナリをローカルビルド（linux/amd64） |
| `make test` | Go テスト実行 |
| `make lint` | golangci-lint 実行 |
| `make seed` | テスト用都市データを投入 |
| `make health` | ヘルスチェック |
| `make city-create` | テスト都市を作成 |
| `make city-get` | テスト都市を取得 |
| `make city-support` | pop に visites を送る |
| `make badge` | SVG バッジを取得して表示 |

---

## Next.js（Web フロントエンド）

Next.js は Docker 外で直接起動することを推奨（HMR が速い）。

```bash
cd web
npm ci
npm run dev
# → http://localhost:3000
```

---

## DB 直接操作

```bash
make db
# psql が起動する

# テーブル確認
\dt

# 都市一覧
SELECT slug, name, pop FROM cities ORDER BY pop DESC;

# visites ログ確認
SELECT * FROM visites_log ORDER BY created_at DESC LIMIT 20;
```

---

## よくあるトラブル

**API が起動しない**
```bash
make logs-api  # エラーメッセージを確認
```

**DB が初期化されない**
```bash
make down
docker volume rm bitown_pg_data  # ボリュームを削除して再作成
make up
```

**ポートが競合する**
- 5432: PostgreSQL
- 6379: Valkey
- 8080: Go API

ローカルで同ポートを使用しているプロセスを停止してから `make up`。
