# Assignment 1

To assess this assignment, I will clone your repository and point my tests at it by configuring `REPOSITORY_ROOT` in `config.php`.

A good way to test your assignment is to try it at home. In class, you could make sure that everything is committed and pushed to BitBucket, and then re-clone it and set it up from scratch.

## Journal

Write your reflections on your experience learning PHP in `journal.txt` (or journal.md if you want to try markdown), making sure that it is in the root of your repository.

## Forms

The tests will run against 

```
assignment/forms/registration.php
assignment/forms/login.php
assignment/forms/main.php
```

## Code Modularization

I expect all functions and classes to be in the folder

```
assignment/forms/src
```

I expect all HTML to be in the folder

```
assignment/forms/views
```

I expect all 'controllers to be in the folder

```
assignment/forms/controllers
```

## Code Style

To check that your code passes CodeSniffer, you can run

```sh
./phpcs /c/xampp/htdocs/path/to/your/repository/root
```