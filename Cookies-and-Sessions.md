## Videos

[Cookies 1](https://www.youtube.com/watch?v=iQXxe8NfbzY&index=9&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

[Cookies 2](https://www.youtube.com/watch?v=XetwMKWCVBQ&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC&index=10)

[Sessions 1](https://www.youtube.com/watch?v=_oUAn1fxVrk&index=11&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

[Sessions 2](https://www.youtube.com/watch?v=9fHxo6md7w8&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC&index=12)

## Exercises

* write a script that sets a cookie, output the $_COOKIE associative array to verify
* verify, using Chrome Dev Tools (or other), that the cookie has been set in the browser
* unset the cookie by setting the expiry time in the past
* set a cookie to expire in a few seconds, verify by refreshing your browser that the cookie is set, and then expires
* set a 'normal' cookie to expire in 24 hours, use this cookie to track when the user *first* comes to your site and display that on each page
* write two functions: setMessage() and getMessage() that a) store a message in the session and b) display it *only once*, on the immediately following request
* when redirecting the user to login, if they aren't already logged in, display a message saying "Sorry, you could not access that page because you are not logged in." Use the functions you just wrote.

## Hand-In Assignment Components

* when the user logs in, store their username in a session.
* create a logout script that destroys the session and redirects the user to a home page or your login page
* create a function that starts a session and checks if there is a username in it, if not, redirect them to the login page. Use this function on following pages to 'protect' them: your main content page, the logout page
