## Videos

## Exercises

* Write a log function that writes timestamped messages to a log file (in the appropriate directory, of course)
* Write a log function that writes timestamped entries about the request (IP Address, path)
* When a user registers, write their username, email and password to a file
* Hash (encrypt) the password using [password_hash()](http://php.net/manual/en/function.password-hash.php) if it's available (PHP 5.5 and later) or md5() otherwise
* Write a script that prints out *and formats* the registered users. Show the username and email separately, and replace the password with something appropriate.

## Challenge Exercise

* Create a [custom error handler](http://php.net/manual/en/function.set-error-handler.php) that writes PHP errors to your log file
* Adjust your log function so that it creates a new file every day

## Hand-In Assignment Component

* Adjust your registration script as indicated above