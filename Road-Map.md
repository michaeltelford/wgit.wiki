Raise an issue if you have a feature request.

Nothing below is set in stone (until it's been implemented) and the order doesn't matter. Primary and Secondary refer to the *importance of the change*, not the amount of work or even when it'll be implemented. If in doubt, reach out and ask!

## Primary

- Add `Crawler#crawl_site(max_pages: n)` to enable a maximum crawl limit for a given site.

## Secondary

- Add the default for Urls to include a trailing slash e.g. `http://example.com` -> `http://example.com/` (with trailing slash). This would apply to all `Document#*_links` methods. Should we rewrite the Url string given to `Url.new`, to include a trailing slash? Probably not.
- Add `Document#content_type` to class and DB model.
- Add `Url#ip_address` to class and DB model.

## Refactoring

- Use `refine` instead of `core_ext`.
- Add a `Wgit::Database` module and rename the current `Database` class to `MongoDB`. Gives better namespacing this way. Could also add a parent `DatabaseAdapter` class which `MongoDB` and other DB implementations inherit from.

## Experiments

- Try out lightweight alternatives to `nokogiri` e.g. `ox`, `rexml` etc. How much lighter are they as a dep? How much faster - benchmark? How much code needs changed? Do they provide as much functionality? Do they require native C extensions?
- Try out `Document#find_nearest_anchor(text_search_result)` which could be used by search engines to give more accurate search results.
