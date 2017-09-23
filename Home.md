Welcome to the endobox wiki!

[![Build Status](https://travis-ci.org/younishd/endobox.svg?branch=v2)](https://travis-ci.org/younishd/endobox)
[![Code Climate](https://codeclimate.com/github/younishd/endobox/badges/gpa.svg)](https://codeclimate.com/github/younishd/endobox)

## Install

```bash
composer require younishd/endobox
```

## Hello world

```php
$endobox = endobox\Endobox::create('path/to/templates');

$box = $endobox('hello'); // omit extension

echo $box->render([ 'subject' => 'world' ]); // assign data directly via render
```

The template `hello.php` could look like this:

```php
<h1>Hello <?= $subject ?></h1>
```

Note that `<?=` is syntactic sugar for `<?php echo`.

## Further reading

- [[Template Types|Template-Types]]
- [[Assign Data|Assign-Data]]
- [[Chaining and Nesting|Chaining-and-Nesting]]
- [[Shared Data|Shared-Data]]
- [[Template Folders|Template-Folders]]
- [[Cloning|Cloning]]
