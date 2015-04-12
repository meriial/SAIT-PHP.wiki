## Videos

## Exercises

* Write a log function that writes timestamped messages to a log file (in the appropriate directory, of course)
* Write a log function that writes timestamped entries about the request (IP Address, path)
* When a user registers, write their username, email and password to a file
* Write a script that prints out *and formats* the registered users. Show the username and email separately, and replace the password with something appropriate.
* When a user logs in, read the registrations file, see if the user exists, and check if the passwords match.
* Adjust your script to use *hashed* passwords
* Hash (encrypt) the password using [password_hash()](http://php.net/manual/en/function.password-hash.php) if it's available (PHP 5.5 and later) or md5() otherwise. To read more about the security implications of password storage, visit <http://php.net/manual/en/faq.passwords.php>

## Challenge Exercise

* Create a [custom error handler](http://php.net/manual/en/function.set-error-handler.php) that writes PHP errors to your log file
* Adjust your log function so that it creates a new file every day

## Hand-In Assignment Component

* Adjust your registration and login scripts as indicated above