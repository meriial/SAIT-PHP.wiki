## Exercise 1a

* Create a new laravel project called `todo`

* Create a new BitBucket repo for this project

* Put your project in the repo, and sync it with the cloud

* Install your repo on your _existing_ EC2 in the appropriate place (in `/var/www/todo`)

* Create a new VirtualHost on your server pointing the document root to the correct place

* Make sure you can see your new site, AND your existing sites either by adding domains or using `/etc/hosts`

## Exercise 1b

* Create a migration and a model (using `php artisan ...`) for `Todo`s

* Create a database `todo` in MySQL and connect your app to it (in the `.env`)

* Run the migration to create the `todos` table

* Add code to `DatabaseSeeder` to generate `Todo`s

* Display a list of `Todo`s on your site's home page

* Once you have this working locally, get it working on your EC2 Virtual Host

> You will need to set up MySQL on your EC2. You can do this by running... 

```
sudo service mysqld start
mysql -uroot -p
```

Now you will be in the MySQL command line. Here you enter...

```
create database todo;
exit;
```

## Exercise 2a

* Create `Contact` migration, model, and hook it up to your `/contact` route and form.

* Create a `/tweet` route (similar to contacts, so both GET and POST routes) that presents a form, saves tweets, assigning them to a random user, and redirects to your home page on success. Make a button/link on your home page for 'Create Tweet'.

## Exercise 2b

* Add a 'mini form' to _each tweet_ in your tweet list that allows a user to add comments to a tweet.

## Exercise 3a

* `php artisan make:auth`

* try `/register`

* if not successful, add fields to `views/auth/register.blade.php` and `app/Http/Controllers/Auth/RegisterController.php`. 

* Also, remember to update the `fillable` property on `App\User` if you added additional fields.

* update the auth views to use your layout, not Laravel's boilerplate

* change the redirect after login to `/`

* add the 'special' logout 'link'.

