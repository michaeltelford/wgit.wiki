The [`Wgit::Indexer`](https://www.rubydoc.info/gems/wgit/Wgit/Indexer) class provides a means to *index* the web. Indexing means crawling one or more web pages and inserting their contents into a Database. Once stored in a Database, each document's content can be searched.

This article demonstrates this process. Consider the following:

```ruby
require 'wgit'
require 'wgit/core_ext'

# Omit the connection string param to default to ENV['WGIT_CONNECTION_STRING'].
db      = Wgit::Database.new '<connection_string_goes_here>'
indexer = Wgit::Indexer.new db

# It's a single method call to index a page, site or even the WWW.
indexer.index_site 'https://vlang.io/'.to_url

# Here we use a Wgit module method to search the DB and print the results.
# The documents whose's contents match 'Hello World' will be printed to STDOUT.
q = 'Hello World'
Wgit.indexed_search q, connection_string: '<omit_to_use_env>'

# We can also access the DB search results directly, if preferred.
results    = db.search q   # Returns Array of matching Wgit::Documents.
top_result = results.first # Returns the highest ranking Wgit::Document.

top_result.class    # => Wgit::Document
top_result.score    # => 43.075 - The query match score set by the DB.
top_result.search q # => ["Hello World", "World, Hello", ...] etc.
```

- `Wgit::Database#search` returns us the matching Documents from the Database.
- `Wgit::Document#search` returns us the matching text from *that* Document.

The above logic can be used to easily build a search engine! Check out this [demo application](https://search-engine-rb.herokuapp.com) - a search engine (see its [repository](https://github.com/michaeltelford/search_engine)) built using Wgit and Sinatra, deployed to Heroku. Heroku's free tier is used so the initial page load may be slow. Try searching for "Ruby" or something else that's Ruby related.

---

With [`Wgit::Indexer`](https://www.rubydoc.info/gems/wgit/Wgit/Indexer) you can index a page, site or the entire World Wide Web using a different method for each:

| Indexer Method | Effect |
| --- | --- |
| `Wgit::Indexer#index_page` | Crawls and stores a single HTML page. |
| `Wgit::Indexer#index_site` | Crawls and stores an entire site's HTML pages. |
| `Wgit::Indexer#index_www` | Crawls one site at a time, storing its external URL's to be crawled in later iterations. This goes on until no more external URL's are left to be crawled (which will likely never happen), the Database runs out of space or you manually kill the crawl. |

The `Wgit` module provides convenience methods for calling these Indexer methods underneath, without having to initialise your own `Wgit::Database` and `Wgit::Indexer` instances. You've already seen `Wgit.indexed_search`. See the [`Wgit` module docs](https://www.rubydoc.info/gems/wgit/Wgit) for more information.

---

So far we've indexed and searched the visual text on a page. But what if we want to index and search the content of a specific page element? No problem, you can simply [define an extension](https://github.com/michaeltelford/wgit#Extending-The-API), re-index and search.

The Document content that gets inserted into the Database depends on the [`Wgit::Model`](https://www.rubydoc.info/gems/wgit/Wgit/Model) module; but as a rule of thumb, most `Wgit::Document` instance variables will be inserted as key-value pairs. Because of this, your defined extensions (which define instance variables on the `Wgit::Document`) will also be inserted into the Database when indexed, meaning they can be searched too.

Let's re-index the site from our last example. This time, we're specifically interested in indexing the `<code>` snippets of the webpage. **Note** that while the code snippets will also appear in the *text* field, we want to store the *code* in its own field so we can search against it **exclusively**.

Don't forget to clear the Database of the previous index or you'll get duplicate *url* errors (because we're re-indexing the same site).

```ruby
# Let's start by defining an extension to extract and store the <code> content.
Wgit::Document.define_extension(
  :code, '//code', singleton: false, text_content_only: true
)

# Now let's re-index the site whose code snippets we're interested in.
indexer.index_site 'https://vlang.io/'.to_url
```

This will index the site vlang.io, storing each crawled HTML document into the Database. The stored documents will each contain our defined *`code`* field; consisting of an array of strings representing the code snippets extracted from that page.

In order to exclusively search the `code` snippets, we need to add the *code* field to our *text search index* (described in [Configuring MongoDB](https://github.com/michaeltelford/wgit#configuring-mongodb)). Changing the index to `{ "code": "text" }` will work, meaning we're searching against the *code* field exclusively.

With the text search index updated, we can search the Database in the usual way:

```ruby
q = 'v install'
results = db.search q

top_result = results.first

top_result.class # => Wgit::Document (the serialised search result).
top_result.code  # => Returns an Array containing all <code> snippets.

# Lets search the code snippets of this Document directly for matches.
top_result.code.select { |snippet| snippet.include? q }
# => [
#  "v install sqlite",
#  "v install mysql",
#  "v install postgres"
#  ...
# ]
```

In the above examples, we've defined an extension, crawled an entire website, inserted its content into a Database and serialised that data into plain ruby objects via a search; all within ~10 lines of code.

Powerful stuff!
