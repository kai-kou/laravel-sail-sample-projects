# ローカル運用（GitHub Actions 不使用）

2026-12-25 の所有者指示により、本リポジトリでは GitHub Actions と Dependabot の自動更新を利用しない。
検証・公開・定期実行はすべて手元の環境（開発機または担当エージェントの実行環境）で完結させる。
PR を作る前とマージ前に、下記のローカル確認を実行し、結果を PR 本文に記録する。

## 検証

```bash
php -r "file_exists('.env') || copy('.env.example', '.env');"
composer install -q --no-ansi --no-interaction --no-scripts --no-progress --prefer-dist
php artisan key:generate
chmod -R 777 storage bootstrap/cache
php artisan migrate
vendor/bin/phpunit
```
