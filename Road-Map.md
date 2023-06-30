Raise an issue if you have a feature request.

Nothing below is set in stone (until it's been implemented) and the order doesn't matter. Primary and Secondary refer to the *importance of the change*, not the amount of work or even when it'll be implemented. If in doubt, reach out and ask!

## Primary

- Support and abide by `robots.txt`; then add to `README`'s *Why Wgit?* section.

## Secondary

- Updated `README` to include the output of the quotes example.
- Add `Document.remove_extractors` which does this: `extractors.each { |name| remove_extractor(name) }`
- Add custom #inspect method to Url and Document classes.
- Add `Document#content_type` to class and DB model.
- Add `Url#ip_address` to class and DB model.

## Refactoring

- Use `refine` instead of `core_ext`.

## Experiments

- Try out lightweight alternatives to `nokogiri` e.g. `ox`, `rexml` etc. How much lighter are they as a dep? How much faster - benchmark? How much code needs changed? Do they provide as much functionality? Do they require native C extensions?
