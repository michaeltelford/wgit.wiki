Raise an issue if you have a feature request.

Nothing below is set in stone (until it's been implemented) and the order doesn't matter. Primary and Secondary refer to the *importance of the change*, not the amount of work or even when it'll be implemented. If in doubt, reach out and ask!

## Primary

- Create an executable based on the `./bin/console` shipped as `wgit`. The console should `eval` the file `.wgit.rb` (if present in local or home dir) on startup to load fixtures etc.

## Secondary

- Think about how we handle invalid links found on crawled documents. Setup tests and implement logic for this scenario.
- Add `Wgit::Database` methods: `#url(url)` and `#doc(doc#url)` methods which pull the matching record from the DB, `#delete(obj#url)`, `#upsert(obj#url)`.
- Consider moving `database_helper.rb` methods to `Wgit::Database`, then remove the helper.
- Add `Url#ip_address` to class and DB model.
- Add `Document#content_type` to class and DB model.
- Add `Document.extensions` returning all defined extension Symbols in an Array.

## Refactoring

- Use `refine` instead of core_ext.
- Think about potentially using `Database#mutate`'s `update_many` func.
