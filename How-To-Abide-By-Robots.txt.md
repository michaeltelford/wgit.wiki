Wgit doesn't abide by the contents of a websites `robots.txt` file when crawling by default. But the Wgit library makes it easy to do so in your own crawls by using the `Wgit::Robots::Parser` class. We advise that anybody using Wgit abides by `robots.txt` rules when crawling!

Consider the following script as an example, which crawls and parses https://www.buzzfeed.com/robots.txt:

> robots.rb
```ruby
#!/bin/ruby

require 'wgit'

include Wgit

Wgit.logger.level = Logger::DEBUG

url = Url.new("https://www.buzzfeed.com")
crawler = Crawler.new

# Fetch and parse the robots.txt file of the site you're interested in.
doc = crawler.crawl(url + "robots.txt")
parser = Robots::Parser.new(doc.content)

# Check allow/disallow rules that apply to the Wgit crawler.
crawl_opts = parser.rules
puts crawl_opts
# => {:allow_paths=>[], :disallow_paths=>["/buzz/*.xml$", "/category/*.xml$", "/mobile/", "*?s=bpage-next", "*?s=lightbox", "*?s=feedpager", "/fabordrab/", "/bfmp/", "/buzzfeed/", "/contest", "/contests", "/_ga/", "/static/", "/dashboard/", "/plugin/", "/api/", "/buzzfeed/api/", "/embed/", "/_comments/", "/bookmarks/", "/drafts/", "/bpage-preview/", "/cms_preview_ui/", "/cms_preview_ui_static/", "/search/"]}

# Abide by the rules set for Wgit when crawling the site.
exit(0) if parser.no_index?
crawler.crawl_site(url, **crawl_opts) do |doc|
  # Temp break to exit the crawl, for demonstration purposes.
  break
end
```

Which will produce the following output:

```text
$ ruby robots.rb
[wgit] [http] Request:  https://www.buzzfeed.com/robots.txt
[wgit] [http] Response: 200 (1683 bytes in 0.135 seconds)
[wgit] Skipping unsupported robots.txt line: Crawl-delay: 120
[wgit] Skipping unsupported robots.txt line: Crawl-delay: 4
[wgit] Skipping unsupported robots.txt line: Sitemap: https://www.buzzfeed.com/sitemap/asis.xml
[wgit] Skipping unsupported robots.txt line: Sitemap: https://www.buzzfeed.com/sitemap/buzzfeed.xml
[wgit] Skipping unsupported robots.txt line: Sitemap: https://www.buzzfeed.com/sitemap/tasty.xml
[wgit] Skipping unsupported robots.txt line: Sitemap: https://www.buzzfeed.com/sitemap/video.xml
[wgit] Skipping unsupported robots.txt line: Sitemap: https://www.buzzfeed.com/sitemap/shopping.xml
[wgit] Skipping unsupported robots.txt line: Sitemap: https://www.buzzfeed.com/sitemap/topics.xml
[wgit] Skipping unsupported robots.txt line: Sitemap: https://www.buzzfeed.com/sitemap/travel.xml
[wgit] Skipping unsupported robots.txt line: Sitemap: https://www.buzzfeed.com/sitemap/news.xml
[wgit] Skipping unsupported robots.txt line: Sitemap: https://www.buzzfeed.com/sitemap/buzzfeed-community.xml
[wgit] Skipping unsupported robots.txt line: Sitemap: https://www.buzzfeed.com/sitemap/editions.xml
[wgit] Skipping unsupported robots.txt line: Sitemap: https://www.buzzfeed.com/webstories/sitemap.xml
{:allow_paths=>[], :disallow_paths=>["/buzz/*.xml$", "/category/*.xml$", "/mobile/", "*?s=bpage-next", "*?s=lightbox", "*?s=feedpager", "/fabordrab/", "/bfmp/", "/buzzfeed/", "/contest", "/contests", "/_ga/", "/static/", "/dashboard/", "/plugin/", "/api/", "/buzzfeed/api/", "/embed/", "/_comments/", "/bookmarks/", "/drafts/", "/bpage-preview/", "/cms_preview_ui/", "/cms_preview_ui_static/", "/search/"]}
[wgit] [http] Request:  https://www.buzzfeed.com
[wgit] [http] Response: 301 (162 bytes in 0.016 seconds)
[wgit] [http] Request:  https://www.buzzfeed.com/uk
[wgit] [http] Response: 200 (875868 bytes in 0.604 seconds)
```

At present Wgit only cares about the following keys in a `robots.txt` file:

- `User-agent`
- `Allow`
- `Disallow`

All other keys are ignored as can be seen in the logs above.

Only rules applying to `*` or `wgit` `User-agent`s will be followed; any other crawler rules will obviously be ignored.

You can make Wgit ignore your site completely by adding this to your sites `robots.txt` file:

> robots.txt
```text
User-agent: wgit
Disallow: *
```

But note that this rule will only be applied if the developer using Wgit has followed the above advice and honours the `robots.txt` file during their crawls.

Also note that Wgit doesn't support `User-agent` grouping e.g.

```text
User-agent: a  # Wgit will ignore this user agent.
User-agent: b
Disallow: /
```

Give each user agent its own block with its own set of rules to ensure proper parsing by Wgit.

Also note that each line of a `robots.txt` file is treated as *case sensitive* by Wgit and is parsed accordingly.
