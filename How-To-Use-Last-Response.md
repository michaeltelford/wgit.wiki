This simple code snippet shows how `Wgit::Crawler#last_response` can be used to access the underlying HTTP response.

```ruby
require 'wgit'
require 'wgit/core_ext'

url     = 'https://vlang.io'.to_url
crawler = Wgit::Crawler.new

crawler.last_response # => nil

doc       = crawler.crawl(url)
http_resp = crawler.last_response

doc.class       # => Wgit::Document
http_resp.class # => Typhoeus::Response

http_resp.code           # => 200
http_resp.headers        # => { "Date" => "Thu, 24 Oct 2019 01:05:36 GMT", ... }
http_resp.body           # => "<html>...</html>"
http_resp.total_time     # => 0.34611
http_resp.redirect_count # => 0
http_resp.redirections   # => []

# etc.
```

Since the `last_response` is a [Typhoeus::Response](https://rubydoc.info/github/typhoeus/typhoeus/Typhoeus/Response) object, we have the full capability of that class.

But what if we're crawling an entire site, not just a single page?

The solution is to use `crawl_site`'s block; we can access the `last_response` from inside it and process it as each page gets crawled or we can add the `last_response` to an Array to be processed after the crawl (of the entire site) has completed.

For example:

```ruby
crawler.crawl_site(url) do
  http_resp = crawler.last_response
  # `all_resps << http_resp` or `handle_resp(http_resp)` etc.
end
```
