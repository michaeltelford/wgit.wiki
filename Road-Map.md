Nothing below is set in stone (until it's been implemented) and the order doesn't matter. Primary and Secondary refer to the *importance of the change*, not the amount of work or even when it'll be implemented. If in doubt, reach out and ask!

## Primary

- Create an executable based on the `./bin/console` shipped as `wgit`. The console should `eval` the file `.wgit.rb` (if present in local dir or home dir) on startup to load fixtures etc.

## Secondary

- Think about how we handle invalid Url's/links found on crawled documents. Setup tests and implement logic for this scenario.
- Check if `Document::TEXT_ELEMENTS` is expansive enough.
- Add `Wgit::Database` methods: `#url(url)` and `#doc(doc#url)` methods which pull the matching record from the DB, `#delete(obj#url)`, `#upsert(obj#url)`.
- Consider moving `database_helper.rb` methods to `Wgit::Database`, then remove the helper.
- Add `Url#ip_address` to class and DB model.
- Update `Wgit::Crawler#crawl_site` *_paths: params to support globs/regexes e.g. `disallow_paths: '/wiki/*/_History'`.

## Refactoring

- Use `refine` instead of core_ext.
- Think about potentially using `Database#mutate`'s `update_many` func.
