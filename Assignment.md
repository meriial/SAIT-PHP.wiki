## Repository

> Make sure your repo has the following naming convention: "WBDV-Winter-2018-PHP-FirstName-Lastname" (you should rename your first assignment repo)

## Journal

> Make sure you have a journal file `journal.txt` with at least 4 entries. (A great idea for a journal entry is to watch a video or listen to a podcast about programming and reflect on it.)

## Requirements

- create a laravel app
- I should be able to log in and out using Laravel's built-in auth
- it should be deployed on an EC2 with a virtual host. 

> If you do not have your own domain, let me know what entry I should put in my `/etc/hosts` file.


```
file: /etc/hosts

your.ec2.ip.address  your-virtual-host.server-name
```

When logged in...

- I should be able to read content of all users on the homepage, 
- I should be able to add content as the logged-in user
- Content must be validated using a 'required' validator, and at least one other validator. I will try to break your forms by submitting them empty, and with various kinds of crazy input.
- Content should have links to the content author, so I can see that user's content
- I should be able to view a list of all content
- I should be able to view the list of a single user's content
- I should be able to add a comment to any piece of 'core' content
- I should be able to 'like' and 'unlike' any piece of content by clicking on an appropriate icon

When logged out...

- I should be able to view a list of all content
- I should not be able to create content, comments, or like content
- I should be able to fill out a contact form
- All pages should be accessible by links. i.e. I don't want to have to look at your `web.php` to know what your routes are. 


Setup...

- I should be able to run `php artisan migrate:fresh` to set up a compatible database. (i.e. your database definition should be in your migrations)


## Bonus Mark 

- I should be able to like content using AJAX to avoid a full page reload