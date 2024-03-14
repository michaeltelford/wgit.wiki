Steps
-----

1. Create a subclass of `Wgit::Database::DatabaseAdapter` and copy it's method stubs e.g.

```ruby
class Wgit::Database::MyAdapter < Wgit::Database::DatabaseAdapter
  ...
end
```

2. Implement the required methods by filling out the stubs with logic for your DB.
3. In your `main.rb` file do:

```ruby
require 'wgit'
require_relative './my_db_adapter.rb'

Wgit::Database.adapter_class = Wgit::Database::MyAdapter

# use Wgit with your new DB adapter implementation...
```

The order of imports above is important.
