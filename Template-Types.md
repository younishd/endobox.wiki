## File extensions

_endobox_ decides how to render a template according to the __file extension__:

- `.php` is rendered as a __PHP__ template.

- `.html` is rendered as a __static__ template and returned as is.

- `.md(x)` is parsed as a __Markdown__ (Extra) template.

- `.md(x).php` is first rendered as __PHP__ then parsed as __Markdown__ (Extra) template. (See [Dynamic Markdown](#dynamic-markdown))

Any other extension is ignored.
If a template name matches more than one file, the behavior is undefined. Just don't do it.

## Dynamic Markdown

Static Markdown templates have the `.md` (or `.mdx` for Markdown Extra) file extension.

If you want a template with _dynamic_ content however, give it the file extension `.md.php` or `.mdx.php` respectively.

```php
# Lorem ipsum
<?= $foo ?>
```

This template will first print the content of `$foo` then it is parsed as Markdown (Extra).
