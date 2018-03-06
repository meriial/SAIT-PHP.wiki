## Permissions

If you get a permission error regarding `laravel.log` try running

```
sudo chmod -R 777 storage/
```

## Specified key was too long; max key length is 767 bytes

If you get this error, check out the following link.

https://laravel-news.com/laravel-5-4-key-too-long-error

Your `AppServiceProvider` is found in 

```
app/Providers/AppServiceProvider.php
```

And there you want to add

```
use Illuminate\Support\Facades\Schema;
```

to the top (so it imports `Schema`) and ...

```
Schema::defaultStringLength(191);
```

to the `boot()` method.

## Migrations

Create a migration

```
php artisan make:migration create_tweets --create=tweets
```

Run a migration

```
php artisan migrate
```

To reset your database run

```
php artisan migrate:fresh
```

## Make a Model

```
php artisan make:model Models\ModelName
```

## Seeding Data

Add code to

```
databases/seeds/DatabaseSeeder.php
```

Then run...

```
php artisan db:seed
```