## Videos

[Modularization 1](https://www.youtube.com/watch?v=SZRVVrrOPK4&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC&index=5)

[Modularization 2](https://www.youtube.com/watch?v=7wHRTdBQw-Q&index=4&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

[Modularization 3](https://www.youtube.com/watch?v=7wHRTdBQw-Q&index=4&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

[Output Buffering 1](https://www.youtube.com/watch?v=WmqfxxaFCf4&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

[Output Buffering 2](https://www.youtube.com/watch?v=ZlvjyERzINM&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

[Layouts 1](https://www.youtube.com/watch?v=TfaOZF-oVFs&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

[Layouts 2](https://www.youtube.com/watch?v=pi1ggBD_8SU&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC)

## Notes

More documentation on output buffering at <http://php.net/manual/en/book.outcontrol.php>

## Exercises

* create a script that displays a basic page with header, navbar, footer, and 2 column (main content and sidebar)
* use Twitter Bootstrap or other CSS framework to help you get decent styles quickly
* extract all of the HTML into an appropriately named sub-folder, and then include it in your primary scripts
* divide your HTML templates into re-usable chunks: headers, footers, sidebars, etc., including them in the proper place
* extract all of your form validation/handling functions into an appropriately named sub-folder, and then include them in your primary scripts
* use output buffering to capture the output of your script and insert it into the middle of a layout template

## Challenge Exercise

* create a function that takes a template file name and a boolean $capture parameter. The function includes the given file and depending on the value of $capture either outputs it or uses output buffering to capture it and return it as a string. Throw an exception if you cannot find the file.
* add a third parameter to the previous function: $vars, containing an associative array of variables to be used in the included template file. Use the [extract](http://php.net/manual/en/function.extract.php) function to 'turn' the array into variables that can be used by the included file
* add the ability to insert multiple 'sections' into your master layout

## Hand-In Assignment Component

Make sure that all your scripts from here on out follow the following guidelines:
* files either *do* something or *declare* (functions, classes) something, but never both.
* related functions (e.g. database, sessions, form handling) should be grouped
* template files should only have control logic (conditional branching, loops), but not business (processing) logic
* code files should avoid containing large chunks of HTML
* duplicate functionality should not exist. Refactor duplicate code using functions (or classes).
 