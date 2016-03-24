## Journal

Create a new entry and

* Tell me more about how you liked or didn't like PHP. Is it better than javascript? 
* Tell me more about what direction you will take your learning next.

> Make sure your journal is in `journal.txt`, and _not_ in a word (`.docx`) file. You can create a `.txt` file easily with your editor. If you want formatting and to be adventurous, try making a markdown-formatted file: `journal.md`

## Setup

Feel free to copy your assignment 1 files from `assignment/forms` to `assignment2/final`.

Add the following line to the `config.php` file in the test repository.

```php
define('ASSIGNMENT_ROOT_2', REPOSITORY_ROOT.'/assignment2');
```

## Code Style

Don't forget to make sure your indentation and code style is consistent, and consistently good. You can check out the guide here: [[Code Style]]

## Strings and Regular Expressions

* use regular expressions to add the following validation to the user registration: valid email (simple pattern), only alphanumeric characters in usernames, passwords should contain a mixture of upper- and lower-case letters, as well as some non-alphanumeric characters.
* be sure to give the user the appropriate error message.
* make sure that any user input is escaped before you output it, using the function demonstrated in class.
* your strings functions should be found in `assignment2/final/functions/strings.php`

## Cookies and Sessions

* when the user logs in, store their username in a session.
* create a logout script at `assignment2/final/logout.php` that destroys the session and redirects the user to your login page
* only allow users that have successfully logged in to view your `main.php` page.
* if a user is not logged in, and tries to access the `main.php`, they should be redirected to `login.php`

## MySQL Databases

* create a database and tables for users and your 'items', including auto-incrementing id columns
* when submitting the final assignment, include a .sql export of your database. It should be at `assignment2/final/export.sql`
* your database should have the following access credentials:

```
host         = localhost
databaseName = wbdv2016
user         = wbdv
password     = phpisawesome
```

## Database Programming

* the DatabaseTest expects your database functions to be found in `assignment2/final/functions/database.php`
* store usernames, emails and *encrypted* passwords in the users table when they register (instead of files)
* when users log in, retrieve their encrypted password from the database and verify using `password_verify`.
* after the user logs in, store their id in the session, and use that to display only the content that belongs to that user on your main content page. Similarly, when they create content, link it to the user id stored in the session.
* store content in your content table when it is submitted (instead of files), be sure to create a `user_id` column to link each piece of content to a user
* display your list of content _for the logged-in user_ by retrieving it from the database

The tests expect 2 tables:
```
table 'users' with 4 columns: 
    'id', 
    'name', 
    'email', and 
    'password'

table 'items' with 3 columns: 
    'id', 
    'user_id', 
    'name' 
```

## Web Endpoint Summary

```
assignment2/final/registration.php  <- your registration page
assignment2/final/login.php         <- your login page
assignment2/final/main.php          <- your main page, only accessible when logged in
assignment2/final/logout.php        <- logs you out of the application
assignment2/final/reset.php         <- resets the database (calls resetDatabase()), used for testing
```