The `Wgit::DSL` provides wrapper methods around the API for convenience, and its use is optional.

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

The DSL can be quicker and simpler to use than the API by abstracting away some of the boiler plate code e.g. instantiating classes. Using the DSL, you can crawl, index and search the web. But some functionality - such as URL parsing - is only possible using the API.

The Wgit DSL is typically used for quickly writing scripts that extract data from the web, either as experiments or written by non technical users. Anything that's possible with the DSL is also possible using Wgit's API classes. Often, when using Wgit in another library or appication, it's cleaner and more flexible to use the API, but the choice is yours.

When you `include Wgit::DSL`, you include its defined methods and instance vars. All DSL instance vars and constants are prefixed with `dsl_` to avoid conflicts. It's up to you to ensure the methods don't override other definitions in your code however. If in doubt, use the Wgit API instead - which is prefixed with the `Wgit::` namespace.

Check out the DSL's [yardocs](https://www.rubydoc.info/gems/wgit/Wgit/DSL) for the full list of available methods.

---

An alternative method of using the DSL is by subclassing `Wgit::Base` - which `extend`s `Wgit::DSL` underneath. The syntax of which is similar to the [Kimura](https://github.com/vifreefly/kimuraframework) framework. This approach can provide an additional layer of abstraction over the typical DSL use case from above.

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

How it works:

- You **must** call the `start` DSL method to define the URLs to crawl.
- Your crawler class **must** define a `#parse(doc)` method which can optionally `yield` some data. You then have access to this data via a block when you `run` your crawler.
- Any defined `extract`ors will be callable on the `doc` passed to `parse` - which is called for every crawled URL/page.
- The `mode` DSL method specifies which `Wgit::Crawler/Indexer` method to call, defaulting to `crawl` - which crawls a single URL/page.
- When crawling a site, by default all internal `<a>` href URLs are followed - you can override this with `follow` XPath.
- If indexing a site (crawling and then saving to a database), don't forget to set the `connection_string`.
- Define `#initialize`, `#setup` and `#teardown` methods as needed inside your class. These methods are called before and after the crawl.
- The `run` method returns the created instance of your class for convienence. You can use this to query your class after the crawl has completed.
- Call `self.class.<dsl_method>` as needed from inside your class's instance methods e.g. `self.class.last_response` etc.