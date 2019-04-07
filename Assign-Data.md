## Assign simple data

### "I like arrays"

```php
$box->assign([ 'foo' => 'bar' ]);
```

The array keys will appear as _simple variables_ inside the templates.

Make sure to use valid PHP variable names as keys when assigning data!

```php
echo $box->render([ 'foo' => 'bar' ]); // this is also possible
```

__Protip:__ You can assign data directly via `render()` by passing an optional argument.

### "Property syntax is my thing"

Alternatively, you can assign data using object property syntax.

```php
$box->foo = 'bar';
```

It's really the same as using arrays.

## Assign closures

You can assign __closures__ to a box just like data!

```php
$box->day = function () { return date('l'); };
```

Inside your template file you just do:

```php
<p>Today is <?= $day ?>.</p>
```

This would look like this (at least sometimes):

```html
<p>Today is Tuesday.</p>
```

You can go even further and actually invoke the variable __just like any function__ and pass some arguments along the way.

Below is a simple closure that wraps some text in a hyperlink if one's provided.

```php
$box->a = function ($inner, $href) {
    return $href === null ? $inner : sprintf('<a href="%s">%s</a>', $href, $inner);
});
```

Let's try to see this one in action:

```php
<p>Follow me on <?= $a("Twitter", "https://twitter.com/younishd") ?></p>
```

This would produce something like this:

```html
<p>Follow me on <a href="https://twitter.com/younishd">Twitter</a></p>
```

## Access data from within template

Let's say this is some `template.php`:

```php
<p>
<?= $foo ?>
</p>
```

Data is accessible via simple variables where the variable names correspond to the assigned array keys or properties.

Yes, [[shared data|Shared-Data]] will also be visible as variables.
