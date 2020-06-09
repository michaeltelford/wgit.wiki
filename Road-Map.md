Raise an issue if you have a feature request.

Nothing below is set in stone (until it's been implemented) and the order doesn't matter. Primary and Secondary refer to the *importance of the change*, not the amount of work or even when it'll be implemented. If in doubt, reach out and ask!

## Primary

- Move all database logic out into its own gem e.g. `wgit-mongo`.

## Secondary

- Add `Wgit::Document` extractor setter method (in addition to the current getter method).
- Add `Wgit::Document#at_xpath` and `at_css` methods which call the underlying Nokogiri methods.
- Add `Wgit::Database` methods: `#url(url)` and `#doc(doc#url)` methods which pull the matching record from the DB, `#delete(obj#url)`, `#upsert(obj#url)`.
- Add `Wgit::Database::URLS_COLLECTION` and `Wgit::Database::DOCUMENTS_COLLECTION` making a change possible.
- Add `Wgit::Database#text_index` getter and setter methods. Also add `#create_unique_indexes`?
- Add `Url#ip_address` to class and DB model.
- Add `Url#to_user` and `Url#to_password` methods for Url's like `http://me:pass1@example.com`.
- Add `Url#to_sub_domain` for URL’s like `https://search.dev.scripts.example.com` which returns `search.dev.scripts`.
- Add `Url#to_port` which will return the Url's port if present, otherwise `nil`.
- Add `Url#to_origin` method like Javascript's e.g. `http://localhost:8080/index.js` becomes `http://localhost:8080` etc.
- Add `Url#make_absolute(url#to_base)` as an alternative to `#prefix_base` (which takes `<base>` into account).
- Add `Document#content_type` to class and DB model.

## Refactoring

- Use `refine` instead of core_ext.
- Think about potentially using `Database#mutate`'s `update_many` func.
- Rename `Document#doc` to `Document#parser`. And same goes for `Url#uri` to `Url#parser`?
- Refactor `Document#find_in_html` to use Nokogiri's `at_xpath` when `singleton: true`.

## Experiments

- Try out lightweight alternatives to `nokogiri` e.g. `ox`, `rexml` etc. How much lighter are they as a dep? How much faster - benchmark? How much code needs changed?
- How easy/difficult would it be to render `JS -> HTML` when a URL is crawled?
- How much work would it be to swap out Typheous for Ferrum, enabling SPA’s to be crawled and serialised?
- How much work would it be to swap out `mongo` for another data provider? Obviously a new Database class implementation would be needed but what else? Document would need some updates or no? Document inits with a `Object#fetch` so maybe not? Also, a DB interface would be good to know for writing new data providers.