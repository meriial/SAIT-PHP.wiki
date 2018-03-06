## Permissions

If you get a permission error regarding `laravel.log` try running

```
sudo chmod -R 777 storage/
```

## Migrations

Create a migration

```
php artisan make:migration create_tweets --create=tweets
```

Run a migration

```
php artisan migrate
```