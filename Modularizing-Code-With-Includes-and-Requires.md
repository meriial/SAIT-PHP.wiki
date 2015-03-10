## Problem: 

As our PHP scripts grow in size and complexity, they become harder to read and maintain.

## Solution: 

We can break our script into separate files and then load these files as needed.

## Exercise:

Divide your app into the following files:

* create a folder 'views' and put any HTML-generating code there
* create a folder 'services' and put any service code (database, session) there

Create an app that re-uses header and footer view files. The main content of the page should change depending on the 'page' query variable.

Create an app that uses output buffering to collect and then assemble the header, footer and main content areas.

* write a function that takes a file name (without extension) and an array of variables, and returns the contents of that file with the variables included.