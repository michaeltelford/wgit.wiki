The [`Wgit::Indexer`](https://www.rubydoc.info/gems/wgit/Wgit/Indexer) class provides a means to *index* the web. Indexing means crawling one or more web documents and inserting their contents into a Database.

What gets inserted depends on the `Wgit::Model` module; but as a rule of thumb, all `Wgit::Document` instance variables will be inserted as key-value pairs. Because of this, your [defined extensions](https://github.com/michaeltelford/wgit#Extending-The-API) (which define instance variables on the `Wgit::Document`) will also be inserted into the Database when indexed.

This article demonstrates the above process with a practical example which acts as a reference for your own indexing.

You can index a page, site or the entire World Wide Web using a different method for each. These methods are:

| Indexer Method | Effect |
| --- | --- |
| `Wgit::Indexer#index_page` | Crawls and stores a single HTML page. |
| `Wgit::Indexer#index_site` | Crawls and stores an entire site's HTML pages. |
| `Wgit::Indexer#index_www` | Crawls one site at a time, storing its external URL's to be crawled in later iterations. This goes on until no more external URL's are left to be crawled (which will likely never happen), the Database runs out of space or you manually kill the crawl. |

The `Wgit` module provides convenience methods for calling these Indexer methods underneath, without having to initialise your own `Wgit::Database` and `Wgit::Indexer` instances. We will use these convenience methods in our example below.

Let's index a website storing its content into the Database to be searched against later. We're interested in indexing the `<code>` snippets of the webpage. Note that while the code snippets will appear in `Wgit::Document#text` by default, we want to also store the *code* in its own database field so we can search against it exclusively.

```ruby
require 'wgit'

# Let's start by defining an extension to extract and store the <code> content.
Wgit::Document.define_extension(
  :code, '//code', singleton: false, text_content_only: true
)

# It's a single method call to index a page, site or even the WWW.
# Omit the `connection_string:` param to default to ENV['WGIT_CONNECTION_STRING'].
Wgit.index_site 'https://vlang.io/', connection_string: '<goes here>'
```

This will index the site vlang.io, storing each crawled HTML document into the Database. The stored documents will each contain our defined `code` field; consisting of an array of strings representing the code snippets extracted from that page.

In order to exclusively search the `code` snippets, we need to add the *code* field to our *text search index* (described in [Configuring MongoDB](https://github.com/michaeltelford/wgit#configuring-mongodb)). Changing the index to `{ "code": "text" }` will work.

With the text search index updated, we can search the Database using another `Wgit` module convenience method:

```ruby
# The search results containing 'v install' will be printed to STDOUT in a search engine like format.
Wgit.indexed_search 'v install', connection_string: '<goes here>'
```

If you would like to access the actual `Wgit::Document` search results then use `Wgit::Database` instead:

```ruby
db = Wgit::Database.new '<connection_string_goes_here>'
results = db.search 'v install'
top_result = results.first

top_result.class # => Wgit::Document
top_result.score # => 43.075 - The query match score set by the DB.
top_result.code  # => ["fn", "main", "println", ...] which contains 'v install'
```

Since our `results` var is an Array of `Wgit::Document`s, each one containing one or more code snippets potentially matching our query, we can further filter by Documents whose `code` content match our query specifically:

```ruby
results.select! do |doc|
  doc.code.any? { |c| c.include? 'v install' }  
end

results.size       # => 1
results.first.url  # => "https://vlang.io/"
results.first.code # => [
#  "ui",
#  "v -os windows .",
#  "v -os linux .",
#  "v .",
#  "v install sqlite", ### Here's our match! ###
#  "foo()",
#  "go foo()"
# ]
```

In the above examples, we've defined an extension, crawled an entire website, inserted its content into a Database and serialised that data into plain ruby objects via a search; all within ~10 lines of code.

Powerful stuff!
