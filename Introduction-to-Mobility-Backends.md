In Mobility, a "backend" is a class that encapsulates all the logic dealing with how to store and retrieve translations. Concretely speaking, this is simply a class with a few standard methods that inherits from [`Mobility::Backend`](http://www.rubydoc.info/gems/mobility/Mobility/Backend).

You initialize a backend by passing it a model and an attribute, and the backend can then be used to read and write translations of that attribute on the model.

If you setup a model using the default `KeyValue` backend, like this:

```ruby
class Post < ActiveRecord::Base
  include Mobility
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