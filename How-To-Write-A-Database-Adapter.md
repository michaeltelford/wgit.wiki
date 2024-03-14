Steps
-----

1. Create a subclass of `Wgit::Database::DatabaseAdapter` and copy it's "interface" method stubs e.g.

```ruby
module Wgit::Database
  class MyAdapter < DatabaseAdapter
    ...
  end
end
```

2. Implement the required methods by filling out the stubs with logic for your DB. If you miss a method implementation you'll likely get a `NotImplementedError` during usage with Wgit.
3. In your `main.rb` file do:

```ruby
require 'wgit'
require_relative './my_db_adapter.rb'

Wgit::Database.adapter_class = Wgit::Database::MyAdapter

# use Wgit with your new DB adapter implementation...
```

The order of statements above is important. First we require the `wgit` gem which will use MongoDB as the default DB adapter. Then we require our adapter and tell Wgit to use it instead.
