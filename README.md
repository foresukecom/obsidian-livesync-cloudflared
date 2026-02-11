# Obsidian Remote Sync with Cloudflare Tunnel

Obsidian の Self-hosted LiveSync を Cloudflare Tunnel で外部公開するための Docker 構成。
自宅サーバーのポート開放なしに、安全にノート同期環境を構築できます。

## 📂 Directory Structure

```
.
├── obsidian-livesync/ # Obsidianノート同期 (CouchDB)
└── tunnel/            # 外部公開用トンネル (Cloudflare Tunnel)
```

## 🚀 Getting Started

### 1. 前提条件
* Docker Engine & Docker Compose がインストールされていること
* Cloudflare のアカウントおよびトンネル設定が済んでいること

### 2. 環境変数の設定 (重要)
本リポジトリにはパスワード等の機密情報を含む `.env` ファイルは含まれていない（`.gitignore` 対象）。
各ディレクトリにあるサンプルファイル（`.env.example`）をコピーし、本番用の `.env` を作成すること。

```bash
# obsidian-livesync の場合
cd obsidian-livesync
cp .env.example .env
nano .env  # 実際のユーザー名とパスワードを入力

# tunnel の場合
cd ../tunnel
cp .env.example .env
nano .env  # Cloudflare Tunnel トークンを入力
```

### 3. サービスの起動

各ディレクトリで以下のコマンドを実行し、コンテナを起動する。

```bash
# Cloudflare Tunnel を起動
cd tunnel
docker compose up -d

# Obsidian LiveSync (CouchDB) を起動
cd ../obsidian-livesync
docker compose up -d
```

## 🛠 Services Overview

### 🚇 tunnel (Cloudflare Tunnel)
自宅サーバーを安全に外部公開するための入り口。ポート開放を行わずに外部からの HTTPS アクセスを可能にする。
* **Main Container:** `cloudflared`
* **接続先:** Obsidian LiveSync (CouchDB) の 5984 ポート
* **メリット:**
    * ルーターのポート開放が不要
    * Cloudflare の CDN とセキュリティ機能を利用可能
    * HTTPS 通信が自動的に有効化

### 📝 obsidian-livesync (CouchDB)
Obsidianノートを複数デバイス間でリアルタイム同期するためのバックエンドサーバー。
* **Main Container:** CouchDB 3.3.3
* **Port:** 5984
* **機能:**
    * Obsidianプラグイン「Self-hosted LiveSync」と連携
    * 複数デバイス間でのノートのリアルタイム同期
    * CORS設定により Obsidian アプリからの接続を許可
* **設定ファイル:** `local.ini` で最大ドキュメントサイズ（50MB）やCORS設定をカスタマイズ

## 📦 Operations

### コンテナの更新 (Update)
イメージを最新化して再起動する場合：

```bash
cd obsidian-livesync  # または tunnel
docker compose pull
docker compose down
docker compose up -d
docker image prune -f  # 古いイメージの削除
```

### バックアップ運用
以下のディレクトリは定期的にバックアップを取得すること：
* `obsidian-livesync/data/` - CouchDB のデータディレクトリ
* `.env` ファイル - Git管理外のため手動バックアップ必須

### ログの確認
```bash
# コンテナのログを確認
docker compose logs -f

# 特定のコンテナのログのみ表示
docker logs obsidian-livesync
docker logs cloudflared_gateway
```

## ⚠️ Security Notes
* **`.env` ファイルは絶対にコミットしないこと**
* `local.ini` の `[admins]` セクションにパスワードハッシュを直接記載しない（環境変数で管理）
* Cloudflare Tunnel のトークンは厳重に管理すること
