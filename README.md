# Keycloak Playground

Keycloak + PostgreSQL をローカルでテストするための Docker 構成です。

## 前提

- Docker Desktop（または Docker Engine + Compose）が使えること

## セットアップ

1. 環境変数ファイルを作成

	```bash
	cp .env.example .env
	```

2. コンテナを起動

	```bash
	docker compose up -d
	```

3. アクセス

	- URL: http://localhost:8080
	- 管理コンソール: http://localhost:8080/admin
	- 初期ユーザー: `.env` の `KEYCLOAK_ADMIN_USER`
	- 初期パスワード: `.env` の `KEYCLOAK_ADMIN_PASSWORD`

## 構成

- `keycloak`: `quay.io/keycloak/keycloak:26.1`
- `postgres`: `postgres:16`
- PostgreSQL データは Docker Volume `postgres_data` に保存

## 停止

```bash
docker compose down
```

