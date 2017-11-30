Mobility's behaviour and interface is largely the same as [Globalize](https://github.com/globalize/globalize), so migrating is straightforward. Note that there are some minor differences, so having a comprehensive test suite for your existing application is important. 

# Basic setup

Change your Gemfile to remove globalize and add mobility

``` diff
-gem 'globalize'
+gem 'mobility'
```

Run `rails generate mobility:install`.

Edit `config/initializers/mobility.rb` and change the default backend to table and turn on dirty tracking.

``` diff
 Mobility.configure do |config|
+  config.default_backend = :table
-  config.default_backend = :key_value
   config.accessor_method = :translates
   config.query_method    = :i18n
+  config.default_options[:dirty] = true
end
```

Extend Mobility from Application record (or just the classes that are using translates)

``` diff
 class ApplicationRecord < ActiveRecord::Base
+  extend Mobility
   self.abstract_class = true
 end
```

# Fallbacks

If you were using fallbacks, also turn them on in mobility:

``` diff
 Mobility.configure do |config|
   config.default_backend = :table
   config.accessor_method = :translates
   config.query_method    = :i18n
   config.default_options[:dirty] = true
+  config.default_options[:fallbacks] = { en: :ja, ja: :en }
end
```

# globalize-accessors

Mobility supports having locale specific accessors (e.g., `title_en` or `title_ja`) like the globalize-accessors gem does. To use this, turn it on in your mobility initializer.

``` diff
 Mobility.configure do |config|
   config.default_backend = :table
   config.accessor_method = :translates
   config.query_method    = :i18n
   config.default_options[:dirty] = true
+  config.default_options[:locale_accessors] = true
end
```

Also be sure to remove any `globalize_accessors` from your models.