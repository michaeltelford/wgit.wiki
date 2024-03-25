Raise an issue if you have a feature request.

Nothing below is set in stone (until it's been implemented) and the order doesn't matter. Primary and Secondary refer to the *importance of the change*, not the amount of work or even when it'll be implemented. If in doubt, reach out and ask!

## Primary

- Add `Crawler#crawl_site(max_pages: n)` to enable a maximum crawl limit for a given site. Then update the wiki article `How-To-Crawl-A-Website`.

## Secondary

- Add `Document#content_type` to class and DB model.
- Add `Url#ip_address` to class and DB model.

## Refactoring

- Use `refine` instead of `core_ext`.

## Experiments

- Try out lightweight alternatives to `nokogiri` e.g. `ox`, `rexml` etc. How much lighter are they as a dep? How much faster - benchmark? How much code needs changed? Do they provide as much functionality? Do they require native C extensions?
- The `wgit` executable should read `.env` file if present (in same directory). Consider this carefully as it may required making `dotenv` a production required gem - do we want this?
