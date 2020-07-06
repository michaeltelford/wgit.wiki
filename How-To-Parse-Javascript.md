Article on how to crawl and parse JS using Wgit.

```ruby
require 'wgit'
require 'wgit/core_ext'

# DuckDuckGo uses JavaScript to dynamically render search results.
url   = 'https://duckduckgo.com/?q=aid+workers'.to_url
xpath = '//div[contains(@class, "result__body")]'

benchmark = lambda do |doc|
  print "Bytes: #{doc.size}\t"
  print "Results: #{doc.xpath(xpath).size}\t"
  puts  "Duration: #{doc.url.crawl_duration.truncate(2)}"
end

# By default, Wgit::Crawler doesn't parse JS.
crawler = Wgit::Crawler.new
doc = crawler.crawl(url)
benchmark.call(doc)

# You must explicitely tell the crawler to parse the JS on a page.
# Use `crawler.parse_javascript_delay = N` to adjust the parse delay.
crawler.parse_javascript = true
doc = crawler.crawl(url)
benchmark.call(doc)
```

Which outputs:

```text
Bytes: 14951	Results: 0	Duration: 0.24
Bytes: 47916	Results: 10	Duration: 3.64
```

- How the parsing is done using Chrome
- Why Wgit doesn't parse JS by default
- - Not what it was designed for
- - Inefficient duplicate crawl using HTTP client and browser
- - Slower because you have to wait until the page has finished being updated dynamically using `parse_javascript_delay` - how it works
