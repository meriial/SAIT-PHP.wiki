- create a laravel app
- I should be able to log in and out using Laravel's built-in auth
- it should be deployed on an EC2 with a virtual host. 

> If you do not have your own domain, let me know what entry I should put in my `/etc/hosts` file.

e.g.

```
// /etc/hosts
your.ec2.ip.address  your-virtual-host.server-name
```

When logged in...

- I should be able to read, and add content for any number of different users
- Content must be validated using a 'required' validator, and at least one other validator
- I should be able to view a list of all content
- I should be able to view the list of a single user's content
- I should be able to add a comment to any piece of 'core' content
- I should be able to 'like' and 'unlike' any piece of content by clicking on an appropriate icon

When logged out...

- I should be able to view a list of all content
- I should not be able to create content, comments, or like content


Setup...

- I should be able to run `php artisan migrate:fresh` to set up a compatible database. (i.e. your database definition should be in your migrations)


## Bonus Mark 

- I should be able to like content using AJAX to avoid a full page reload