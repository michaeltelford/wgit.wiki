Raise an issue if you have a feature request.

Nothing below is set in stone (until it's been implemented) and the order doesn't matter. Primary and Secondary refer to the *importance of the change*, not the amount of work or even when it'll be implemented. If in doubt, reach out and ask!

## Primary

- ...

## Secondary

- Honour `robots.txt` `Crawl-delay` parameter for all `index_*` methods.

## Refactoring

- Use `refine` instead of `core_ext`.
- Update the wgit CI github actions build [yaml](https://github.com/michaeltelford/wgit/blob/master/.github/workflows/wgit.yaml) to accept a workflow dispatch for manual runs; then delete anything specific to `ci` branch.

## Experiments

- Try out lightweight alternatives to `nokogiri` e.g. `ox`, `rexml` etc. How much lighter are they as a dep? How much faster - benchmark? How much code needs changed? Do they provide as much functionality? Do they require native C extensions?
- Consider removing `ferrum` and `mongo` gems from gemspec, requiring users to stall them explitely if using that functionality. This would require changing the default database adapter to be `InMemory`.
