> Note that I've updated the code style to use PSR-2. This video may contain content that disagrees with this page. The content of this page takes precedence. (Because it's much easier to edit.)

[Video on Code Style](https://www.youtube.com/watch?v=f7SpeKhugqE&list=PL3P9698hXhI0oLUHml8A49WHGctwcB2dC).

Code style can be quite personal, often depending on what style you learnt when first beginning.

There are many opinions about what the _correct_ style should be, but when coming in to a new project, you should seek to follow the style of the project, if it has been established.

For this course we will be expecting you to follow the following guidelines:

### Curly Braces 

Opening curly braces in for loops and ifs should all appear on the same line as their loop or if statement.

```php
// good

if ($test == true) {
    doSomething();
} else {
    doSomethingElse();
}

foreach ($things as $thing) {
    // do stuff
}

// not good

if ($test == true) 
{
    doSomething();
}
else
{
    doSomethingElse();
}

foreach( $things as $thing ) 
{
    // do stuff
}
```

## Indentation

Code inside blocks should be indented 4 spaces

```php
// not good
foreach( $group as $item ) {
$notIndentedVar = false;
}

// good
foreach( $group as $item ) {
    $notIndentedVar = false;
}

// not so good (inconsistent indent, sometimes 4, sometimes 2)
foreach( $group as $item ) {
  doSomething();
    doSomethingElse();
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

if( $test == true && $name == "Rumplestiltskin" && $anotherThing == false && $oRightINeedToCheckThisToo == true  {
    doSomething();
}

// good
if (
    $test == true 
    && $name == "Rumplestiltskin" 
    && $anotherThing == false 
    && $oRightINeedToCheckThisToo == true
) {
    doSomething();
}

// also good
if ( whatImReallyTesting() ) {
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

## Running PHP Code Sniffer

In order to check your code style, I will be running PHP codesniffer. You can also run CodeSniffer to check the state of your code. From the root of _this_ repository, you can run

```sh
./phpcs /path/to/file-or-directory/i/want/to/sniff
```

## In the real world

Here is an example of a real-world style guide.

<http://symfony.com/doc/current/contributing/code/standards.html>

For a completely optional, additional (opiniated) talk on code style that takes an hour to watch (not in class), go here:

<http://www.infoq.com/presentations/7-ineffective-coding-habits>