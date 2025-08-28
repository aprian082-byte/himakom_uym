web: sh -c "composer install --no-dev --prefer-dist --optimize-autoloader && php artisan key:generate --force --no-interaction || true && php artisan storage:link || true && php artisan config:cache && php artisan route:cache && php artisan view:cache && php artisan migrate --force --no-interaction && php -d variables_order=EGPCS -S 0.0.0.0:$PORT -t public public/index.php"

