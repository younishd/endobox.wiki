You can easily clone a box using the built-in `clone` keyword.

```php
$sheep = $endobox('sheep');

$cloned = clone $sheep;
```

The cloned box will have the same content and data as the original one.

However, it is completely __isolated__ (appended or entangled boxes are simply lost).
