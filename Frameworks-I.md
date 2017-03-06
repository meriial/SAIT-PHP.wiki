### Concepts

- routes
- views

> When cloning or pulling a Laravel project _that already exists_, you will need to run the following commands:
> 
> - `composer install`
> - `cp .env.example .env`
> - `php artisan key:generate`
>
> From the root of the _laravel_ project

### Exercises

- Set up a Laravel app
- Create a closure route
- Add a view
- Share an array with the view, display it in the view
- Share an associative array with the view and use both keys and values in the view
- Share an array of 'classy' objects with the view and display it
- Share an array of 'classy' objects that have methods that return arrays of 'classy' objects

Extracting Partials

- Create a second and third route
- Create a 'nav' that allows navigation between the 3 pages
- Extract the nav into its own partial
- Create a `<head>`, `<header>` and `<footer>`, extract them to their own partials

More Fun

- install the 'faker' package: `composer require fzaninotto/faker`
- create a function that returns randomly generated data, and display that in your views