Raise an issue if you have a feature request.

Nothing below is set in stone (until it's been implemented) and the order doesn't matter. Primary and Secondary refer to the *importance of the change*, not the amount of work or even when it'll be implemented. If in doubt, reach out and ask!

## Primary

- Support and abide by `robots.txt`; then add to README's 'Why Wgit?' section.

## Secondary

- Add `Document#content_type` to class and DB model.
- Add `Url#ip_address` to class and DB model.
- Add `Url#to_user` and `Url#to_password` methods for Url's like `http://me:pass1@example.com`.
- Add `Url#to_sub_domain` for URL’s like `https://search.dev.scripts.example.com` which returns `search.dev.scripts`.
- Add `Url#to_port` which will return the Url's port if present, otherwise `nil`.
- Add `Url#to_origin` method like Javascript's e.g. `http://localhost:8080/index.js` becomes `http://localhost:8080` etc. This should then be used in place of `#to_base` in other classes?
- Add `Url#make_absolute(url#to_base)` as an alternative to `#prefix_base` (which takes `<base>` into account).

## Refactoring

- Use `refine` instead of core_ext.

## Experiments

- Try out lightweight alternatives to `nokogiri` e.g. `ox`, `rexml` etc. How much lighter are they as a dep? How much faster - benchmark? How much code needs changed?
