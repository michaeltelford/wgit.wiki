Raise an issue if you have a feature request.

Nothing below is set in stone (until it's been implemented) and the order doesn't matter. Primary and Secondary refer to the *importance of the change*, not the amount of work or even when it'll be implemented. If in doubt, reach out and ask!

## Primary

- Add `Wgit::DSL` functionality. This will be a wrapper around existing Wgit classes and methods.

## Secondary

- Add `Wgit::Database` methods: `#url(url)` and `#doc(doc#url)` methods which pull the matching record from the DB, `#delete(obj#url)`, `#upsert(obj#url)`.
- Consider moving `database_helper.rb` methods to `Wgit::Database`, then remove the helper.
- Add `Url#ip_address` to class and DB model.
- Add `Url#to_user` and `Url#to_password` methods for Url's like `http://me:pass1@example.com`.
- Add `Url#to_sub_domain` for URL’s like `https://search.dev.scripts.example.com` which returns `search.dev.scripts`.
- Add `Url#to_port` which will return the Url's port if present, otherwise `nil`.
- Add `Url#to_origin` method like Javascript's e.g. `http://localhost:8080/index.js` becomes `http://localhost:8080` etc.
- Add `Document#content_type` to class and DB model.
- Rename `Url.parse_or_nil` to be `Url.parse?`.
- Rename `Utils.process_*` to be `Utils.sanitize`. It should support string and array, and call `sanitize_*` underneath as a helper.

## Refactoring

- Add `ruby 2.6.0` & `2.7.0` to be tested by TravisCI.
- Use `refine` instead of core_ext.
- Think about potentially using `Database#mutate`'s `update_many` func.
- Update the `README`.
