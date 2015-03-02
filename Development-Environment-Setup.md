[[PHP Day 1]]

#1.0	Setup XAMPP

###1.0.1
Download and install XAMPP server for your OS, if you don’t already have it

https://www.apachefriends.org/index.html

###1.0.2	
In your file system, find the ‘web root’. This is where you will put all your files and folders so that you can view them through a browser. It will be called ‘htdocs’.

On a Mac, it is located at

    /Applications/XAMPP/htdocs

In this folder, create a new folder inside htdocs and name it ‘SAIT’.

#1.1	Setup Atom (or other text editor)

###1.1.1	
Download and install the Atom text editor here:

https://atom.io/

###1.1.2	
Launch Atom

#1.2	Your first website (static)

###1.2.1	
In Atom, create a new file and enter the following code:
```html
<html>
  <head></head>
  <body>
    <h1>Hello World!</h1>
  </body>
</html>
```

###1.2.2	
Save the file in the SAIT folder and name it ‘index.html’

###1.2.3	
Next, in your browser of choice, navigate to 

    http://localhost/SAIT

You should now see your “Hello World” message.

#1.3 Your first website (dynamic)

###1.3.1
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
