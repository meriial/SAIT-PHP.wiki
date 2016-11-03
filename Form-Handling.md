## Videos

[Form Handling 1](https://www.youtube.com/watch?v=VRs-MhbDUqA&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC&index=2)

[Form Handling 2](https://www.youtube.com/watch?v=2tDyu84fJgg&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC&index=2)

[Form Validation 1](https://www.youtube.com/watch?v=ljC0qVVQJiY&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

[Form Validation 2](https://www.youtube.com/watch?v=4K_ki2qWSkM&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

[Redirects 1](https://www.youtube.com/watch?v=L3ZuGfs9gxc&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)
## Notes

* $_GET and $_POST are *associative* arrays.

## Exercises

* Make a simple form using the POST method
* Write a script that will var_dump() the contents of the submitted form, *if* they exist
* Write a script that will check if any fields were left empty, and print out an error message if they were
* Add an additional validation check that prints out an error if a field is too long
* Using arrays and foreach loops, generate groups of checkboxes, radio buttons and dropdown options
* If the user successfully passes form validation, use [header('Location: ...')](https://www.google.ca/webhp?#q=how+to+redirect+in+php) to redirect them to another page

## Challenge Exercises

* Write a validation function that 'if checkbox A is checked, then checkbox B must not be checked', and prints an error message if the check fails
* On another form, when form submission is successful, on redirecting to another page, have that page display a success message that was entered as an input. (HINT: use a query string)

## Hand-In Assignment Component

* create 2 scripts each with 1 form: registration and login
* the registration form has inputs for username, email and password
* the login form has inputs for email and password
* create functions to validate the inputs of each form
* for the login form, also validate the email and password against hard-coded values (email:'correct@email.com', password:'correct-password') to make sure they match
* if validation fails, the user should see a message explaining the error
* also, the form should be re-populated with the what the user submitted (so they don't have to re-enter it)
* when the user successfully registers, they are redirected to the login form
* whet the user successfully 'logs in', they are redirected to your main page
* the 'main page' will be a third script with 1 form with 1 input: a text field with `name="item"`
* when this form is submitted and validated, display the input from the form in a `<ul>`
* HINT: You can use query strings and $_GET, OR also use a file to store the input and display it in the `<ul>`
* when the user then reloads the page, the form should not be submitted a second time (i.e. use a redirect).

> The assignment for this section should be in `/assignment/forms`.