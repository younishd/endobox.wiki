```php
$factory = endobox\Endobox::create('path/to/templates');

$box = $factory('hello'); // omit extension

echo $box->render([ 'subject' => 'world' ]); // assign data directly via render
```

The template `hello.php` could look like this:

```php
<h1>Hello <?= $subject ?></h1>
```

Note that `<?=` is syntactic sugar for `<?php echo`.

The output would be:

```html
<h1>Hello world</h1>
```

This example can be found in `demo/`.
