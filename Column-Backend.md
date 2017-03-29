The Column backend stores translations as columns on the model table, with a suffix for the locale.

A detailed description of this backend is provided as "Strategy #1" in [this blog post](http://dejimata.com/2017/3/3/translating-with-mobility).

<img src="http://dejimata.com/img/column_strategy.png" />

## Generating Translatable Columns

Although it is quite simple to add columns to the model table, there is a built-in generator to make this just a little bit easier. If your default backend is set to `:column`, and you want to add columns for all locales in `I18n.available_locales` to a model `Post` with attributes `title` (string) and `content` (text), here is how you would do it:

```
rails generate mobility:translations post title:string content:text
```

(Pass `--backend=column` as an option if your default backend is something else.)