The way to share data across templates is called __entanglement__. Entangled boxes will share their data.

Just call the `entangle()` method and give it any other box as argument.

Examples are best. Let's say we have this setup:

```php
$first($second);
$third($fourth);
```

Now, say we'd like to share the data between `first` and `third`.

```php
$first->entangle($third);
```

![Shared data](img/endobox_figure_03.png "Shared data")

That's all! Any data that gets assigned to `first` will automagically be visible to `third` as well (and vice-versa).

```php
$first->foo = 'bar'; // also visible to third
```

Notice that `first` does __not__ share data with `second` (neither does `third` with `fourth`) even though they are chained.
