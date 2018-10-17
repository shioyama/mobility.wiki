In Mobility, a "backend" is a class that encapsulates all the logic dealing with how to store and retrieve translations. Concretely speaking, this is simply a class with a few standard methods that inherits from [`Mobility::Backend`](http://www.rubydoc.info/gems/mobility/Mobility/Backend).

Using Mobility Backends
-----------------------

You initialize a backend by passing it a model, an attribute, and a set of options, and the backend can then be used to read and write translations of that attribute on the model. The first time you read or write to a translated attribute on a model, Mobility instantiates a backend this way and then uses it to get and set translations ([here](https://github.com/shioyama/mobility/blob/6996464708c9cabdb7615025b464769c762ef451/lib/mobility/attributes.rb#L177) is where that actually happens).

Let's make that a bit more concrete. If you setup a model using the default `KeyValue` backend, like this:

```ruby
class Post < ApplicationRecord
  extend Mobility
  translates :title,   type: :string
  translates :content, type: :text
end
```

... you can get the backend for each attribute like this:

```ruby
post.title_backend
#=> #<#<Class:0x005626d81aa388>:0x005626d7a8ea90 @model=#<Post id: 1, ... >, @attribute="title", @association_name=:mobility_string_translations, @fallbacks=nil>
post.content_backend
#=> #<#<Class:0x005626d80a7648>:0x005626d7a5c950 @model=#<Post id: 1, ... >, @attribute="content", @association_name=:mobility_text_translations, @fallbacks=nil>
```

You can see that each attribute has an instance of the backend associated with it, with its own attribute name and some other configuration options. To read the value of a translated attribute in a locale, you just call `read` on the backend, passing in the locale:

```ruby
post.title_backend.read(:en)
#=> "Introduction to Mobility Backends"
post.content_backend.read(:en)
#=> "In Mobility, a "backend" is a class that encapsulates all the logic..."
```

You can also write values to the backend, by calling `write` and passing in a locale and a new value:

```ruby
post.title_backend.write(:en, "foo")
post.title_backend.read(:en)
#=> "foo"
```

The magic of handling translations in Mobility &#8211; whether the translations are stored in different tables, or on special columns, or anywhere else &#8211; basically boils down to these two `read` and `write` methods on the backend.

Designing Mobility Backends
---------------------------

Why is this special? Well, take a look at how other translation gems deal with managing translations, and you'll see that they add many methods to the model class, in many different ways, with special mechanisms for implementing things like cacheing, locale fallbacks, dirty tracking, etc.

With Mobility, *everything* is encapsulated in one class and modules modifying the class. So to understand how a backend works, you literally only need to look at one class. This makes it very easy to handle many different translation strategies, since they all follow the same format.

So what is that format? It's described in the [API documentation for the `Mobility::Backend` module](http://www.rubydoc.info/gems/mobility/Mobility/Backend), which we'll reproduce here:

```ruby
class MyBackend
  include Mobility::Backend

  def read(locale, **options)
    # ...
  end

  def write(locale, value, **options)
    # ...
  end

  def self.configure(options)
    # ...
  end

  def each_locale
    # iterate through each locale, yielding the locale
  end

  setup do |attributes, options|
    # Do something with attributes and options in context of model class.
  end
end
```

The `read` and `write` methods were mentioned earlier. `configure` is a method which can optionally be used to normalize configuration options for the backend when it is initialized. `each_locale` is a method which yields each available locale, used to generate [Enumerable](http://ruby-doc.org/core-2.4.1/Enumerable.html) methods on the backend.

What is really important though is the `setup` method, which takes a set of attributes and options, which correspond to the attributes and options passed into `translates` on the model. The block is executed in the context of the model class, so everything that happens in this `setup` block will happen on the model; this makes it an ideal place to add any methods or do any other setup stuff that needs to be done for translations to work.

The ActiveRecord KeyValue backend, for example, has this code in its `setup` block:

```ruby
setup do |attributes, options|
  association_name   = options[:association_name]
  translations_class = options[:class_name]

  # ...

  has_many association_name, ->{ where key: attributes },
    as: :translatable,
    class_name: translations_class.name,
    dependent:  :destroy,
    inverse_of: :translatable,
    autosave:   true

  # ...

end
```

This creates a polymorphic association for translations on the model class, using the association name that is passed in from the options. The `options[:class_name]` is created in the `configure` method, based on the value of `type` passed in to `translates` (either `string` or `text`).

With this setup in place, the `read` and `write` methods are very simple:

```ruby
def read(locale, options = {})
  translation_for(locale, options).value
end
```

... where `translation_for` is a private method that fetches a translation from associated translations defined above in the `setup` block:

```ruby
def translation_for(locale, _)
  translation = translations.find { |t| t.key == attribute && t.locale == locale.to_s }
  translation ||= translations.build(locale: locale, key: attribute)
  translation
end

def translations
  model.send(association_name)
end
```

(`translation_for` accepts options for use in the Cache plugin. Without the cache enabled, it simply discards them.)

The backend also defines an `each_locale` method, which iterates through each translation and yields it if its key matches the backend attribute:

```ruby
def each_locale
  translations.each { |t| yield(t.locale.to_sym) if t.key == attribute }
end
```

`each_locale` is important since it allows us to build enumerable methods like `find` and `select` on the backend.

This all may seem a bit tricky, but it is very tightly encapsulated so that it can be seen all in one class. Other backends have their own ways of handling translation, but each one follows this same pattern, so although the code may be difficult to parse at first glance, once you see the pattern it becomes easier to understand Mobility as a whole, and what it is trying to do.