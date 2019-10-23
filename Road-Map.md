## Primary

- Add support for ElasticSearch. This could be alongside or instead of MongoDB - TBD.
- Have the ability to crawl sub sections of a site only e.g. https://www.honda.co.uk/motorcycles.html as the base url and crawl any links containing this as a prefix. For example, https://www.honda.co.uk/cars.html would not be crawled but https://www.honda.co.uk/motorcycles/africa-twin.html would be.
- Create an executable based on the `./bin/console` shipped as `wpry` or `wgit`.

## Secondary

- Think about how we handle invalid Url's/links found on crawled documents. Setup tests and implement logic for this scenario.
- Check if `Document::TEXT_ELEMENTS` is expansive enough.
- Add Database methods: `#url(url)` and `#doc(doc#url)` methods which pull the matching record from the DB, `#delete(obj#url)`, `#upsert(obj#url)`.
- Add `Url#ip_address` to class and DB model. Also, remove `Document#crawl_duration` etc. - Any method that call's `@url#blah` underneath; then remember to update the `README` DB example sort snippet.

## Refactoring

- Plan to open up the `required_ruby_version` range, say from 2.5 upwards e.g. `~> 2.5`. Will need CI testing for the different versions of Ruby as we move onto support newer versions.
- Possibly use `refine` instead of core_ext?
- Think about potentially using `Database#mutate`'s `update_many` func.
