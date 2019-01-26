## File extensions

_endobox_ decides how to render a template according to the __file extension__:

- `.php` is rendered as a __PHP__ template.

- `.html` is rendered as a __static__ template and returned as is.

- `.md` is parsed as a __Markdown__ template.

- `.md.php` is first rendered as __PHP__ then parsed as __Markdown__ template.

Any other extension is ignored.
If a template name matches more than one file, the behavior is undefined. Just don't do it.

## Dynamic Markdown

Static Markdown templates have the `.md` file extension.

If you want a template with _dynamic_ content however, give it the file extension `.md.php`.

```php
# Lorem ipsum
<?= $foo ?>
```

This template will first print the content of `$foo` then it is parsed as Markdown.

## Render variable as Markdown

You can dynamically render the content of a variable as __Markdown__ using the handy `$markdown()` helper function within a template.

Let's say you assign some data and you wish to render it as markdown:

```php
$box->wow = "much _amaze_ very __dynamic__"; // data is markdown
```

It's as easy as this:

```php
<?= $markdown($wow) ?>
```

And it will now render to:

```html
<p>much <em>amaze</em> very <strong>dynamic</strong></p>
```
