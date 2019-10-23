## Gem Publishing Checklist

- Ensure a clean branch of `master` and create a `release` branch.
- Update standalone files (if necessary): `README.md`, `TODO.txt`, `wgit.gemspec` etc.
- Increment the version number (in `version.rb`) and update the `CHANGELOG.md`.
- Run `bundle install` to update deps.
- Run `bundle exec rake compile` and ensure acceptable warnings.
- Run `bundle exec rake test` and ensure all tests are passing.
- Run `bundle exec rake install` to build and install the gem locally, then test it manually from outside this repo.
- Run `bundle exec yardoc` to update documentation - should be 100% coverage.
- Commit changes and merge branch into `master`. Delete the `release` branch.
- Run `bundle exec rake RELEASE[origin]` to tag, build and push everything to github.com and rubygems.org.
