## Videos

[Files 1](https://www.youtube.com/watch?v=BfCi5WFDCfs&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC&index=6)

[Files 2](https://www.youtube.com/watch?v=7Fz8IVMxnEU&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC&index=7)

[Files 3](https://www.youtube.com/watch?v=Lwf6C--ZM9E&index=8&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

## Exercises

* Write a log function that writes timestamped entries about the request (IP Address, REQUEST_URI)
* Remember to use a delimiter like `|`
* Write a script that reads and prints out the logged entries in a `<table>`. Show the time, IP address and Request URI in separate cells. Use `explode()` to un-pack each line into an array

## Hand-In Assignment Component

> files for this section should be in a `application\files` directory

* Write a `log_message()` that writes timestamped messages to a log file. The file should be at `application/files/log.txt`. The timestamp should look like `2016-03-02 23:30:11 Message...`
* Write a `clear_log()` function that clears the log.
* Write a script that displays this log in a `<table>`
* Remember to use `dirname(__FILE__)` to get an absolute file path.

