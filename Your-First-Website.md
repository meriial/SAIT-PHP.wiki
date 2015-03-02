# Your first website (static)
	
In Atom, create a new file and enter the following code:
```html
<html>
  <head></head>
  <body>
    <h1>Hello World!</h1>
  </body>
</html>
```
	
Save the file in the SAIT folder and name it ‘index.html’
	
Next, in your browser of choice, navigate to 

    http://localhost/SAIT

You should now see your “Hello World” message.

# Your first website (dynamic)

Rename your index.html file to index.php. Refresh your browser. It's no longer an HTML file, it's a PHP file. The PHP script is simply outputting static HTML. Let's do something dynamic. Change your file so it looks like this:

```html
<html>
  <head></head>
  <body>
    <h1>Hello World!</h1>
    <p>Today is <?php echo date('Y-m-d') ?></p>
  </body>
</html>
```
