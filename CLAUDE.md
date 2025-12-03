# CLAUDE.md

このファイルは、Claude Code (claude.ai/code) がこのリポジトリで作業する際のガイダンスを提供します。

## プロジェクト概要

このディレクトリは n8n の Docker デプロイメント用にセットアップされています。現在、ディレクトリは空で、初期セットアップを待っている状態です。

## 想定されるセットアップ

典型的な n8n Docker セットアップでは以下のファイルが必要です:

- `docker-compose.yml` - n8n サービスの Docker Compose 設定
- `.env` - 設定用の環境変数（データベース認証情報、n8n 設定など）
- `data/` - n8n のワークフローと認証情報用の永続データディレクトリ
- `README.md` - セットアップと使用方法の説明

## よく使う n8n Docker コマンド

docker-compose.yml が作成された後:

```bash
# n8n を起動
docker-compose up -d

# n8n を停止
docker-compose down

# ログを表示
docker-compose logs -f

# サービスを再起動
docker-compose restart

# 最新のイメージを取得
docker-compose pull
```

## アーキテクチャに関する注意点

n8n は通常以下を必要とします:
- ワークフロー保存用の PostgreSQL または SQLite データベース
- キュー管理用の Redis（オプション、スケーリング用）
- ワークフローデータと認証情報用の永続ボリュームマウント
- 設定用の環境変数（webhook URL、暗号化キーなど）

デフォルトの n8n Web インターフェースはポート 5678 で動作します。
