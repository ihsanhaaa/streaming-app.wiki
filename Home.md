composer install

php artisan migrate

php artisan db:seed --class=PermissionTableSeeder

php artisan db:seed --class=CreateAdminUserSeeder

php artisan serve

source: https://www.codecheef.org/article/laravel-spatie-roles-and-permissions-tutorial-from-scratch