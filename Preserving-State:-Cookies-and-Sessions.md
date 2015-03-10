## Lesson: Maintaining State in a stateless environment

## Exercise

* create a basic registration form that accepts an username, email, password and verifies the password
* create a function that will receive the POST input from the registration form
* when the user submits the registration form validate the following:
** the passwords match
** the email doesn't already exist
* if the registration validates, write to a file in the format 'email|password'
* if the registration fails, write an error message

* when the user submits the login form check the login file for the email and password
* if correct, write a cookie with the logged in user information
* create a function for all your app's 'protected' pages and check that the correct cookie exists
* display the username in the top right corner

## Better #1

* after logging in, store the user info in a session

## Better #2

* after logging in, store the user info in the database (requires MySQL/Sqlite) and store only the user id in the session

