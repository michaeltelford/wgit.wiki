The below script crawls a single website saving its HTML pages to disk. 

This is (a slightly adapted version of) the actual script (as of 24/10/19) that Wgit uses to save test fixtures with.

> https://github.com/michaeltelford/wgit/blob/master/test/mock/save_site.rb

```ruby
#!/usr/bin/env ruby
# frozen_string_literal: true

# Script to save an entire website's HTML to disk. For example,
# http://blah.com/admin/about will be saved as:
# <path_to_script>/fixtures/blah.com/admin/about.html
# Call this script like: `ruby save_site.rb http://blah.com` or use a rake task.

require 'wgit'
require 'fileutils'

raise 'ARGV[0] must be a URL' unless ARGV[0]

base_url = Wgit::Url.new(ARGV[0])
path     = "#{File.expand_path(__dir__)}/fixtures/#{base_url.host}"
crawler  = Wgit::Crawler.new

Dir.mkdir(path) unless Dir.exist?(path)
Dir.chdir(path)

# Save the site to disk.
crawler.crawl_site(base_url) do |doc|
  url = doc.url

  if doc.empty?
    puts "Invalid URL: #{url}"
    next
  end

  # Save the index.html file to disk.
  if url.without_slashes == base_url.without_slashes
    puts "Saving document #{base_url.host}/index.html"
    File.open('index.html', 'w') { |f| f.write(doc.html) }
    next
  end

  # Work out the file structure on disk.
  segs = url.without_base.split('/').reject(&:empty?)
  dir = ''
  if segs.length == 1
    file_name = segs[0]
  else
    file_name = segs.pop
    segs.each { |seg| dir += "#{seg}/" }
    dir.chop! # Remove trailing slash.
  end

  # Create the directory if necessary.
  if dir != ''
    FileUtils.mkdir_p(dir)
    dir += '/'
  end

  file_path = dir + file_name
  file_path += '.html' unless file_path.end_with? '.html'

  # Save the HTML file for the page.
  puts "Saving document #{base_url.host}/#{file_path}"
  File.open(file_path, 'w') { |f| f.write(doc.html) }
end
```

Save the file somewhere as `save_site.rb`.

Run the script with:

    $ ruby save_site.rb http://blah.com

The `*.html` files will be saved in `${PWD}/fixtures/blah.com/`. Each saved file path will be printed to `$STDOUT` during the crawl.