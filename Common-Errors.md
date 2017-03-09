## NotFoundHttpException in RouteCollection.php

This is likely the result of a route not existing for the URL you are trying to visit. Check your routes (in `routes/web.php`), and check your URL, to ensure that the route exists for the URL you are trying to hit.

## MethodNotAllowedHttpException

This is likely happening because you are trying to hit (i.e. GET) a route that has only been defined as a POST (`Route::post('url...')`) route.

Laravel's 'logout' route is an example of a route that must use POST, and *not* GET. 

## Field ... doesn't have a default value

This is likely happening because you are trying to insert a record, but you're not providing enough data. For example, say you have a database 'things'. (You can check what your table structure is in phpmyadmin.)

```
THINGS
------
id
name
description
```

If you try to save a `Thing` like this...

```
$thing = new Thing();
$thing->name = 'Foo';
$thing->save();
```

You will get that error because you didn't provide a value for `description`. The solution would be to provide a default value like so...

```
$thing = new Thing();
$thing->name = 'Foo';
$thing->description = 'Bar'; // This is the field we need to add
$thing->save();
```

## Call to a member function `[...]` on null

This is likely happening because you have chained some method calls like this:

```
$tweet->getUser()->name;
```

If `getUser()` returns `NULL`, then you will get this error. Why would `getUser()` return NULL? If the tweet has a `user_id` that points to a user record that doesn't exist (because you ran `php artisan migrate:refresh`), then `getUser()` will return NULL.

To resolve, make sure that the user pointed to by tweet.user_id actually exists. If not, then delete the tweet.


## syntax error, unexpected `}` (or `;`, or `)`, or ...)

You are likely missing a semi-colon, an opening or closing parenthesis `(` or `)`, an opening or closing brace `{` or `}` or an opening or closing quote `"` or `'`.

## Undefined index ['...']

This is occurring because you are trying to access the _index_ (or key) of an array, but that key does not exist. For example, if I have the code

```
$array = [
  'bob' => 'is great'
];

echo $array['jane'];
```

I will get an undefined index because 'jane' is not a defined key for `$array`

If your array is `$_POST`, the likely cause is that you do not have an `<input>` with the `name=` attribute set.

## Column not found. Unknown column '`table.column`'

You are likely trying to search by or insert a column in your database that doesn't exist. Check the table in phpmyadmin and see if the column does in fact exist.

## View [...] not found

Check in your `resources/views` folder to see if the view file exists.

## Class `...` not found.

This is likely an autoloading issue. You must ensure that the class exists at the given location. So if you see

```
Class 'App\Models\User' not found
```

that means that the autoloader is looking for the file in 'app/Models/User.php'. In the case of laravel, the user is located at 'app/User.php'. Therefore, the fix is to add/change your `use` instruction to read

```
use App\User;
```

