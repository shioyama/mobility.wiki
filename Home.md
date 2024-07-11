Mobility does a lot of different things under the hood, many of which may not be immediately obvious or easy to understand. This wiki attempts to offer a bit more detail than the [readme](https://github.com/shioyama/mobility) on these different things, in a format that is slightly more readable than the [API documentation](http://www.rubydoc.info/gems/mobility).

One of the main points of confusion is about the whole concept of a "backend", what the different backends are, their relative strengths and weaknesses, and how each should be used. In the sections below, we introduce the idea of a backend in detail and explain each of the backends Mobility provides out-of-the-box.

(If you are coming from Globalize, you may want to skip to the [[Migrating from Globalize]] section.)

- [[Introduction to Mobility Backends]]
- Backends:
  - [[KeyValue Backend]] (default)
  - [[Table Backend]] (Globalize-like)
  - [[Column Backend]] (Traco-like)
  - [[Postgres Backends (Column Attribute)]]
  - [[Container Backend]] (Postgres only)
- Other topics
  - [[Using Mobility with Forms]]
  - [[Migrating from Globalize]]
  - [[Integrating with Rails Action Text]]
- Tutorials
  - [Polyglot content in a rails app](https://revs.runtime-revolution.com/polyglot-content-in-a-rails-app-aed823854955)
  - [Translating with Mobility](https://dejimata.com/2017/3/3/translating-with-mobility)
  - [JSONify your Ruby Translations](https://dejimata.com/2018/3/20/jsonify-your-ruby-translations)
  - [Storing Rails translations in database with Mobility](https://lokalise.com/blog/storing-rails-translations-in-database-with-mobility/)
  - [How to migrate from KeyValue to Container backend](https://alec-c4.com/posts/2024-07-11-mobility-migrate-backends)
