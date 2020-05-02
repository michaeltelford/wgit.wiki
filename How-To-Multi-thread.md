If we know the URLs ahead of time, then we can crawl in parallel using Ruby's built-in `Thread` class. For example:

> main.rb

```ruby
#!/bin/ruby

require 'wgit'
require 'wgit/core_ext'

urls = %w[
  https://daveceddia.com/tutorial-trap/
  https://daveceddia.com/how-i-learn-things/
].to_urls

crawler = Wgit::Crawler.new
threads = []
handler = lambda { |doc| puts "#{doc.title} - #{doc.description}" }

urls.each do |url|
  threads << Thread.new { crawler.crawl url, &handler }
end

threads.each &:join
```

Run the script with:

```text
$ ruby main.rb 
How I Learn New Things - Someone asked recently what my learning strategy was… how do I learn new things?
The Tutorial Trap - Sometimes it's better to venture out on your own.
```

Notice how we create a single `handler` that gets passed to each thread to handle its crawled url/document. We then call `join` on the `threads` array and wait for them to finish.