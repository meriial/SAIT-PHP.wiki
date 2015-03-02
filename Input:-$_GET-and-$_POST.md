Every app consists of 3 things:

1. Input
1. Processing
1. Output

In this sense, every app can be thought of as a function. In PHP it might look like this:

```php
function myApp($input){

  // application logic goes here

  return $resultOfProcessing;
}
```

Then, we can call our app and pass it some input:

```php
$output = myApp($input);
echo $output;
```

In a web application, the input is going to come from the browser request. The browser can send your application data in two ways: as GET variables and POST variables.

# Query Strings and GET variables
GET variables are passed from the browser to your app through the URL. If this is the first time you have run into the term 'URL' you can find out more [[About URLs]].

Consider the following URL:

    http://localhost/SAIT/day1.php?name=Bob

Notice the `?` in the middle. This divides the URL into two parts. 

1. The part that comes before the `?` is the resource. In this case the resource is our script.
1. The part that comes after is called the 'query string'.

In this case, the query string is `name=Bob`. This is called a 'key-value pair'. 'name' is the key, and 'Bob' is the value. A query string can consist of several key-value pairs, separated by ampersands ('&'). Consider the following URL:

    http://localhost/SAIT/day1.php?name=Bob&colour=Red

In this case, there are two key-value pairs in the query string: `name=Bob` and `colour=Red`. You can have as many key-value pairs as you want. (Actually, there _is_ a limit of around 8000 characters in a query string, but we won't worry about it. In practice you will never reach it.)

So now we know how to encode our input into a query string, how do we use it in our PHP script?

PHP provides a special variable called $_GET that contains an associative array with all of the key-value pairs in the query string. We call these GET variables. The above URL would create the following $_GET array in our PHP script:

```php
$_GET = array(
  'name' => 'Bob',
  'colour' => 'Red'
);
```

Look again at the URL. 

    http://localhost/SAIT/day1.php?name=Bob&colour=Red

Notice how the query string is 'transferred' into the associative array. 

> Want a refresher on associative arrays? Go here: <http://www.codecademy.com/courses/web-beginner-en-QnQrd/0/1>

We can use $_GET in our scripts:

1) Create a new file

2) Enter the following code

```html
<html>
  <body>
    <h1>Hello <?php echo $_GET['name'] ?>!</h1>
    <p>Your favourite colour is <?php echo $_GET['colour']. ?></p>
  </body>
</html>
```

3) Save the file as 'day1.php'.

4) Browse to this URL in your browser: <http://localhost/SAIT/day1.php?name=YourName&colour=Blue>

## Exercise
Add a third key-value pair to the URL query string.

In your day1.php script, make use of this third variable by retrieving it from the $_GET array.

---

> $_GET is an example of a 'superglobal' variable. You can read more on the page about [[Superglobal Variables]]

# Forms and POST variables

The second way to get data into your PHP script is through POST variables.

Instead of adding a query string to the URL, we add a form to our page. Create a new file and name it 'post.php'. Add the following.

```html
<form>
  <label for="name">Enter your name</label>
  <input type="text" name="name" />
  <input type="submit" value="Submit" />
</form>
```

Now go to <http://localhost/SAIT/post.php>.

You should see your form. If you click submit, nothing happens. You see your form again. We need to add some form _processing_.

Instead of using the `$_GET` array, we are going to use the `$_POST` array. It will contain all of the field data from our form.

Add the following to the end of your script:
```php
<?php 
  if( isset($_POST['name']) ) {
    echo "<h1>Hello ".$_POST['name']."!</h1>";
  }
?>
```

Now enter a name in the form and click 'Submit'. You should see a friendly welcome message!