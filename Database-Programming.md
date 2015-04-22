## Videos

[PHP Databases 1](https://www.youtube.com/watch?v=FmUCnqONYnQ&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

[PHP Databases 2](https://www.youtube.com/watch?v=xwPFS5lED7I&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

[PHP Databases 3](https://www.youtube.com/watch?v=7ADxKGKCUpk&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

[PHP Databases 4](https://www.youtube.com/watch?v=XZ4-1wKY6Lo&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

[PHP Databases 5](https://www.youtube.com/watch?v=CokigeUlXGQ&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

## Exercises

* write a function that will retrieve the contents of a database and display them attractively in an HTML table
* write a function that will retrieve a single field for a single record. `getFieldFromRowWithId($id)`
* write a function that will insert a new row into a table
* write a function that will delete a row from a table

## Challenge Exercises

* create a form that will allow you to edit an _existing_ database record. _Only do this if you are finished your assignment, it will take a while._

## Hand-In Assignment Component

* store usernames, emails and passwords in the users table when they register (instead of files)
* when users log in, retrieve their password from the database to verify
* after the user logs in, store their id in the session, and use that to display only the content that belongs to that user on your main content page. Similarly, when they create content, link it to the user id stored in the session.
* store content in your content table when it is submitted (instead of files), be sure to create a `user_id` column to link each piece of content to a user
* display your list of content _for the logged-in user_ by retrieving it from the database

