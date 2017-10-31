# 1.0	Setup XAMPP

### 1.0.1
Download and install XAMPP server for your OS, if you don’t already have it

https://www.apachefriends.org/index.html

### 1.0.2
Make sure that XAMPP is running by using the XAMPP Manager to start the Apache and MySQL servers.

### 1.0.3
In your file system, find the ‘web root’. This is where you will put all your files and folders so that you can view them through a browser. It will be called ‘htdocs’.

On Windows, it is located at

    C:\xampp\htdocs

On a Mac, it is located at

    /Applications/XAMPP/htdocs

In this folder, create a new folder inside htdocs and name it ‘SAIT’.

# 1.1	Setup Atom (or other text editor)

### 1.1.1	
Download and install the Atom text editor here:

https://atom.io/

### 1.1.2	
Launch Atom

# 1.2 Setup PHPUnit

### 1.2.1
Clone this repository to your Documents folder.

### 1.2.2
Add `;C:\xampp\mysql\bin;C:\xampp\php;` to your PATH. (Windows)

### 1.2.3
Copy example.config.php to config.php. Update the directories in config.php to taste. REPOSITORY_ROOT should point at the root of **_your_** (not my) repository. So, if you put your repository in `C:\xampp\htdocs\sait\wbdv-2016w-firstNameLastName`, it should look something like this:

```php
define('REPOSITORY_ROOT', 'C:\xampp\htdocs\sait\wbdv-2016w-firstNameLastName');
define('HTTP_ROOT', 'http://localhost/sait/wbdv-2016w-firstNameLastName');
```

### 1.2.4
Open a terminal from SourceTree and run `vendor/phpunit/phpunit/phpunit`

### 1.2.5
Start debugging!

# Laravel

* Install composer
* run `composer create-project --prefer-dist laravel/laravel [projectName]`
* cd `[projectName]`
* `php artisan serve` (leave this running)
* `npm install` (open a new terminal and navigate to the project root)
* `npm run watch` (leave this running if you want to edit .scss)
