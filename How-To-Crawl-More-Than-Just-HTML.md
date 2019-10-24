When we use `Wgit::Crawler#crawl_site`, we get all of the *linked-to* HTML pages on that domain. This is achieved under the hood by crawling each webpage and recording its internal links (to HTML pages); which are crawled in later iterations.

But what if we want to crawl for more than just HTML files on a site? Say we want all of the images on that site instead?

The solution is to [extend the API](https://github.com/michaeltelford/wgit#Extending-The-API). We do this by calling `Wgit::Document.define_extension` to obtain the image's `source` attribute URL; once we have it, we can crawl and save the images etc.

```ruby

```
