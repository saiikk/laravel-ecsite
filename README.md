# Docker設定作成
```
cp .env.docker.example .env.docker
```

# Laravel設定作成
```
cp src/.env.example src/.env
```

# コンテナ起動
```
docker compose up -d --build
```

# Laravelコンテナへ入る
```
docker compose exec app bash
```

# 依存関係インストール
```
composer install
```

# APP_KEY生成
```
php artisan key:generate
```

# DB作成
```
php artisan migrate
```