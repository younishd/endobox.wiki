## Template types

_endobox_ decides how to render a template according to the _file extension_:

- `.php` is rendered as a __PHP__ template.

- `.html` is rendered as a __static__ template and returned as is.

- `.md(x)` is parsed as a __Markdown__ (Extra) template.

- `.md(x).php` is first rendered as __PHP__ then parsed as __Markdown__ (Extra) template.

Any other extension is ignored.

_If a template name matches more than one file, the behavior is undefined. Just don't do it._
