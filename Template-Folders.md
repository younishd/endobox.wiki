Add another template folder.

```php
$endobox->add_folder('another/path/to/templates');
```

Note that _endobox_ will try template folders in the same order they were added.

```php
$endobox = endobox\Endobox::create('path/one');
endobox->add_folder('path/two');
endobox->add_folder('path/three');
```

In this example _endobox_ will first look in `path/one`, then `path/two`, and finally in `path/three`.
