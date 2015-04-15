Code style can be quite personal, often depending on what style you learnt when first beginning.

There are many opinions about what the _correct_ style should be, but when coming in to a new project, you should seek to follow the style of the project, if it has been established.

For this course we will be expecting you to follow the following guidelines:

### Curly Braces 

Curly braces in for loops, ifs and functions should all appear on their own line

```php
// not good

if ($test == true) {
  doSomething();
} else {
  doSomethingElse();
}

// good

if ($test == true) 
{
  doSomething();
}
else
{
  doSomethingElse();
}
```

## Indentation

Code inside blocks should be indented 2 or 4 spaces (one or the other, not a mixture)

```php
// not good
foreach( $group as $item )
{
$notIndentedVar = false;
}

// good
foreach( $group as $item )
{
  $notIndentedVar = false;
}

// also good
foreach( $group as $item )
{
    $notIndentedVar = false;
}
```


<http://symfony.com/doc/current/contributing/code/standards.html>

For an additional (opiniated) talk on code style, go here:

<http://www.infoq.com/presentations/7-ineffective-coding-habits>