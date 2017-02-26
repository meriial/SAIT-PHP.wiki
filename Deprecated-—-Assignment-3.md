Assignment 3 has the same functional and style requirements and tests as assignment 2. The difference is that your app should be built with the Laravel framework.

> I will be running the tests using `./artisan serve` so make sure that your tests run with that configuration, and not just XAMPP. This will also help you understand relative URLs.

You can run the tests with

```
./behat features/assignment3
```

from the root of _this_ repository.

## Journal

Please add another journal entry in a .txt file in your root directory.

## Web Endpoint Summary

```
assignment3/registration.php  <- your registration page
assignment3/login.php         <- your login page
assignment3/main.php          <- your main page, only accessible when logged in
assignment3/logout.php        <- logs you out of the application
assignment3/reset.php         <- resets the database (calls resetDatabase()), used for testing
```