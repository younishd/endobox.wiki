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
$box->day = function(){ return date('l'); };
```

Inside your template file you just do:

```php
<p>Today is <?= $day ?>.</p>
```

## Access data from within template

Let's say this is some `template.php`:

```php
<p>
<?= $foo ?>
</p>
```

Data is accessible via simple variables where the variable names correspond to the assigned array keys or properties.

Yes, ([[shared data|Shared-Data]]) will also be visible as variables.
