TODO - Article detailing:

- `Wgit::DSL`
- - Notes on its implementation, instance vars, how it's just a wrapper etc.

```ruby
require 'wgit'
require 'json'

include Wgit::DSL

start  'http://quotes.toscrape.com/tag/humor/'
follow "//li[@class='next']/a/@href"

extract :quotes,  "//div[@class='quote']/span[@class='text']", singleton: false
extract :authors, "//div[@class='quote']/span/small",          singleton: false

quotes = []

crawl_site do |doc|
  doc.quotes.zip(doc.authors).each do |arr|
    quotes << {
      quote:  arr.first,
      author: arr.last
    }
  end
end

puts JSON.generate(quotes)
```

- `Wgit::Base`
- - Alternative way of using the DSL through sub-classing. Similar syntax to Scrapy.
- - Provides an extra layer of abstraction through the `parse(doc, &block)` method.
- - `mode` method.

```ruby
class QuotesCrawler < Wgit::Base
  mode   :crawl_site
  start  'http://quotes.toscrape.com/tag/humor/'
  follow "//li[@class='next']/a/@href"

  extract :quotes,  "//div[@class='quote']/span[@class='text']", singleton: false
  extract :authors, "//div[@class='quote']/span/small",          singleton: false

  def parse(doc)
    doc.quotes.zip(doc.authors).each do |arr|
      yield({
        quote:  arr.first,
        author: arr.last
      })
    end
  end
end

if __FILE__ == $0
  quotes = []
  QuotesCrawler.run { |quote| quotes << quote }
  puts JSON.generate(quotes)
end
```
