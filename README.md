# n8n Docker セットアップ

このリポジトリは、Docker Compose を使用した n8n のセットアップを提供します。

## 前提条件

- Docker がインストールされていること
- Docker Compose がインストールされていること

## 初期セットアップ

### 1. 環境変数ファイルの作成

`.env.template` をコピーして `.env` ファイルを作成します：

```bash
cp .env.template .env
```

### 2. 環境変数の設定

`.env` ファイルを編集し、以下の重要な設定を変更してください：

- `N8N_BASIC_AUTH_PASSWORD`: n8n のログインパスワード
- `POSTGRES_PASSWORD`: PostgreSQL のパスワード
- `DB_POSTGRESDB_PASSWORD`: n8n がデータベースに接続する際のパスワード（POSTGRES_PASSWORD と同じ値）
- `N8N_ENCRYPTION_KEY`: 暗号化キー（最低10文字、ランダムな文字列を推奨）
- `WEBHOOK_URL`: 外部からアクセス可能な場合は、適切な URL に変更

### 3. Docker コンテナの起動

```bash
docker-compose up -d
```

初回起動時は、PostgreSQL のデータベース初期化と n8n のセットアップが行われます。

## アクセス方法

n8n の Web インターフェースには以下の URL でアクセスできます：

```
http://localhost:5678
```

デフォルトのログイン情報（`.env` で設定した値）：
- ユーザー名: `admin`
- パスワード: `.env` ファイルの `N8N_BASIC_AUTH_PASSWORD` で設定した値

## よく使うコマンド

### コンテナの起動

```bash
docker-compose up -d
```

### コンテナの停止

```bash
docker-compose down
```

### ログの確認

```bash
# 全てのログを表示
docker-compose logs -f

# n8n のログのみ表示
docker-compose logs -f n8n

# PostgreSQL のログのみ表示
docker-compose logs -f postgres
```

### コンテナの再起動

```bash
docker-compose restart
```

### コンテナの状態確認

```bash
docker-compose ps
```

### 最新イメージの取得

```bash
docker-compose pull
```

## ディレクトリ構造

```
.
├── docker-compose.yml      # Docker Compose 設定ファイル
├── .env.template          # 環境変数テンプレート
├── .env                   # 環境変数ファイル（作成が必要）
├── .gitignore             # Git 除外設定
├── Volumes/               # 永続化データ（.gitignore で除外）
│   ├── n8n/
│   │   └── data/         # n8n のワークフローと設定
│   └── postgres/
│       └── data/         # PostgreSQL のデータ
└── README.md             # このファイル
```

## データのバックアップ

永続化データは `Volumes/` ディレクトリに保存されています：

- **n8n データ**: `Volumes/n8n/data/`
  - ワークフロー、認証情報、設定などが含まれます

- **PostgreSQL データ**: `Volumes/postgres/data/`
  - データベースの全データが含まれます

定期的にこれらのディレクトリをバックアップすることを推奨します。

## トラブルシューティング

### コンテナが起動しない場合

1. ログを確認：
   ```bash
   docker-compose logs
   ```

2. ポートが既に使用されていないか確認：
   - n8n: 5678
   - PostgreSQL: 5432

3. `.env` ファイルの設定を確認

### データベース接続エラー

- `.env` ファイルの `POSTGRES_PASSWORD` と `DB_POSTGRESDB_PASSWORD` が同じ値であることを確認
- PostgreSQL コンテナが正常に起動しているか確認：
  ```bash
  docker-compose ps postgres
  ```

### 全てをリセットする場合

**警告**: 以下のコマンドは全てのデータを削除します。

```bash
docker-compose down -v
rm -rf Volumes/
mkdir -p Volumes/n8n/data Volumes/postgres/data
docker-compose up -d
```

## セキュリティに関する注意事項

- `.env` ファイルは Git にコミットしないでください（`.gitignore` に含まれています）
- 本番環境では、強力なパスワードと暗号化キーを使用してください
- 外部からアクセス可能にする場合は、HTTPS を使用することを推奨します
- 定期的にバックアップを取得してください

## 更新方法

n8n と PostgreSQL を最新版に更新する場合：

```bash
docker-compose pull
docker-compose up -d
```

## サポート

- n8n 公式ドキュメント: https://docs.n8n.io/
- n8n コミュニティフォーラム: https://community.n8n.io/
