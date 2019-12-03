The [`Wgit::Crawler`](https://www.rubydoc.info/github/michaeltelford/wgit/master/Wgit/Crawler) class provides a means of crawling a HTTP endpoint and returning its response content for serialization.

By default, The `crawl_*` methods will follow HTTP URL redirects (e.g 301's) but this is configurable. This article describes the different redirect behavior and how to use it in your application.

`Wgit::Crawler#crawl_url` crawls a single HTTP URL whereas `#crawl_urls` can crawl several by calling `#crawl_url` underneath. Both use the default named parameter `follow_redirects: true` to follow all redirects regardless of their `Location` header value. Override this value to configure the redirect crawl behavior. For example:

```ruby
require 'wgit'

crawler = Wgit::Crawler.new
url = Wgit::Url.new 'http://twitter.com' # Redirects to HTTPS.

# The `crawl` method is an alias for `crawl_urls`.
crawler.crawl url, follow_redirects: false
# => nil (because the crawled failed due to an illegal redirect)
```

From the logs of the crawl (having set `Wgit.logger.level = 0` before hand):

```text
[wgit] [http] Request:  http://twitter.com
[wgit] [http] Response: 301 (0 bytes in 0.33 seconds)
[wgit] Wgit::Crawler#fetch('http://twitter.com') exception: Redirect not allowed: https://twitter.com/
```
