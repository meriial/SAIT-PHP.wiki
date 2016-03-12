## Videos

[Files 1](https://www.youtube.com/watch?v=BfCi5WFDCfs&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC&index=6)

[Files 2](https://www.youtube.com/watch?v=7Fz8IVMxnEU&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC&index=7)

[Files 3](https://www.youtube.com/watch?v=Lwf6C--ZM9E&index=8&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

## Notes

* Hash (encrypt) the password using [password_hash()](http://php.net/manual/en/function.password-hash.php) if it's available (PHP 5.5 and later) or md5() otherwise. To read more about the security implications of password storage, visit <http://php.net/manual/en/faq.passwords.php>

## Exercises

* Write a log function that writes timestamped entries about the request (IP Address, REQUEST_URI)
* Remember to use a delimiter like `|`
* Write a script that reads and prints out the logged entries in a `<table>`. Show the time, IP address and Request URI in separate cells. Use `explode()` to un-pack each line into an array
* Hash a string using `password_hash()` and `md5()`. Notice the differences.

## Challenge Exercise

* Create a [custom error handler](http://php.net/manual/en/function.set-error-handler.php) that writes PHP errors to your log file
* Adjust your log function so that it creates a new file every day by naming the file `2015-XX-XX-log.txt`. 

## Hand-In Assignment Component

> files for this section should be in a `application\files` directory

* Write a `log_message()` that writes timestamped messages to a log file. The file should be at `application/files/log.txt`. The timestamp should look like `2016-03-02 23:30:11 Message...`
* Write a `clear_log()` function that clears the log.
* Write a script that displays this log in a `<table>`
* When a user registers, write their username, email and *hashed* password to a new line in the file: users.txt
* When a user enters domain content, write their entry to a new line in the file: [domain content].txt
* Adjust your main content page to display all the content from [domain content].txt in a `<table>` or `<ul>`
* Adjust your login form validation to check if the submitted email exists in users.txt and if it does, that the submitted password matches the one in users.txt

