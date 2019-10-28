When we use [`Wgit::Crawler#crawl_site`](https://www.rubydoc.info/gems/wgit/Wgit/Crawler#crawl_site-instance_method), we crawl all of the *linked-to* HTML pages on that domain. This is achieved under the hood by crawling each webpage and recording its internal links (to HTML pages); which are crawled in later iterations. This continues until all HTML links on the domain have been found and crawled.

The following code snippet crawls a single website's HTML pages, storing them in an Array.

```ruby
require 'wgit'
require 'wgit/core_ext'

crawler = Wgit::Crawler.new
url     = 'https://vlang.io'.to_url
crawled = []

crawler.crawl_site(url) { |doc| crawled << doc }

crawled.first.class # => Wgit::Document

htmls = crawled.map(&:html)

# Do something with the crawled page's HTML...
```

The above is simple and effective but it has a potential problem. We store each crawled web document in an Array which is fine for a small site like vlang.io (made up of 4 webpages at the time of writing). But what about larger sites where we don't know how many pages might be crawled? The solution of course, is to make better use of `#crawl_site`'s block.

The following code snippet uses the block to process each web document as it gets crawled, releasing any reference to it before crawling the next. This is much more memory efficient. Just remember that the crawl waits for the block to complete before continuing onto the next page of the site; which will affect your overall crawl time.

```ruby
crawler.crawl_site(url) do |doc|
    # Use `doc.html` here or `process_job(doc)` etc.
end
```

Remember that the block passed to `#crawl_site` is the only way to interact with each crawled web document. The return value is an Array of unique external Url's (to other sites) scraped while crawling the site; these are typically used by `Wgit::Indexer` to crawl other sites later on.

If you're crawling a site in order to save it's HTML to disk, then take a look at [[How To Save A Website To Disk|How-To-Save-A-Website-To-Disk]] for an already built example.