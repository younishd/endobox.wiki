## Chaining

Linking some boxes together using `append()` and `prepend()`.

![Chaining](img/endobox_figure_01.png "Chaining")

```php
$first->append($second)->append($third);
```
```php
$first($second)($third); // short for append
```
```php
$third->prepend($second)->prepend($first);
```

These 3 lines are equivalent, obviously.

Now, calling `render()` would return the concatenated results of the linked boxes.

![Chaining](img/endobox_figure_02.png "Chaining")

Note that data is __not__ shared between chained boxes by default. Each box still has its own data. (See [[Shared Data|Shared-Data]])

## Nesting

You can nest boxes by simply assigning them as data to another box.

Let's say you have some template called `layout.php` that describes the page layout like this:

```php
<html>
<head></head>
<body>
<header><?= $header ?></header>
<article><?= $article ?></article>
<footer><?= $footer ?></footer>
</body>
</html>
```

Now, you can just assign a box to each part as follows:

```php
$layout = $endobox('layout'); // create layout box

$header = $endobox('header');
$article = $endobox('article');
$footer = $endobox('footer');

// assign boxes like data
$layout->header = $header;
$layout->article = $article;
$layout->footer = $footer;

echo $layout->render(); // render whole page
```

Nothing new, really.

...And as a one-liner:

```php
echo $endobox('layout')->render([ 'header' => $endobox('header'), 'article' => $endobox('article'), 'footer' => $endobox('footer') ]);
```

## Render

```php
echo $box->render();
```

Render a box along with everything that's linked to it.
