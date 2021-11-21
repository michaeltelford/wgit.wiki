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

An alternative method of using the DSL is by subclassing `Wgit::Base` - which `extend`s `Wgit::DSL` underneath. The syntax of which is similar to the [Kimura](https://github.com/vifreefly/kimuraframework) framework.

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

- Only the `start` method (providing the URL(s) to crawl) is required.
- The `mode` method specifies which `Wgit::Crawler` method to call - defaulting to `crawl` - which crawls a single URL/page.
- When crawling a site, by default all internal `<a>` href URLs are followed - you can override this with `follow` XPath.
- Any defined extractors will be callable on the `doc` passed to `parse` - which is called for every crawled URL/page.
- Your crawler class **must** define a `parse(doc)` method which can optionally yield some data. You then have access to this data when you `run` your crawler. The `parse` method provides an additional layer of abstraction over the typical DSL use case.
- Use `self.class.<dsl_method>` as needed from inside your class.
- The `run` method returns the created instance of your class for convienence.
- Use `initialize`, `setup` and `teardown` as needed from within your class. The latter two methods are called before and after the crawl.