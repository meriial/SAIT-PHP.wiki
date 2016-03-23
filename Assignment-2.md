## Setup

Feel free to copy your assignment 1 files from `assignment/forms` to `assignment2/final`.

## Regular Expressions

* use regular expressions to add the following validation to the user registration: valid email (simple pattern), only alphanumeric characters in usernames, passwords should contain a mixture of upper- and lower-case letters, as well as some non-alphanumeric characters.
* be sure to give the user the appropriate error message

## Cookies and Sessions

* when the user logs in, store their username in a session.
* create a logout script at `assignment2/final/logout.php` that destroys the session and redirects the user to your login page
* only allow users that have successfully logged in to view your `main.php` page.
* if a user is not logged in, and tries to access the `main.php`, they should be redirected to `login.php`

## MySQL Databases

* create a database and tables for users and your 'items', including auto-incrementing id columns
* seed the database with some initial data, using phpmyadmin
* when submitting the final assignment, include a .sql export of your database

## Database Programming

* store usernames, emails and *encrypted* passwords in the users table when they register (instead of files)
* when users log in, retrieve their password from the database to verify
* after the user logs in, store their id in the session, and use that to display only the content that belongs to that user on your main content page. Similarly, when they create content, link it to the user id stored in the session.
* store content in your content table when it is submitted (instead of files), be sure to create a `user_id` column to link each piece of content to a user
* display your list of content _for the logged-in user_ by retrieving it from the database