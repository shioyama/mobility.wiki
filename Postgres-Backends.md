There are two PostgreSQL-specific backends: Jsonb and Hstore. Although the storage formats have many differences, the Mobility implementations are very similar, since in general we will be using them to store depth-1 strings (Jsonb can store more complex types, but we don't generally need them for translations). Nonetheless, Jsonb would be the preferred choice over Hstore unless you have legacy constraints that require Hstore.

To use either of these backends, you will need to first add a column on your model for the translated attribute. There is no Mobility generator for this since the normal migration generator works fine. So to add translated attributes `title` and `content` to a model `Post`, you would use:

```ruby
rails generate migration AddTitleAndContentToPosts title:jsonb content:jsonb
```

For hstore, just replace "jsonb" with "hstore". Once the migration is created, run it with `rake db:migrate` to add the columns to your model table.

Using the backend is then as simple as setting your default backend to `:jsonb` (or `:hstore`), and defining the attributes on the model:

```ruby
class Post < ActiveRecord::Base
  include Mobility
  translates :title
  translates :content
end
```