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

## White Space

There should be at least one space between operators

```php
// not good
$foo='bar';
if($test==true)

// good
$foo = 'bar';
if($test == true)
```

## Long Lines

You should avoid overly long lines, either by extracting a function, splitting long lines into shorter lines, or both.

```php
// not good

if( $test == true && $name == "Rumplestiltskin" && $anotherThing == false && $oRightINeedToCheckThisToo == true )
{
  doSomething();
}

// good
if (
  $test == true 
  && $name == "Rumplestiltskin" 
  && $anotherThing == false 
  && $oRightINeedToCheckThisToo == true
)
{
  doSomething();
}

// also good
if ( whatImReallyTesting() )
{
  doSomething();
}

function whatImReallyTesting()
{
  return $test == true 
    && $name == "Rumplestiltskin" 
    && $anotherThing == false 
    && $oRightINeedToCheckThisToo == true;
}
```

## In the real world

Here is an example of a real-world style guide.

<http://symfony.com/doc/current/contributing/code/standards.html>

For a completely optional, additional (opiniated) talk on code style that takes an hour to watch (not in class), go here:

<http://www.infoq.com/presentations/7-ineffective-coding-habits>

To watch me talk about the course code style [check this out](https://www.youtube.com/watch?v=f7SpeKhugqE&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC).