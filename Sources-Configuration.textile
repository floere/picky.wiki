h1. Sources

Sources tell an index where to get its data.

* [[Quick Example|Sources-Configuration#example]]
* [[Each Method|Sources-Configuration#each]]
* [[Source Method|Sources-Configuration#source]]
* [[Examples|Sources-Configuration#examples]]
** [[Simple Array|Sources-Configuration#examples-array]]
** [[ActiveRecord|Sources-Configuration#examples-activerecord]]
** [[CSV|Sources-Configuration#examples-csv]]
** [[RSS|Sources-Configuration#examples-rss]]

h2(#example). Quick Example

Picky sources simply need an @#each@ method that returns objects.

```ruby
Picky::Index.new(:books) do
  source { ActiveRecordBookModel.order('isbn ASC') }
end
```

h2(#each). Each Method

Picky gets its data from traversing the data through the @#each@ method of whatever you give it as source.

The returned object needs to respond to methods called like the categories

For example, this could be an ActiveRecord object.

```ruby
Picky::Index.new(:books) do
  source { Book.order('title DESC') }
  category :title
  category :isbn, :from => :historic_isbn_method_name
end
```

In this case, each returned book should offer the @#title@ and @#historic_isbn_method_name@ methods.

Use the @from@ option if you want to name the category differently from the method you get it from.

h2(#each). Source Method

As you've seen, you tell the @Picky::Index@ where to get the data by calling source inside the index definition. There's two ways:

* with a block (delayed execution when the index is indexing)
* without a block (execution as soon as the index definition is evaluated)

What's the difference?

```ruby
Picky::Index.new(:books) do
  source { Book.order('title DESC') }
end
```

This will be executed each time the books are indexed.

```ruby
Picky::Index.new(:books) do
  source Book.order('title DESC').all
end
```

This will be executed each time the index definition is read. So once for all indexing.

h2(#examples). Examples

h3(#examples-array). Simple Array

```ruby
Picky::Index.new(:books) do
  source do
    [Book.new(1, 'title 1'), Book.new(2, 'title 2')]
  end
  category :title
end
```

h3(#examples-activerecord). ActiveRecord

```ruby
Picky::Index.new(:books) do
  source { Book.order('isbn ASC') }
  category :title
  category :isbn
end
```

Other ORMs will work in a similar way.

h3(#examples-csv). CSV

```ruby
class CSVBooks

  def initialize file, options = {}
    @file, @options = file, options
  end

  Book = Struct.new(:id, :title, :author)

  def each
    CSV.foreach(@file, @options) do |row|
      yield Book.new(*row)
    end
  end

end

Picky::Index.new(:books) do
  source { CSVBooks.new(File.extend_path('../filename.csv', __FILE__), col_sep: "\t") }
  category :title
  category :author
end
```

h3(#examples-rss). RSS

```ruby
  class RSSItems

    def each &block
      require 'rss'
      require 'open-uri'
      rss_feed = "http://florianhanke.com/blog/atom.xml"
      rss_content = ""
      open rss_feed do |f|
         rss_content = f.read
      end
      rss = RSS::Parser.parse rss_content, true
      rss.items.each &block
    rescue
      # Don't call block, no data.
    end

  end

  Index.new :rss do
    source     RSSItems.new
    key_format :to_s # String key format since the ids are non-Integer.
    category   :title
    # More categories here...
  end

```