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

# GET variables
GET variables are passed from the browser to your app through the URL. Consider the following URL:

    http://localhost/SAIT/day1.php?name=Bob

In this example, your app would receive a "name" variable with a value of "Bob". How would we access it? PHP provides a special variable called $_GET that contains an associative array with all of these GET variables. Let's try it.

1) Create a new file

2) Enter the following code

```html
<html>
  <body>
    <h1>Hello <?php echo $_GET['name'] ?>!</h1>
  </body>
</html>
```

3) Save the file as 'day1.php'.

4) Browse to this URL in your browser: <http://localhost/SAIT/day1.php?name=YourName>

Play around with creating different messages and giving your GET variables different names. Try using more than one GET variable. The URL would look something like this:

    http://localhost/SAIT/day1.php?name=YourName&colour=Blue&music=Jazz

Make up your own variables and output an interesting message that uses them.