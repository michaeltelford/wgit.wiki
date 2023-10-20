When indexing (crawling and saving HTML to a Database), the rules set in a website's `robots.txt` file should always be honoured.

Wgit does this by default when using one of the following indexing methods:

- [`Wgit::Indexer#index_www`](https://www.rubydoc.info/gems/wgit/Wgit/Indexer#index_www-instance_method)
- [`Wgit::Indexer#index_site`](https://www.rubydoc.info/gems/wgit/Wgit/Indexer#index_site-instance_method)

If performing your own indexing using Wgit without calling one of these methods, we strongly encourage you to honour the indexing rules set out in the `robots.txt` file.

You can do this by studying the above listed indexing methods and also by taking a look at the documentation and source code of the [`Wgit::RobotsParser`](https://www.rubydoc.info/gems/wgit/Wgit/RobotsParser) class, which will take a `robots.txt` file contents and parse them into rules that apply to the Wgit indexing library. You can and should use this handy parser in your own indexing methods.

---

If you have a site and want to update your own `robots.txt` file with rules that apply to Wgit, see below.

At present Wgit only cares about the following keys in a `robots.txt` file:

- `User-agent`
- `Allow`
- `Disallow`

All other keys are ignored.

Only rules applying to `*` or `wgit` `User-agent`s will be followed; any other indexer rules will obviously be ignored.

Treat the `wgit` rule block as a black list for pages you don't want indexed. If you don't mind Wgit indexing your entire site, then don't include a `wgit` block at all.

You can make Wgit ignore your site completely by adding this to your sites `robots.txt` file:

> robots.txt
```text
User-agent: wgit
Disallow: *
```

To disallow the `/login` and `/account` pages from being indexed, add this to your sites `robots.txt` file:

> robots.txt
```text
User-agent: wgit
Disallow: /login
Disallow: /account
```

etc.

Note that Wgit doesn't support `User-agent` grouping e.g.

> robots.txt
```text
User-agent: a  # Wgit will ignore this user agent.
User-agent: b
Disallow: *
```

Give Wgit its own block with its own set of rules to ensure proper parsing. Each block is denoted by a blank line above and below it.

Also note that each line of a `robots.txt` file is treated as *case sensitive* by Wgit and is parsed accordingly.
